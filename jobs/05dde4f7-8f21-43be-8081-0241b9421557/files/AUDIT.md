# Audit report

> Audit github.com/MirakoolDev/ham-maze, branch robinhood-score-nft, commit 878818eb6cdae704023e81db9ba28de043a919a1. Only the contracts/ folder (Foundry).
>
> In scope (contracts/src/): HamRobinhood.sol, HamPoints.sol, HamScoreArt.sol, HamPfp.sol, HamPowerUps.sol, HamPassArt.sol.
> Out of scope: HamDailyRun.sol, HamPowerUp.sol (old hackathon build), and everything in contracts/lib (OpenSea SeaDrop and other libraries).
>
> This is the final audit before mainnet. The last audit was job d63373cb; its fixes are in cdaf6e2. What changed since then:
> - The game stays on Robinhood Chain and the NFTs move to Ethereum. HamRobinhood no longer reads NFTs. Our server (the referee) signs a point boost (boostBps, capped on chain at 5000) and a pass id for free runs. playRun refuses a non-zero pass. playFreeRun allows one free run per pass per day.
> - New HamPowerUps.recordRuns: an allowed keeper posts run and kill tallies per gun.
> - New HamPfp: a 1,024-piece ERC721SeaDrop collection. The trait table is stored in chunks and checked against a hash fixed at deploy. The reveal uses a block hash.
>
> Look hardest at:
> 1. HamPfp reveal: can the owner, a minter or anyone else influence which traits a token gets? Is the table check sound across chunk boundaries (_slice, _store, _load)?
> 2. HamRobinhood signatures: can a signed pass or boostBps be reused across days, wallets, or paid and free runs?
> 3. recordRuns and what the keeper can do.
>
> Known points we'd like a view on: if nobody calls reveal() within 256 blocks, the owner can call requestReveal() again and get a new roll. The weekly free-run limit is enforced by our server, not on chain.

| | |
|---|---|
| Repository | https://github.com/MirakoolDev/ham-maze.git |
| Commit | `9115af9fc9778d81d7bbbbe4256ddd73cae06192` |
| Job | `05dde4f7-8f21-43be-8081-0241b9421557` |
| Judged | 2026-12-01 21:07 UTC |
| Findings | 2 medium · 5 low |

Four agents audited the code as it is at `9115af9`, each in one area (math, permissions, economics, control flow),
and a judge reproduced, merged and ranked what they found, then read the code once more itself. Nothing in the repository was changed or deployed.

## Findings

### 1. Medium: HamPfp: the owner can stop anyone from finishing a reveal, see the roll first, and re-roll as often as it likes

`contracts/src/HamPfp.sol:102`

```
        if (revealBlock != 0 && block.number <= revealBlock + 256) revert TooEarly();
```

Cited at the audited commit 878818eb (branch robinhood-score-nft): `git show 878818eb:contracts/src/HamPfp.sol`. The checkout this review got is main at 9115af9, which has no HamPfp.sol. Merges the reveal/re-roll reports from audit_flow, audit_economics, audit_permissions and audit_math. requestReveal() (lines 99-105) only checks that the mint is over. It never checks that the trait table is uploaded and matches traitsHash. uploadTraits() (81) and clearTraits() (90) check only `revealed`, so they stay open after a reveal is requested. reveal() checks the table (116-117) only after the block hash is known. So the owner decides whether a given roll can be finished. It can request while the table is one chunk short, or call clearTraits() right after requesting. Then every outside reveal() reverts TraitsIncomplete. Once block revealBlock exists, the owner computes offset = keccak256(abi.encode(blockhash(revealBlock), pfp)) % 1024 off chain. If the roll suits it, it uploads the rest and calls reveal(). If not, it waits 257 blocks, and line 102 lets it call requestReveal() again for a fresh roll. Nothing limits the number of tries, and each costs about 52 minutes. traitsHash does not help, because the table is unchanged and only the offset is being chosen. The owner can mint through SeaDrop like anyone else, so it can steer rare rows (skin, gun and perk, which become boostBps up to +50% and free runs) onto its own ids. This breaks the header's promise (lines 19-24). Also, the known point ('if nobody calls reveal() within 256 blocks the owner can request again') is not something a holder or bot can prevent, as intended: the owner can force it at will. On the known point itself: once the fix below is in, a re-roll needs literally nobody to send one reveal() for about 51 minutes. That is acceptable, and opening requestReveal's aged-out branch to any caller narrows it further. Smaller bias left over: the builder of block revealBlock can grind its own hash (see the separate finding). Related trust assumption: the base URI stays owner-settable after reveal, so the pictures are not tied on chain to traitsOf. Fix, keeping the design: in requestReveal require traitsUploaded == SUPPLY * ROW and keccak256(_table()) == traitsHash, and make uploadTraits and clearTraits revert once revealBlock != 0. The existing test test_revealRefusesAnEditedTable will then need its expected revert moved to requestReveal.

**Reproduction**

State: mint over (setMaxSupply(minted), or 1,024 minted). (a) The owner uploads every row but the last 12 bytes, then calls requestReveal() at block N. Expected: revert. Actual: success, revealBlock = N+5. At N+6 a stranger's reveal() reverts TraitsIncomplete. At N+5+257 the owner's requestReveal() succeeds again, a new roll. (b) The owner uploads the full table, calls requestReveal(), then clearTraits(). Expected: clearTraits reverts and a stranger's reveal() succeeds. Actual: clearTraits succeeds and reveal() reverts TraitsIncomplete. Ran here on an export of 878818eb with SeaDrop main and solc 0.8.38: `forge test --match-path test/scratch/Proof_a3f6dd1a3f67.t.sol` gives test_revealCannotBeRequestedBeforeTheWholeTableIsUp [FAIL: next call did not revert as expected] and test_anyoneCanRevealOnceRequestedWhateverTheOwnerDoes [FAIL: TraitsIncomplete()]. With the fix above both pass. The second specialist proof (Proof_1623ef391c84) behaves the same way.

**Proof**: a Foundry test that fails on this code and passes once it is fixed.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import {Test} from "forge-std/Test.sol";
import {HamPfp} from "src/HamPfp.sol";

/// Proof for: the owner can make reveal() uncallable for everyone else, look at the roll, and take another.
/// Both tests fail on the audited code and pass once requestReveal() needs the complete, matching table
/// and uploadTraits()/clearTraits() are closed from the moment a reveal is requested.
contract HamPfpRevealProof is Test {
    HamPfp pfp;
    address owner = makeAddr("owner");
    address seaDrop = makeAddr("seaDrop"); // stands in for OpenSea's SeaDrop, the only minter
    address alice = makeAddr("alice");
    address stranger = makeAddr("stranger");
    bytes table;

    function setUp() public {
        table = new bytes(12288);
        for (uint256 i; i < 12288; ++i) table[i] = bytes1(uint8((i * 7 + 3) % 251));
        address[] memory allowed = new address[](1);
        allowed[0] = seaDrop;
        vm.prank(owner);
        pfp = new HamPfp("Jordy in HAM", "JORDY", allowed, keccak256(table));
        vm.prank(seaDrop);
        pfp.mintSeaDrop(alice, 8);
        vm.prank(owner);
        pfp.setMaxSupply(8); // the mint is over
        assertTrue(pfp.mintOver());
    }

    function _part(uint256 from, uint256 n) internal view returns (bytes memory out) {
        out = new bytes(n);
        for (uint256 i; i < n; ++i) out[i] = table[from + i];
    }

    /// A roll may only start when anyone can finish it. With the last row held back, reveal() reverts
    /// TraitsIncomplete for everyone until the owner uploads it, so the owner alone sees blockhash(revealBlock),
    /// works out the offset, and either finishes the roll or lets it age out and requests another.
    function test_revealCannotBeRequestedBeforeTheWholeTableIsUp() public {
        vm.startPrank(owner);
        pfp.uploadTraits(_part(0, 12276)); // all but the last 12-byte row
        vm.expectRevert();
        pfp.requestReveal();
        vm.stopPrank();
    }

    /// Same hold with a complete table: request, then clear it. Whoever calls reveal() after the wait must
    /// succeed, whatever the owner did in between.
    function test_anyoneCanRevealOnceRequestedWhateverTheOwnerDoes() public {
        vm.startPrank(owner);
        pfp.uploadTraits(_part(0, 6144));
        pfp.uploadTraits(_part(6144, 6144));
        pfp.requestReveal();
        (bool cleared,) = address(pfp).call(abi.encodeCall(pfp.clearTraits, ())); // may revert once fixed
        cleared;
        vm.stopPrank();

        vm.roll(block.number + 6);
        vm.prank(stranger);
        pfp.reveal();
        assertTrue(pfp.revealed());
    }
}
```

### 2. Medium: HamPfp.holdingsOf reverts for every holder of a higher id once any PFP is burned, so the referee signs nothing for them

`contracts/src/HamPfp.sol:148`

```
            if (ownerOf(id) != holder) continue;
```

Cited at the audited commit 878818eb (branch robinhood-score-nft): `git show 878818eb:contracts/src/HamPfp.sol`. The checkout this review got is main at 9115af9, which has no HamPfp.sol. Merges the burn reports from audit_flow, audit_economics, audit_permissions and audit_math. HamPfp inherits ERC721SeaDrop.burn(tokenId) (lib/seadrop/src/ERC721SeaDrop.sol:154), which the owner or an approved operator of a token can call. For a burned id, ERC721A.ownerOf reverts OwnerQueryForNonexistentToken. holdingsOf walks ids 1.._nextTokenId()-1 until it has found balanceOf(holder) tokens. So for any wallet holding an id above a burned one, the whole view reverts. Burning #1 (one mint, about $2) breaks it for every holder, for good, and a holder burning by accident has the same effect. holdingsOf is the referee's only source of holdings. At 878818eb, api/perks.js holdings() calls holdingsOf with no fallback. api/referee.js awaits perksFor() inside a Promise.all and returns 500. So the affected wallets get no signed run at all, paid or free, until the server is rewritten. Wallets with a balance of 0 still work, which hides the problem in testing. Fix: `if (!_exists(id) || ownerOf(id) != holder) continue;`, or override burn to revert if burning is not intended.

**Reproduction**

SeaDrop mints #1 to alice and #2 and #3 to bob. holdingsOf(bob) returns [2,3]. Alice calls burn(1). Expected: holdingsOf(bob) still returns [2,3] plus 24 trait bytes. Actual: revert OwnerQueryForNonexistentToken(). Ran here: `forge test --match-path test/scratch/Proof_ea02f6d4016f.t.sol` gives [FAIL: OwnerQueryForNonexistentToken()] test_holdingsOf_worksAfterALowerIdIsBurned. With the one-line fix it passes, and so does Proof_d9575f467aa0.

**Proof**: a Foundry test that fails on this code and passes once it is fixed.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.38;

import {Test} from "forge-std/Test.sol";
import {HamPfp} from "src/HamPfp.sol";

/// holdingsOf must keep working after any PFP is burned (ERC721SeaDrop.burn is public to holders).
contract HamPfpHoldingsBurnTest is Test {
    HamPfp pfp;
    address owner = makeAddr("owner");
    address seaDrop = makeAddr("seaDrop");
    address alice = makeAddr("alice");
    address bob = makeAddr("bob");

    function setUp() public {
        address[] memory allowed = new address[](1);
        allowed[0] = seaDrop;
        vm.prank(owner);
        pfp = new HamPfp("Jordy in HAM", "JORDY", allowed, keccak256("table"));
    }

    function test_holdingsOf_worksAfterALowerIdIsBurned() public {
        vm.startPrank(seaDrop);
        pfp.mintSeaDrop(alice, 1); // #1
        pfp.mintSeaDrop(bob, 2); // #2, #3
        vm.stopPrank();

        (uint256[] memory before_,) = pfp.holdingsOf(bob);
        assertEq(before_.length, 2);

        vm.prank(alice);
        pfp.burn(1); // any holder can burn their own PFP

        // bob still holds #2 and #3, so the referee must still be able to read them
        (uint256[] memory ids, bytes memory traits) = pfp.holdingsOf(bob);
        assertEq(ids.length, 2);
        assertEq(ids[0], 2);
        assertEq(ids[1], 3);
        assertEq(traits.length, 24);
    }
}
```

### 3. Low: HamPowerUps.recordRuns: no batch id, no per-entry bound and no correction, so a re-sent batch double-counts and one post can pin a gun at uint32 max for good

`contracts/src/HamPowerUps.sol:289`

```
            _tally(tokenIds[i], runs[i], kills[i]);
```

Cited at the audited commit 878818eb (branch robinhood-score-nft): `git show 878818eb:contracts/src/HamPowerUps.sol`. The checkout this review got is main at 9115af9, which holds an older HamPowerUps.sol without recordRuns. Merges the recordRuns reports from all four specialists. What the keeper (any isGame address) can do: add any uint32 runs and kills to any opened gun, any number of times. The same id may also appear several times in one batch. It cannot move tokens or ETH, change the deal or price, or lower a tally. Sealed and unminted ids are skipped without an event. The tally only goes up and saturates in _tally, and the owner has no way to repair it. So a keeper retry after a timeout counts a batch twice, and a buggy or leaked keeper key can pin every gun's on-chain Runs and Kills (shown in tokenURI) at 4,294,967,295. setGame(keeper,false) stops further posts but cannot undo them. Fix: take a strictly increasing batch id (or the day plus a sequence number) and reject repeats. Optionally cap runs[i] and kills[i] per entry (kills <= runs * 64, the sentry cap), and/or add an owner-only stats correction.

**Reproduction**

Gun #1 is opened with stats (0,0), and the keeper is allowed. recordRuns([1],[3],[12]) is sent twice. Expected: (3,12). Actual: (6,24). Then recordRuns([1],[4294967295],[4294967295]) and setGame(keeper,false). Stats stay (4294967295, 4294967295). Ran here as a scratch Foundry test on 878818eb sources. Logs: 'runs after re-sent batch: 6', 'kills: 24', 'runs after max post + keeper removed: 4294967295'.

### 4. Low: HamRobinhood: boostBps is not tied to the asset that earned it, so one PFP boosts any number of wallets on the same day (signature replay itself is closed)

`contracts/src/HamRobinhood.sol:369`

```
        if (r.timeMs == 0 || r.points == 0 || r.points > MAX_RUN_POINTS || r.boostBps > MAX_BOOST_BPS) revert BadTime();
```

Cited at the audited commit 878818eb (branch robinhood-score-nft): `git show 878818eb:contracts/src/HamRobinhood.sol`. The checkout this review got is main at 9115af9, which holds an older HamRobinhood.sol where this line differs. Answer to question 2. The digest (line 325) binds RUN_TAG, chainid, the contract, the day, msg.sender, attempt, the result, boostBps and pass. attempts[day][sender] = attempt+1 stops the same signature being used twice. playRun refuses pass != 0 (342) and playFreeRun refuses pass == 0 (358). freeRunUsed[day][pass] is set before _play. I found no reuse across days, wallets, contracts, or paid and free runs. The gap is what the boost stands for. A free run is keyed on chain by its pass, so moving the pass between wallets gives no extra runs. boostBps, though, is only a number capped at 5000. At 878818eb, api/perks.js computes it from what the wallet holds when signing and records nothing per asset. So one perk PFP passed from wallet to wallet on Ethereum boosts each of them +50% on the same day, each at attempt 0 with a 100% share. That lets a group take top places (70% of the pot) with one PFP. The signature also stays valid until 00:00 UTC after the asset is sold. Fix (changes the signed struct, so it is a scope decision): sign the boosting asset's key alongside boostBps and record boostUser[day][key], rejecting a different wallet that day, as freeRunUsed does. On the known weekly limit: freeRunUsed is keyed by day only (line 359), so the on-chain ceiling is one PFP free run per day. A referee bug or leaked key can grant 7x the weekly rule, about 7,168 runs a week across 1,024 PFPs. A second mapping keyed by day/7 for collection 1 (pass >> 160 == 1) would enforce it on chain with no new signed field.

**Reproduction**

Ran here as a scratch Foundry test on 878818eb sources. The referee signs {points 20000, attempt 0, boostBps 5000, pass 0} for wallet A and for wallet B (the same PFP, moved between the two signatures). Both playRun calls succeed, and dayInfo shows topPoints 30000 and 30000. Expected, if a boost is per asset per day like a free run: the second reverts. The same test confirmed that replay is closed. The same signature again reverts, A's signature sent by B reverts, a pass != 0 signature sent to playRun reverts, and the free-run signature is accepted once in playFreeRun and reverts on the next day.

### 5. Low: HamPfp reveal: the builder of block revealBlock can choose the offset by grinding its own block hash

`contracts/src/HamPfp.sol:118`

```
        offset = uint256(keccak256(abi.encode(h, address(this)))) % SUPPLY;
```

Cited at the audited commit 878818eb (branch robinhood-score-nft): `git show 878818eb:contracts/src/HamPfp.sol`. The checkout this review got is main at 9115af9, which has no HamPfp.sol. Merges the reports from audit_economics, audit_permissions and audit_math. The offset depends only on blockhash(revealBlock), which is announced 5 blocks ahead. On Ethereum the builder of that block chooses its hash freely (extraData, transaction order), and there are only 1,024 outcomes. So a builder who holds PFPs, or is paid by someone who does, can put a chosen row on a chosen id with about 1,024 header hashes. This answers 'anyone else' in question 1. Minters cannot steer by minting, because the supply is frozen before the request. Fix: mix in a secret committed at deploy (reveal(secret) checks keccak256(secret) against an immutable, together with the table freeze above), or use a VRF. Do not switch to block.prevrandao read inside reveal(): the caller would then choose the block.

**Reproduction**

State: table uploaded and requestReveal() at block N, so revealBlock = N+5. For PFP #7 to get row 0, the offset must be (0-6) mod 1024 = 1018. The builder of block N+5 varies extraData until uint256(keccak256(abi.encode(hash, pfp))) % 1024 == 1018 (about 1,024 tries), then publishes the block. Anyone's reveal() then sets offset = 1018 and rowOf(7) == 0. In Foundry, vm.setBlockhash(N+5, candidate) before reveal() shows the offset follows the candidate alone, which is how the existing test test_revealUsesTheCommittedTableWithAnOffset sets it. Expected per header lines 19-22: no party can choose the row.

### 6. Low: HamPowerUps on Ethereum: a pack is sealed to the hash of its own purchase block, which that block's builder can grind

`contracts/src/HamPowerUps.sol:166`

```
            boughtAt[tokenId] = block.number;
```

Cited at the audited commit 878818eb (branch robinhood-score-nft): `git show 878818eb:contracts/src/HamPowerUps.sol`. The checkout this review got is main at 9115af9, which holds an older HamPowerUps.sol. Merges the reports from audit_economics and audit_math. With Power-Ups moving to Ethereum, a pack's kind is _draw(keccak256(abi.encode(blockhash(boughtAt), id)), left) (line 227). That uses the hash of the block that includes the buy. The builder of that block can include its own buy(20) and grind extraData until its ids draw EPIC kinds. It only ever publishes a block it wins, so a miss costs nothing. EPIC is 20% of the deck. At least 10 EPIC out of 20 packs happens about 0.26% of the time per candidate hash, so a few hundred hashes are enough. The builder gets rare guns at the common price and thins the deck for everyone else. Fix: seal each pack to a later block (for example boughtAt + 2), which the existing movedTo/blockSeal machinery supports per block, or use a VRF.

**Reproduction**

Sales open. The builder of block B includes buy{value: quote(20).cost}(20) (ids n+1..n+20, boughtAt = B). It simulates _draw for each candidate header hash h and publishes the h that deals the most EPIC packs. In Foundry: buy at block B, vm.setBlockhash(B, h), roll, open(id). kindOf(id) follows h alone. Expected per the contract's comment: the buyer cannot know or steer what the pack holds.

### 7. Low: HamPassArt.setCampaign is one-shot and accepts an address with no code, after which streamed/svg/tokenURI revert for every pass forever

`contracts/src/HamPassArt.sol:34`

```
        campaign = campaign_;
```

From audit_math. The file is unchanged between 9115af9 and 878818eb. streamed() uses try/catch so the art never fails. A call to an address with no code, however, fails in this contract when it decodes the empty return data, and try/catch does not catch that. setCampaign stores any address and can never be called again (CampaignAlreadySet). One wrong argument, such as an EOA, the campaign's address on another chain, or a not-yet-deployed address, therefore permanently breaks every backer pass's tokenURI. Fix: require address(campaign_).code.length != 0, and ideally call initialLockedPerToken() once in setCampaign.

**Reproduction**

Ran here as a scratch Foundry test. Deploy HamPassArt; streamed(1) == 0. setCampaign(0xBEEF), an address with no code. Expected: the art still renders at 0%. Actual: streamed(1) and tokenURI(1) revert, and setCampaign(another) reverts CampaignAlreadySet.

---

Judge's submission `8a55d3051114b8025a19f9504266d9681fafaa28996358a1b85eaa5569a76fe1`, accepted on the IdentityMD network. Acceptance means the report met the job's checks;
it is not a guarantee that the code has no other defects.
