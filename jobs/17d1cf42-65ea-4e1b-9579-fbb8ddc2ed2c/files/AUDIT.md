# Audit report

> Audit https://github.com/lavinzco/MonsoonQuant

| | |
|---|---|
| Repository | https://github.com/lavinzco/MonsoonQuant.git |
| Commit | `b22d4906ca8360cd3f0755b260480bcb0391a6ae` |
| Job | `17d1cf42-65ea-4e1b-9579-fbb8ddc2ed2c` |
| Judged | 2026-12-17 12:27 UTC |
| Findings | 2 high · 10 medium · 16 low |

Four agents audited the code as it is at `b22d490`, each in one area (math, permissions, economics, control flow),
and a judge reproduced, merged and ranked what they found, then read the code once more itself. Nothing in the repository was changed or deployed.

## Findings

### 1. High: Taker prototype: the 300 s hard timeout and the reversion exit sit behind the entry filters, so an OPEN pair is never closed while a book is stale or the two mids are more than 1.5% apart

`risex-arcus-open/strategy.py:139`

```
        if bk_rx is None or bk_ax is None or not bk_rx.valid or not bk_ax.valid:
            return

        now = self._clock_ns()
        max_age_ns = int(self.cfg.max_book_age_s * 1e9)
        if (now - bk_rx.local_ts_ns) > max_age_ns or (now - bk_ax.local_ts_ns) > max_age_ns:
            return
        if not _is_price_aligned(bk_rx.mid, bk_ax.mid, self.cfg.max_price_align_dev):
            return
```

UsOpenLiveEngine.on_book() is the only place an exit can start; there is no timer. Before it reaches the per-symbol state it returns when either book is missing/invalid (line 139), when either BookTop is older than max_book_age_s = 5 s (line 144) or when the RISEx and Arcus mids differ by more than max_price_align_dev = 1.5% (line 146). Those are entry-quality filters, but the `elif st.status == "OPEN"` branch (lines 190-198), which holds both the mean-reversion exit and `held_s >= max_hold_s` (StrategyConfig: '5 min hard timeout'; README: close both legs after 300 s), is only reached after them. So the exit cannot fire in exactly the states it exists for: one venue's feed stalls after entry (its last BookTop stays in `books` with an old local_ts_ns, so every tick from the other venue returns at line 144), a book goes one-sided, or the basis keeps widening past 150 bp instead of reverting. The dual-leg position is then held with no bound on time or loss and no alert (the heartbeat only lists it under open=). Three specialists reported this (flow, permissions, economics); merged here. Fix that keeps the strategy: evaluate the OPEN branch before the entry-only filters, drive max_hold_s from a timer as well as from book ticks, and on timeout send the reduce-only exits from the last known BBO (the wider retry slippage already exists) instead of skipping.

**Reproduction**

Ran the repository's strategy.py with two stub venues that fill every IOC and an injected clock: StrategyConfig(symbols=('NVDA',), dry_run=False), initial_anchors={'NVDA': 0.0}, clock 14:31:00 UTC. Four ticks 0.5 s apart with RISEx 100.39/100.41 and Arcus 99.99/100.01 (+40 bp) -> entry SELL risex 0.6 / BUY arcus 0.6, status OPEN. Then 120 book updates 10 s apart (1200 s). Control (books unchanged, aligned, not reverted): one reduce-only exit order per venue once held_s >= 300, status FLAT. Case a (RISEx 101.99/102.01 vs Arcus 99.99/100.01, mids 2% apart): expected the timeout exit at 300 s; actual 0 exit orders on either venue, status OPEN after 1200 s, positions risex -0.6 / arcus +0.6. Case b (only RISEx keeps updating, the Arcus BookTop is no longer refreshed): expected the timeout exit; actual 0 exit orders, status OPEN after 1200 s.

### 2. High: Taker prototype: RISEx IOC fills are inferred from a ~300 ms trade-history poll; indexer lag, a partial listing or an error after the order was accepted is reported as 0 / too little filled, and the e

`risex-arcus-open/risex_client.py:360`

```
        for attempt in range(3):
            trades = await self._sdk.info.get_trade_history(
                self.account_address, limit=15, market_id=spec.market_id
            )
            matched = [tr for tr in trades if str(tr.order_id or "") == order_id]
            if matched:
                for tr in matched:
                    filled_qty += tr.size
                    notional += tr.size * tr.price
                    if tr.fee is not None:
                        fee_usd += abs(tr.fee)
                break
            if attempt < 2:
                await asyncio.sleep(0.15)
```

RiseXExecClient.place_order() submits the signed IOC and then reconstructs the fill from info.get_trade_history(limit=15), at most 3 polls 150 ms apart, breaking on the first non-empty match. Absence of evidence is treated as proof of no fill: (a) if the indexer has not listed the order's trade within about 300 ms the result is UNFILLED / filled_qty 0 for an order that executed (the code comment itself expects 100-200 ms of lag); (b) if the IOC filled in several trades and only the first is listed when `matched` first becomes non-empty, the loop breaks and the rest is never counted; (c) get_trade_history is outside any try: if it raises after the order was accepted, or the 8 s wait_for on the submission expires after broadcast, UsOpenLiveEngine._submit_leg (strategy.py:249-263) turns the exception into status ERROR, filled_qty 0. The strategy uses this number as the position: in _enter_pair (strategy.py:331-345) diff = rx.filled - ax.filled goes negative, the correctly filled Arcus leg is sold back reduce-only as the 'orphan', matched_qty is 0 and the symbol is set FLAT with a cooldown, while the RISEx position exists, is unhedged and is tracked by nothing; in _exit_pair the same under-count sends a second reduce-only order and books wrong PnL. get_positions exists in this client but is never used to confirm. Reported by three specialists (flow, permissions, economics); merged. Fix: treat 'accepted but fill unknown' as its own outcome - resolve the order's terminal state / executed size (order status or position delta) with a bounded but longer deadline, sum all trades, never return 0 on timeout or exception after submission, and return an explicit UNKNOWN status that the strategy reconciles against the venue position before unwinding the other leg.

**Reproduction**

Ran the repository's RiseXExecClient.place_order with a stub SDK (place_order acks order_id 777; get_trade_history scripted), order SELL 0.6 NVDA. Indexer lists the trade 500 ms after the ack: expected FILLED 0.6; actual status=UNFILLED filled_qty=0 after 3 polls. First poll lists one 0.2 trade, later polls 0.2 + 0.4: expected FILLED 0.6; actual status=PARTIAL filled_qty=0.2 after 1 poll. get_trade_history raises once ('HTTP 502'): place_order raises, which _submit_leg converts to ERROR / 0. End to end with the real client plugged into the real UsOpenLiveEngine (dry_run=False, anchor 0, four ticks RISEx 100.39/100.41 vs Arcus 99.99/100.01 inside the window, 500 ms indexer lag, Arcus stub fills): the RISEx SHORT 600 steps (0.6) was submitted and executed, Arcus calls were [BUY 0.6 filled, SELL 0.6 reduce_only filled], final state status=FLAT open_qty=0. Expected: pair OPEN with open_qty 0.6. Actual: Arcus flat, RISEx short 0.6 NVDA unhedged and untracked, eligible for a new entry after the cooldown.

### 3. Medium: Taker prototype: Arcus IOC result drops fills that arrive after the order's terminal event or inside a re-subscribe snapshot, so a (partly) filled leg is reported UNFILLED/PARTIAL

`risex-arcus-open/arcus_client.py:597`

```
                await asyncio.wait_for(waiter.done_event.wait(), timeout=timeout_s)
                # Brief grace period in case userFills arrives right after orders terminal event
                if not waiter.fills and waiter.terminal_status == "FILLED":
                    await asyncio.sleep(0.08)
            except asyncio.TimeoutError:
                pass
```

ArcusClient.place_order stops waiting as soon as done_event is set and sums only the fills already attached to the waiter. done_event is set by any terminal `orders` record (FILLED, CANCELED, EXPIRED, REJECTED, CLOSED; lines 491-495), but the 80 ms grace for late userFills frames is taken only when the terminal status is FILLED and no fill has been seen. (A) A partially filled IOC ends CANCELED; if the orders frame is processed before the userFills frame the result is UNFILLED / 0. (B) Terminal FILLED after the first of two fills returns PARTIAL without the second. (C) _handle_msg marks every fill in a `subscribed` frame as seen and skips it (lines 441-454), so when the socket drops after the order was sent and the fill comes back in the re-subscription snapshot, the waiter never gets it, the wait times out silently (`except asyncio.TimeoutError: pass`) and the result is UNFILLED; the tradeId is then ignored if repeated as channel_data. `finally` removes the waiter, so nothing corrects the number later, and self.positions (kept current from the positions channel) is not consulted. The strategy nets this number against the RISEx leg (strategy.py:331-345, 391-406): an under-reported Arcus fill makes it unwind the RISEx hedge or send an extra reduce-only order and mark the symbol FLAT while Arcus still holds the position. Fix: wait the grace period (or until fills sum to the executed size) after every terminal event, attribute snapshot fills whose clientId has a live waiter, and on timeout or mismatch confirm against the position delta and return an explicit UNKNOWN instead of UNFILLED.

**Reproduction**

Ran the repository's ArcusClient.place_order with _send_json replaced by a stub that feeds frames to the real _handle_msg, order BUY 0.6 NVDA IOC. A: ack {id, status:200}; 10 ms later orders channel_data {clientId, orderId:'9', status:'CANCELED'}; 20 ms later userFills channel_data {tradeId:'t1', clientId, size:'0.3', remainingSize:'0.3'}. Expected PARTIAL 0.3; actual status=UNFILLED filled_qty=0. B: ack; fill 0.3 (remainingSize 0.3); orders FILLED; 20 ms later fill 0.3 (remainingSize 0). Expected FILLED 0.6; actual status=PARTIAL filled_qty=0.3. C: no ack, then userFills type 'subscribed' carrying {tradeId:'t1', clientId, size:'0.6', remainingSize:'0'}. Expected FILLED 0.6; actual status=UNFILLED filled_qty=0 after the timeout.

### 4. Medium: Taker prototype: the result of the orphan-unwind order is never checked, so a failed or partial unwind leaves a naked single-leg position while the symbol is marked FLAT (or OPEN with only the matched

`risex-arcus-open/strategy.py:342`

```
            ures = await self._submit_leg(
                unwind_venue, unwind_name, sym, unwind_side, uref, unwind_qty,
                self.cfg.max_slippage_bps * 2.0, True,
            )
            if self.telemetry:
                self.telemetry.write_exec("orphan_unwind", st.trade_id, ures)
```

When the two entry legs fill different amounts, _enter_pair sends one reduce-only IOC for |diff| on the over-filled venue at 2x slippage and stores the result in `ures`, which is only written to telemetry. ures.filled_qty is never compared with unwind_qty: no retry, no alert, no state that remembers the residual. Lines 349-358 then set OPEN with open_qty = matched_qty, or FLAT plus cooldown when matched_qty is 0. _submit_leg converts every exception into a zero-fill result, so an unfilled IOC, a venue reject and a network error all look the same here. The outcome is an unhedged directional position of |diff| on one venue that no later code path closes: on_book exits only OPEN symbols and _exit_pair trades only st.open_qty, run_open.py does not flatten on shutdown, and after cooldown_s the symbol may enter again on top of it. The mirror path in _exit_pair at least retries once and logs EXIT_RESIDUAL_ALERT. The unwind's own fees and slippage are also in no closed_trade. The README lists the 'immediate reduce_only orphan-leg close loop' as one of the three things this prototype validates. Reported by three specialists (flow, permissions, economics); merged. Fix: compare ures.filled_qty with unwind_qty, retry from the current book with bounded attempts, and when a residual remains keep the symbol in a non-FLAT RESIDUAL state that blocks new entries, is retried from on_book / a timer and is shown in the heartbeat and logged at error level.

**Reproduction**

Ran the repository's strategy.py with stub venues: StrategyConfig(symbols=('NVDA',), dry_run=False), anchor 0, four ticks RISEx 100.39/100.41 vs Arcus 99.99/100.01 inside the window. RISEx fills the entry SELL 0.6; Arcus fills 0 of the BUY 0.6; the follow-up RISEx reduce-only BUY 0.6 (the orphan unwind) returns filled_qty 0. Expected: the engine keeps working the 0.6 short on RISEx, or at least flags it and blocks the symbol. Actual: order log risex [SELL 0.6 filled 0.6, BUY 0.6 reduce_only filled 0], arcus [BUY 0.6 filled 0]; final state status='FLAT', open_qty=0, cooldown set; venue position risex -0.6 / arcus 0, tracked nowhere.

### 5. Medium: Taker prototype: _exit_pair resets the symbol to FLAT / open_qty 0 even when an exit leg and its single retry did not fill

`risex-arcus-open/strategy.py:438`

```
        st.status = "FLAT"
        st.open_qty = Decimal("0")
        st.cooldown_until_ns = self._clock_ns() + int(self.cfg.cooldown_s * 1e9)
```

_enter_pair writes st.open_qty from what actually filled; _exit_pair does not mirror that. After the two closing IOCs and one retry per venue at 2.5x slippage it unconditionally writes status FLAT and open_qty 0, whatever res.filled_qty and retry_res.filled_qty were; the retry result only feeds the EXIT_RESIDUAL_ALERT log line (lines 405-406). If one venue fails both attempts while the other closes, the full qty stays open on the failing venue as a naked position, the engine believes it is flat, on_book can never start another exit (it exits only OPEN symbols), and after the 300 s cooldown a fresh entry is allowed on top. The closed_trade row is emitted as final with the PnL of one leg. Reported by permissions, economics and math; merged. Fix: subtract what each venue really closed, keep the symbol in a non-FLAT state while either venue has a remainder (retry reduce-only on later ticks / a timer, block new entries), and write the closed_trade summary only when both legs are flat.

**Reproduction**

Ran the repository's strategy.py with stub venues: same entry as above, both entry legs fill 0.6 (status OPEN, risex short 0.6 @100.39, arcus long 0.6 @100.01). Three seconds later both books are 99.99/100.01 (reverted). The Arcus exit SELL 0.6 fills; the RISEx exit BUY 0.6 raises TimeoutError and the retry raises again. Observed calls: risex [SELL 0.6, BUY 0.6 reduce_only, BUY 0.6 reduce_only], arcus [BUY 0.6, SELL 0.6 reduce_only]. Expected: the symbol stays non-FLAT with 0.6 still owed on RISEx. Actual: status=FLAT, open_qty=0, venue position risex -0.6 / arcus 0, and a closed_trade (qty 0.6, gross_usd -0.012, net_usd -0.012, reason reverted) was recorded for a trade that is still short 0.6 on one venue.

### 6. Medium: Taker prototype: max_trades_per_session is checked in on_book but consumed later inside _enter_pair, so signals evaluated before the event loop yields all pass the cap

`risex-arcus-open/strategy.py:170`

```
            if not in_window or now < st.cooldown_until_ns or self.session_trades >= self.cfg.max_trades_per_session:
                st.persist_count = 0
                return
```

The cap documented as the 'hard safety cap for 0->1 validation' is evaluated only in the synchronous on_book path, which then schedules _enter_pair with asyncio.create_task (line 186). The counter is incremented inside the task (`self.session_trades += 1`, line 286) and _enter_pair re-checks only the per-symbol status (line 275). A created task does not run until the caller yields, so every symbol whose signal is evaluated before the loop next runs sees the old counter. That is the normal case at the US open, the only window this engine trades: the dislocation hits all watched symbols together and the websocket readers call on_book inline for frames that are already buffered. Each extra pair is two real IOC orders of --notional. Fix: reserve the slot where the check is made (increment in on_book before _spawn) or re-check the session counter at the top of _enter_pair before any state change.

**Reproduction**

Ran the repository's strategy.py with stub venues that always fill: StrategyConfig(symbols=the 8 DEFAULT_SYMBOLS, max_trades_per_session=1, dry_run=False), anchors 0.0, clock inside the window. Without awaiting in between, call on_book for each of the 8 symbols with RISEx 100.49/100.51 and Arcus 99.99/100.01, advance the clock 2 s, call on_book for each of the 8 again, then await wait_pending_tasks(). Expected: session_trades == 1 and one entry pair. Actual: session_trades == 8, 8 entry orders on each venue, all 8 symbols OPEN.

### 7. Medium: Taker prototype: SIGINT/SIGTERM shutdown closes the clients with pairs still OPEN and persists nothing about them; the next start is FLAT for every symbol

`risex-arcus-open/run_open.py:135`

```
        log.info("Shutting down; waiting for any in-flight orders...")
        await engine.wait_pending_tasks()
```

The shutdown path only awaits tasks already in flight (engine.wait_pending_tasks()), saves the basis anchors and closes both venue clients. Symbols whose state is OPEN are neither exited nor written anywhere (latest_anchors.json holds anchors only). The entry window is 14:30-14:35 UTC and max_hold_s is 300 s, so stopping the process within minutes of the window - the normal way to end a session - is exactly when pairs are open. After exit nothing manages the two legs; on the next start every _SymbolState is FLAT, so the engine can enter a second pair on top of the forgotten one and the exit logic never applies to the old position. Fix: on shutdown call _exit_pair for every OPEN symbol, or at minimum log the open pairs at error level and persist status/direction/open_qty so the next start restores them.

**Reproduction**

Ran the repository's run_open.run() with the two venue clients and the spec fetchers replaced by stubs (live mode, symbol NVDA, anchor 0 from --anchors-json, window 00:00:00-23:59:59, stub books RISEx 100.39/100.41 vs Arcus 99.99/100.01 every 0.4 s, stubs fill every IOC), then delivered SIGINT to the process after the entry. Log: 'ENTRY RESULT open-NVDA-1 | rx=FILLED qty=0.6 ... ax=FILLED qty=0.6', 'Shutting down; waiting for any in-flight orders...', 'Shutdown complete. Closed trades: 0'. Orders seen by the stubs: risex [SELL 0.6], arcus [BUY 0.6]. Expected: reduce-only exits on both venues, or the open pair persisted and reported. Actual: no exit order; the only state written is latest_anchors.json = {"NVDA": 0.0}; both positions stay open.

### 8. Medium: Hard stop-loss uses reset-on-boundary (tumbling) 1 h / 24 h baselines, so a loss straddling a window boundary reaches almost twice the configured limit without tripping

`qfex-rwa-mm/src/risk/stop_loss.rs:123`

```
        if now.saturating_sub(self.hour_start_ms) >= 3_600_000 {
            self.hour_start_equity = Some(equity);
            self.hour_start_ms = now;
        }
        if now.saturating_sub(self.day_start_ms) >= 86_400_000 {
            self.start_equity = Some(equity);
            self.day_start_ms = now;
        }
```

StopLossGuard is documented as keeping rolling 1 h and 24 h equity baselines (stop_loss.rs:7) and hourly_stop_loss_usd / daily_stop_loss_usd are the only automatic loss bounds of the live maker (6 / 12 USD on 300 USD in config/qfex_300u.toml). update_and_check compares equity with one baseline per window and, once 3,600,000 ms / 86,400,000 ms have elapsed, overwrites the baseline with the current equity. Drawdown already accumulated in the window is forgiven at that instant, so 'loss over any trailing hour / day stays below the limit' does not hold: just under the limit before the boundary plus just under the limit after it is accepted. Both windows are initialised at the same instant, so the daily reset coincides with an hourly reset. Because drawdown is measured from the window-start equity and not from the highest equity in the window, a give-back after a gain is also under-counted. LIVE_AUDIT.md's check-then-advance order only covers the single observation that crosses the boundary. Reported by economics and math; merged. Fix within the design: keep a time-ordered deque of (ts, equity) samples (or the running maximum over the trailing window) and compare current equity with the maximum equity seen in the trailing 1 h / 24 h; persist that structure in the checkpoint.

**Reproduction**

Unit test added to a scratch copy of the crate calling StopLossGuard::new(0) then update_and_check(equity, now_ms, 6, 12). Hourly: (300, 0), (300, 3_000_000), (294.10, 3_600_000), (288.20, 3_660_000) -> [None, None, None, None], hour_start_equity ends at 294.10, tripped_reason None. Expected: HOURLY_STOP_LOSS_BREACHED by the fourth call, since 11.80 USD was lost in 11 minutes against a 6 USD limit. Daily: (300, 0), (300, 79_200_000), (294.10, 82_800_000), (288.20, 86_400_000), (282.30, 90_000_000), (276.40, 93_600_000) -> None on every call, start_equity ends at 288.20: 23.60 USD lost in 4 hours against a 12 USD daily limit (expected DAILY_STOP_LOSS_BREACHED at the fifth call). Give-back: (300, 0), (305.90, 600_000), (294.10, 1_200_000) -> [None, None, None] although equity fell 11.80 in 10 minutes.

### 9. Medium: Lighter jump detector returns 0 bps for any jump that follows more than 1 s without a book update, so the jump-cancel (and the LIGHTER_RET_EXTREME halt) never fires

`qfex-rwa-mm/src/marketdata/lighter_ws.rs:166`

```
                if dt > RET_MAX_LOOKBACK_MS {
                    break;
                }
```

LighterLocalBook::to_signal computes ret_150ms_bps by walking mid_history newest to oldest and stopping at the first sample older than RET_MAX_LOOKBACK_MS (1000 ms). The mid is piecewise-constant between book events, so the right reference for 'mid 150 ms ago' is the newest sample at or before now-150 ms, however old. When the previous sample is more than 1000 ms old the loop breaks before reaching it, ref_mid stays None and the result is 0. 50-150 ms after the jump the only sample inside the lookback is the post-jump sample itself, which the `dt >= RET_MIN_WARMUP_MS` fallback adopts as its own reference (again 0), and after 150 ms the age guard forces 0. The jump is never reported. evaluate_quote (quote_engine.rs:354-362) only sets the emergency cancel and the 600 ms cooldown when |ret_150ms_bps| >= lighter_jump_cancel_bps, so the resting quote on the toxic side stays in the book; the basis-EMA defence has a larger threshold (2.50 vs 1.50 bps in the shipped config) and no cooldown. A quiet per-symbol book is an expected state (FastAnchorSignal.age_ms, test quiet_lighter_book_with_live_ws_does_not_halt). The same logic is duplicated in go-marketdata/internal/orderbook/book.go:285 (FastAnchorRet150Bps), which publishes 0.0000 for the same input. Fix: take the newest sample with t <= target_ts as the reference regardless of its age (keep one sample older than the window when pruning mid_history) and keep the 1000 ms limit only for the warm-up fallback; or return 'unknown' and treat it as unsafe instead of 0.

**Reproduction**

Unit test in a scratch copy of the crate: LighterLocalBook snapshot 99.99 / 100.01 at t0 = 1_000_000 ms, then one delta to 100.09 / 100.11 (+10.0 bps) at t0 + gap; to_signal(t1 + offset, 3).ret_150ms_bps for offsets 0, 1, 49, 50, 100, 150, 151 ms. gap 900 ms (control): 10.000 at +0..+100 ms, 0 from +150 ms. gap 1000 ms: 10.000 at +0 ms, then 0. gap 1001, 1200 and 5000 ms: [0, 0, 0, 0, 0, 0, 0]. Expected for every gap: +10.0 bps >= lighter_jump_cancel_bps 1.50, so emergency_cancel_ask and the 600 ms ask cooldown. Actual: 0, no cancel. The Go copy, tested the same way in a scratch copy of go-marketdata: FastAnchorRet150Bps = 10.0000 for a 900 ms gap and 0.0000 at +0, +1, +50, +100 ms for 1200 ms and 5000 ms gaps.

### 10. Medium: A residual position below min_notional/min_qty forces that side to reduce-only, compute_order_qty returns None, and the engine stops quoting that side (and cannot close the residual outside RTH)

`qfex-rwa-mm/src/strategy/quote_engine.rs:457`

```
        let reduce_only = need_reduce_long;
        let is_reducing = need_reduce_long;
```

evaluate_quote forces the ask to reduce-only whenever pos_qty > 0 (and the bid whenever pos_qty < 0, lines 414-415), regardless of can_open_short / can_open_long. compute_order_qty(reduce_only = true) sizes from |pos| only: when |pos| <= 1.25 x target it calls close_all_qty(|pos|), which returns None if the lot-rounded |pos| is below effective_min_qty() or |pos| x price < min_notional (lines 246-264). There is no fallback, so with a residual below the venue minimum that side is never quoted. Inside RTH the maker becomes one-sided and can only add inventory in the direction it already holds until the position is large enough to sell; outside RTH (reduce-only mode) both sides are None and the residual is carried through the closed session. The engine produces such residuals itself: the 1.25 factor is unrelated to the instrument minimum, so a position just above the threshold is reduced by floor(target/lot) and leaves about 0.25-0.30 x order_notional (below a 5 USD min_notional for 15 USD markets); a partially filled reduce-only or opening order that is then cancelled by a requote/emergency cancel does the same. Reported by flow and math; merged. Fix that keeps the design: when choosing a partial reduce size close everything if the remainder would be below min_qty / min_notional; and when the reduce-only size is not placeable and opening in that direction is allowed, quote a normal order (e.g. target + |pos| rounded to lot) or raise an operator alert instead of silently returning None.

**Reproduction**

Tests added to the crate's own test module in a scratch copy (mock_spec: tick 0.01, lot 0.01, min_quantity 0.01, min_notional 5; valid Lighter signal; basis EMA None). A: order_notional_usd 35, book 49.99 / 50.01, is_rth = true, position_qty = +0.05 (2.50 USD) -> bid Some(49.99 x 0.71), ask None; control with position 0 -> bid 0.71 and ask Some(50.01 x 0.70). Expected: an ask is quoted. B: order_notional_usd 15, book 62.15 / 62.18, is_rth = false, position_qty = +0.31 -> ask {62.18, 0.24, reduce_only}; after that fill position_qty = +0.07 (4.35 USD) -> bid None, ask None. Expected: a reduce-only ask that takes the position to 0. C: is_rth = true, position +0.07 -> bid {62.15, 0.25}, ask None; position -0.05 -> bid None, ask {62.18, 0.25}. Expected: two-sided quote or a closing order; actual: only the side that grows the position is quoted.

### 11. Medium: Live loop builds a new SIGINT/SIGTERM listener on every iteration, so a signal delivered while the loop body runs is swallowed and no cancel-all happens

`qfex-rwa-mm/src/live.rs:411`

```
            _ = shutdown_signal() => {
```

run_live() calls shutdown_signal() inside tokio::select! at the top of its main loop, so a new future is built each iteration and dropped as soon as any other arm (market wake, exec event, 250 ms tick, markout, summary) wins. shutdown_signal() (live.rs:90-110) registers a fresh tokio::signal::unix::signal(SignalKind::terminate()) and a fresh ctrl_c() each time. Tokio listeners only observe signals delivered after they are created, and the first registration permanently replaces the default OS disposition. So after the first iteration SIGTERM / SIGINT no longer terminate the process, and a signal that lands while the loop is outside the select! (SQLite writes, ledger append, awaiting the exec-state lock, evaluate_quote / reconcile_side for every symbol on every Lighter tick) reaches no listener and is lost: the engine keeps quoting, and under systemd the unit is SIGKILLed at TimeoutStopSec with resting orders left to exchange-side cancel-on-disconnect. The comment at live.rs:89 states the signal must always reach the graceful cancel-all path. The paper loop has the same pattern (paper_exec.rs:321). Fix without changing behaviour: create the listener once before the loop (`let shutdown = shutdown_signal(); tokio::pin!(shutdown);`) and select on `&mut shutdown`.

**Reproduction**

Tokio test added to live.rs in a scratch copy of the crate, using the crate's own shutdown_signal(): a loop of 30 iterations doing `select! { _ = shutdown_signal() => fired, _ = sleep(20 ms) => {} }` followed by a 100 ms 'body'; during the body of iteration 3 the test runs `kill -TERM <own pid>`. Expected: the shutdown arm fires on the next iteration. Actual: fired = false after all 30 iterations (the process was not terminated either, the default disposition having been replaced). Control with the listener created once and pinned outside the loop, same signal timing: fired = true.

### 12. Medium: Mainnet write interlock checks the --env label, not the endpoint: with QFEX_TRADE_WS_URL set, --env uat --live trades on mainnet without --confirm-mainnet and with UAT-labelled risk state

`qfex-rwa-mm/src/main.rs:94`

```
    if (cli.probe_rtt || cli.live) && cli.env == NetworkEnv::Mainnet && !cli.confirm_mainnet {
        bail!("refusing to run mainnet write operation without explicit --confirm-mainnet");
    }
```

The only gate on mainnet writes compares the CLI label with NetworkEnv::Mainnet. The endpoint the engine authenticates to and places orders on is resolved separately in config.rs:49-60: NetworkEnv::trade_ws_url returns the QFEX_TRADE_WS_URL environment variable for any env value before it looks at `self` (rest_base and mds_ws_url do the same), and live.rs:383 passes env.trade_ws_url() straight to spawn_qfex_trade_ws_task. --env defaults to uat (main.rs:27) and qfex-rwa-mm/.env.example ships the override with the mainnet host (`# QFEX_TRADE_WS_URL=wss://trade.qfex.com`). With that variable exported, --live or --probe-rtt reaches the mainnet trade host with no --confirm-mainnet, which the comment on main.rs:93 calls an absolute red line. Everything keyed on the label is then wrong as well: session network=uat, ledger_uat.jsonl, qfex_trading_uat.db, and the stop-loss latch is read from and written to stop_loss_uat.json (live.rs:305-306), so a latched stop_loss_mainnet.json does not block the run. Fix without changing the design: derive the effective network from the resolved URLs, or refuse an override whose host is not the selected env's host unless --confirm-mainnet is given, and apply the interlock and the file labels to that effective network.

**Reproduction**

Unit test in a scratch copy of the crate: with QFEX_TRADE_WS_URL=wss://trade.qfex.com set, NetworkEnv::Uat.trade_ws_url() returns "wss://trade.qfex.com" while NetworkEnv::Uat.as_str() is "uat"; without the variable it returns "wss://trade.qfex.io/". Input: that variable exported plus mainnet QFEX_API_KEY / QFEX_API_SECRET, command `qfex-rwa-mm --live --config config/live_300u.toml` (no --env, no --confirm-mainnet). main.rs:94 evaluates (false || true) && (Uat == Mainnet) && true = false, so there is no bail, and live.rs:383 connects to the returned mainnet URL. Expected: refusal with 'refusing to run mainnet write operation without explicit --confirm-mainnet'. Actual: live ALO orders on mainnet recorded as network=uat with risk state in stop_loss_uat.json.

### 13. Low: Taker prototype: closed_trade PnL ignores exit-retry fills - gross and fees come from the first exit attempt only

`risex-arcus-open/strategy.py:409`

```
        gross_rx = float(Decimal(d) * (res_rx.avg_price - st.rx_entry_px) * res_rx.filled_qty) if res_rx.filled else 0.0
        gross_ax = float(Decimal(-d) * (res_ax.avg_price - st.ax_entry_px) * res_ax.filled_qty) if res_ax.filled else 0.0
        total_fees = float(st.entry_fees_usd + res_rx.fee_usd + res_ax.fee_usd)
```

In _exit_pair the remainder of an exit leg is re-sent (lines 391-406) and the result is held in retry_res, but gross_rx / gross_ax multiply by the first attempt's filled_qty and avg_price, and total_fees adds only res_rx.fee_usd + res_ax.fee_usd. The quantity closed by the retry, its (worse, 2.5x-slippage) price and its fee never enter the summary, while `qty` reports the full open quantity. A leg whose first IOC missed contributes exactly 0, so the worst exits look best. net_usd is the evidence this prototype exists to produce. Reported by economics and math; merged (the FLAT-with-residual part is the separate finding at line 438). Fix: accumulate filled quantity, notional and fee over the first attempt and the retry per leg and compute gross and fees from the totals.

**Reproduction**

Ran the repository's strategy.py with stub venues, qty 0.6: entry SELL risex @100.39, BUY arcus @100.01. At exit (both books 99.99/100.01) the first RISEx BUY IOC fills 0, the retry fills 0.6 @101.50, the Arcus SELL fills 0.6 @99.99; both venues end flat. Expected gross = 0.6*(100.39-101.50) + 0.6*(99.99-100.01) = -0.678 USD. Actual closed_trade: gross_usd = -0.012, net_usd = -0.012; the RISEx leg's -0.666 is missing.

### 14. Low: Taker prototype: IOC limit price is rounded away from the BBO, so the 'strict slippage cap' is exceeded by up to one tick

`risex-arcus-open/common.py:183`

```
        return ceil_to_step(px * (Decimal("1") + mult), tick_size)
    elif side.upper() == "SELL":
        return floor_to_step(px * (Decimal("1") - mult), tick_size)
```

compute_ioc_limit_price is documented as a 'grid-aligned aggressive IOC limit price with strict slippage cap'. BUY rounds bbo x (1 + cap) up to the tick and SELL rounds bbo x (1 - cap) down, both away from the BBO, so the price sent is beyond max_slippage_bps by up to one tick. The overshoot is under 1 bp for a 0.01 tick on a 100+ USD stock (the default symbols) and grows with tick/price; the unwind (2x) and retry (2.5x) paths inherit it. For a strict cap the BUY limit must be floored and the SELL limit ceiled to the tick (and the order skipped if that lands inside the BBO).

**Reproduction**

Called the repository function: compute_ioc_limit_price('BUY', 123.45, 15.0, Decimal('0.01')) -> cap price 123.635175, expected 123.63, actual 123.64 (15.39 bp). SELL 123.45 -> expected 123.27, actual 123.26 (15.39 bp). Coarse tick: ('BUY', 9.99, 15.0, Decimal('0.05')) -> actual 10.05 = 60.06 bp against a 15 bp cap (expected 10.00); SELL -> 9.95 = 40.04 bp.

### 15. Low: Taker prototype: the entry window is a fixed 14:30-14:35 UTC, which is the US open only under EST; under EDT the engine trades one hour after the open and samples its anchor through the real open

`risex-arcus-open/strategy.py:62`

```
    window_start_utc_sec: int = 14 * 3600 + 30 * 60   # 14:30:00 UTC (22:30 CST)
    window_end_utc_sec: int = 14 * 3600 + 35 * 60     # 14:35:00 UTC (22:35 CST)
```

The engine only enters while window_start_utc_sec <= sec_of_day <= window_end_utc_sec (lines 150-151, 170) and excludes that interval from the rolling basis anchor (lines 157-160). The dataclass default and the run_open.py CLI defaults are a fixed UTC time. The US cash open is 09:30 America/New_York: 14:30 UTC in winter but 13:30 UTC from the second Sunday of March to the first Sunday of November. In those months the default window is 10:30-10:35 ET: the open dislocation is never traded, the anchor is updated with the 13:30 UTC open spike it is meant to exclude, and entries are taken an hour later with thresholds calibrated for the open. Nothing warns. Fix: derive the window from 09:30 New York time for the current date (qfex-rwa-mm already has an ET conversion), or refuse to start when the configured UTC window does not match it.

**Reproduction**

Default StrategyConfig, date 2027-03-15 (EDT in force since 2027-03-14). 13:30:05 UTC (09:30:05 ET, five seconds after the open): sec_of_day 48605 < 52200, in_window = False (expected True), so no entry is evaluated and the basis sample is appended to the anchor history. 14:30:05 UTC (10:30:05 ET): in_window = True (expected False). On 2027-03-08 (EST) 14:30:05 UTC gives True as intended. Values computed with the repository's StrategyConfig defaults.

### 16. Low: Taker prototype: ARCUS_ENV fails open to mainnet for any value other than the exact string 'testnet', and market specs are always read from mainnet

`risex-arcus-open/arcus_client.py:48`

```
        return "https://api.testnet.arcus.xyz" if self.env == "testnet" else "https://api.arcus.xyz"

    @property
    def ws_url(self) -> str:
        return "wss://api.testnet.arcus.xyz/v1/ws" if self.env == "testnet" else "wss://api.arcus.xyz/v1/ws"
```

ArcusCredentials.from_env accepts any string for ARCUS_ENV and rest_base / ws_url compare it with the single literal 'testnet'; every other value (test, staging, uat, sandbox, a typo) selects the mainnet REST and WS hosts with no error or warning, so with --live a mistyped non-production value places real IOC orders. The selection is also not applied consistently: run_open.py:62 and smoke_test.py call fetch_arcus_markets(set(syms)) without a base, so marketId, tickSize and stepSize always come from mainnet (default argument of fetch_arcus_markets) even when ARCUS_ENV=testnet sends the signed orders to the testnet socket. Fix: validate ARCUS_ENV against {mainnet, testnet} and raise on anything else, and pass the selected environment's base URL to the spec fetcher so specs, books and orders refer to the same venue instance.

**Reproduction**

Ran the repository class: ArcusCredentials('0x0', 0, 'k', 's', env=e).rest_base / .ws_url for e in ('test', 'staging', 'uat'). Expected: an error or the testnet hosts. Actual for all three: https://api.arcus.xyz and wss://api.arcus.xyz/v1/ws; only e='testnet' gives https://api.testnet.arcus.xyz. Second state: ARCUS_ENV=testnet with `python run_open.py --live` - run_open.py:62 calls fetch_arcus_markets(set(syms)) whose rest_base defaults to https://api.arcus.xyz, so place_order signs marketId / ticks / steps from the mainnet table for the testnet account; expected the testnet market table.

### 17. Low: Paper engine restarts its order/trade counter at 0 on every run while SQLite and the JSONL loader de-duplicate on those ids globally, so a later paper session silently loses fills and markouts

`qfex-rwa-mm/src/execution/paper_exec.rs:420`

```
                let trade_id = format!("paper-t-{seq_id}");
```

run_paper() initialises `let mut seq_id: u64 = 0;` (line 221) on each start and derives every identifier from it: trade_id paper-t-N, client_order_id paper-<sym>-<side>-N, order_id poid-N (lines 667-668). The paper database and ledger_paper.jsonl are persistent, opened in append mode and shared by all paper sessions; only session_id differs. The persistence layer assumes ids are unique across sessions: fills has `trade_id TEXT PRIMARY KEY` written with INSERT OR IGNORE (sqlite_store.rs:126, 308), markouts has PRIMARY KEY (trade_id, horizon_secs) with INSERT OR IGNORE (183, 379), and orders is upserted ON CONFLICT(client_order_id) updating only order_id / filled_qty / status / updated_ms / last_reason (248), so session 2 overwrites the status of session 1's order row while it keeps session 1's session_id and price. py-analytics repeats the assumption: load_from_jsonl keeps one seen_trades / seen_markouts set for all sessions (loader.py:127-128, 178, 221) and load_dataset merges on trade_id alone (285-295). From the second paper run on the same log_dir, fills and markouts whose counter value was already used are dropped without an error and reports are wrong, contradicting the README's 'session_id isolation, trade_id idempotent de-dup'. scripts/run_qfex_e2e_demo.sh avoids it only by deleting the DB and ledger first. Reported by flow and math; merged. Fix: make paper ids session-unique (prefix with the session nonce) or key the tables and the loader's de-dup sets on (session_id, id).

**Reproduction**

Ran the repository loader on a ledger with two paper sessions as two consecutive runs would write them: session_start paperA + fills paper-t-1, paper-t-2 @35 (one 1 s markout each), then session_start paperB + fills paper-t-1, paper-t-2 @36 (one markout each). load_from_jsonl([ledger], network='paper'): expected 2 sessions, 4 fills, 4 markouts; actual 2 sessions, 2 fills, 2 markouts, all from paperA (prices [35.0, 35.0]). Loading with session_id='paperB' alone returns its 2 fills and 2 markouts, so the loss is the id collision. SQLite: created the fills table from the CREATE TABLE statement in sqlite_store.rs and ran INSERT OR IGNORE for (paper-t-1, paperA, 35) then (paper-t-1, paperB, 36): the table holds only ('paper-t-1', 'paperA', 35.0).

### 18. Low: Error frame for an order that is already PendingCancel is not reconciled: the side stays blocked for 5 s and then forces a cancel-all + Trade WS resync that counts toward the resync kill limit

`qfex-rwa-mm/src/execution/qfex_trade_ws.rs:1030`

```
                    if st
                        .active_orders
                        .get(cid)
                        .is_some_and(|o| o.state == LocalOrderState::PendingPlace)
                    {
```

handle_trade_ws_message(TradeWsEvent::Error) removes the tracked order named by incoming_client_order_id only when it is still PendingPlace. The live loop routinely cancels orders that are still PendingPlace (emergency jump / basis cancels and stale-BBO halts run on every tick), which moves them to PendingCancel before the exchange has answered the add_order. If the exchange then answers that add_order with an error frame (insufficient margin, rate limit, price band), the order is known not to exist but stays in active_orders as PendingCancel. reconcile_side does not place on a side that has an active order and PendingCancel does not refresh last_update_ms, so after pending_order_timeout_ms (5000) stale_pending_details() returns it and live.rs sends ForceResync: cancel-all on every market, WS close, full re-sync, counted in resync_timestamps_ms toward the 'repeated account resyncs' bail. The handler reads incoming_message.type only for the protective commands and never uses it to tell an add_order failure from a cancel_order failure. Fix: when the failed incoming message type is add_order, remove the order in either local state and emit the REJECTED order-state event.

**Reproduction**

Tokio test added to the crate's own test module in a scratch copy, using its fixture() (tracked order cid 'qf-MSTR', BUY, PendingPlace). Frame: {"err":{"code":"X","message":"insufficient margin","incoming_message":{"type":"add_order","params":{"symbol":"MSTR","client_order_id":"qf-MSTR"}}}}. Control, order left PendingPlace: order removed, events [Rejected, OrderStateChanged]. Case, order first set to PendingCancel (what ExecCommand::CancelOrder does): expected the order to be removed and a REJECTED order-state event; actual active_orders still contains 'qf-MSTR' in PendingCancel, the only event is Rejected, the MSTR BUY side still has an active order, and stale_pending_details(now + 5001 ms, 5000) returns ('qf-MSTR', PendingCancel), the condition on which live.rs issues ForceResync('stale_pending_order_timeout').

### 19. Low: A single balances frame without a parseable available_balance is forwarded as equity 0 and permanently latches the persisted hard stop-loss

`qfex-rwa-mm/src/execution/qfex_trade_ws.rs:862`

```
            let _ = event_tx.send(ExecEvent::AccountUpdated(eq.unwrap_or_default()));
```

BalanceResponseEvent::total_equity_usd() returns None when available_balance is absent or not numeric (protocol.rs:388-393). The BalanceResponse handler turns that None into Decimal::ZERO and emits ExecEvent::AccountUpdated(0). run_live feeds it to StopLossGuard::update_and_check, whose first branch after the latch check is `equity <= 0 -> INVALID_OR_NONPOSITIVE_EQUITY` (stop_loss.rs:88-92); the changed guard is checkpointed to stop_loss_<env>.json, the loop cancels everything and exits, and StopLossGuard::restore refuses every later start. 'Unknown equity' and 'equity is zero' are different states: the first is already handled without latching by is_ready_to_quote (requires equity_usd() > 0), but this path turns one incomplete frame (delta-style update, renamed field, null during venue maintenance) into a persistent lock that needs manual editing of the checkpoint. Fix: pass the Option through (or skip AccountUpdated when equity is None) so missing data blocks quoting but only a real non-positive or breached equity latches.

**Reproduction**

Tokio test in a scratch copy of the crate: guard baseline update_and_check(300, ...) -> None. Fed handle_trade_ws_message the frame {"balance_response":{"order_margin":1.5,"position_margin":20.0}} (and, separately, {"balance_response":{"available_balance":null,"order_margin":0.0}}): the event emitted is AccountUpdated(0); update_and_check(0, ..., 6, 12) returns Some("INVALID_OR_NONPOSITIVE_EQUITY"); after checkpoint(), StopLossGuard::restore() fails with 'stop-loss remains latched: INVALID_OR_NONPOSITIVE_EQUITY; reconcile before restarting'. is_ready_to_quote is false after the frame, so quoting was already blocked without the latch. Expected: quoting blocked until a complete balance frame arrives and the checkpoint unchanged.

### 20. Low: RTH gate's holiday and early-close tables end in 2027; from 2028 every exchange holiday is treated as a regular session and the reduce-only-outside-RTH rule is not applied

`qfex-rwa-mm/src/strategy/quote_engine.rs:47`

```
fn is_us_equity_full_holiday_et(year: i64, month: u32, day: u32) -> bool {
```

is_us_rth_epoch_secs() decides whether the engine may open inventory (risk.outside_rth_reduce_only makes everything outside RTH reduce-only). Weekends and DST are computed, but full holidays and 13:00 early closes come from two hard-coded match tables covering 2025-2027 only (the doc comment on line 46 says so). For any later date both return false with no error, log line or fail-closed fallback, so the gate reports RTH on days the underlying US market is shut; nothing at startup checks that the current year is covered. Reported by flow and math; merged. Fix: compute rule-based holidays, load the calendar from configuration, or fail closed (non-RTH / refuse to start) when the year is outside the table.

**Reproduction**

Test in a scratch copy of the crate calling is_us_rth_epoch_secs: 1831734000 (2028-01-17 15:00 UTC = Monday 10:00 ET, Martin Luther King Jr. Day) -> true, expected false. Also true for 2028-02-21 15:00 UTC (Presidents' Day), 2028-04-14 14:00 UTC (Good Friday), 2028-07-04 15:00 UTC, 2028-12-25 15:00 UTC, and for the early close 2028-11-24 18:30 UTC (13:30 ET, day after Thanksgiving). Controls inside the table: 2027-12-24 15:00 UTC -> false and 2027-11-26 18:30 UTC -> false.

### 21. Low: Lighter fast anchor is accepted at any per-market age while the shared WS is alive, so a silently dead channel (healed only after 90 s) drives the basis defence from a frozen mid and pulls the wrong s

`qfex-rwa-mm/src/strategy/quote_engine.rs:210`

```
    if s.mid <= Decimal::ZERO || s.ws_age_ms > filter.max_ws_age_ms {
        return Err("LIGHTER_WS_OFFLINE");
    }
```

check_lighter_signal never reads FastAnchorSignal.age_ms; lighter_filter.max_age_ms (500 in the shipped configs) is parsed but unused. Treating a quiet book as healthy is a stated design choice (test quiet_lighter_book_with_live_ws_does_not_halt), but it leaves no upper bound at all: ws_age_ms is refreshed by any frame on the shared connection, and the only per-channel recovery is the silent-channel resubscribe after 90,000 ms (lighter_ws.rs:596-603). During that interval lighter_valid is true, so risk.require_lighter_online is satisfied by a dead channel; ret_150ms_bps is forced to 0, disabling the jump cancel; and the basis defence at lines 364-373 compares the frozen Lighter mid with the moving QFEX mid, which inverts its meaning: when QFEX falls, (stale_lighter - qfex) rises, dev >= basis_defend_bps and the ASK is emergency-cancelled while the BID, the side being run over, stays up. live.rs:745-762 also keeps feeding the frozen mid into the basis EMA. Fix that keeps the quiet-book behaviour: enforce a separate per-market bound (a few seconds, well below the 90 s heal) in check_lighter_signal for opening quotes and for the EMA update.

**Reproduction**

Test added to the crate's own test module in a scratch copy: FastAnchorSignal {mid 100.00, spread 1 bp, ret_150ms_bps 0, age_ms 60_000, ws_age_ms 3}, risk.require_lighter_online = true, basis_ema_bps = Some(0), QFEX book 99.89 / 99.91 (10 bp below the frozen anchor), flat, RTH. check_lighter_signal -> Ok(()). evaluate_quote -> lighter_valid = true, basis_defend_triggered = true, emergency_cancel_ask = true, ask None, bid Some(99.89 x 0.16). Expected with a 60 s old anchor and require_lighter_online: a halt (or at least no new opening bid). Actual: only the ask is pulled and the bid keeps being posted down the move.

### 22. Low: A threshold of 0 for lighter_jump_cancel_bps or basis_defend_bps is accepted by config validation and permanently cancels the bid (inclusive comparisons, bid branch tested first)

`qfex-rwa-mm/src/strategy/quote_engine.rs:354`

```
        if sig.ret_150ms_bps <= -mcfg.lighter_jump_cancel_bps {
```

The jump and basis defences compare with inclusive operators (lines 354, 358, 367, 370) and the bid branch is tested first. AppConfig::require_live_sections (config.rs:354-367) validates only the stop-loss limits, pending timeout, max_combined_notional_usd, order_notional_usd and max_net_inventory_usd; lighter_jump_cancel_bps, basis_defend_bps and the other per-market thresholds accept zero or negative values. ret_150ms_bps is exactly 0 whenever the Lighter book has been quiet for more than 150 ms, so a threshold of 0 - the natural way to write 'disabled' - satisfies `0 <= -0` on every evaluation: the bid is emergency-cancelled and its cooldown pushed 600 ms ahead on each tick while the ask keeps quoting, so the engine only sells. basis_defend_bps = 0 does the same whenever the basis sits on or below its EMA. Fix: reject non-positive values for these thresholds in require_live_sections, or treat 0 explicitly as 'disabled'.

**Reproduction**

Tests added to the crate's own test module in a scratch copy (mock_mcfg, flat, RTH, book 62.15 / 62.18, Lighter signal mid 62.165, ret_150ms_bps 0, age 300 ms). Shipped threshold 1.5: bid {62.15, 0.25} and ask {62.18, 0.25}. lighter_jump_cancel_bps = 0: emergency_cancel_bid = true, lighter_jump_triggered = true, bid None, ask {62.18, 0.25}, note LIGHTER_JUMP_DEFEND. basis_defend_bps = 0 with basis_ema_bps = Some(0): emergency_cancel_bid = true, basis_defend_triggered = true, bid None, ask Some, note BASIS_DEFEND. Expected in both cases: both sides quoted (or the config rejected at load).

### 23. Low: daily_summary row is labelled with the last day's date but aggregates every day in the dataset (fills, volume, start equity, equity delta, max drawdown)

`py-analytics/qfex_analytics/organizer.py:256`

```
        report_date = ov.get("report_date") or fmt_date_utc(ov.get("end_ts_ms"))
```

compute_review aggregates over every fill, markout and account snapshot in the loaded dataset and sets report_date = fmt_date_utc(end_ts_ms), the UTC date of the newest record (review.py:315). organize_dataset upserts those whole-dataset totals into daily_summary.csv keyed by that single date. The CLI has no date filter (only --session-id / --network / --mode), and the documented post-close job runs `report` every day against the same persistent database and ledger. From the second trading day on, the row for day D holds cumulative volume and fill count since the database was created, the first day's start equity, the equity delta over the whole history and a drawdown whose peak may be days old, all presented as that day's figures. Fix: restrict the dataset to the report date before computing the daily row (or add --date / --since / --until), or key the row by the covered range.

**Reproduction**

Ledger JSONL with two live sessions: 2026-12-15 15:00 UTC equity 300, one fill of 100 USD notional at 16:00, equity 290 at 20:00; 2026-12-16 15:00 UTC equity 290, one fill of 50 USD at 16:00, equity 291 at 20:00. Ran `PYTHONPATH=py-analytics python3 -m qfex_analytics.cli report --ledger ledger.jsonl --out-dir out` (exit 0). Expected daily_summary.csv row for 2026-12-16: fills_count 1, volume_usd 50, start_equity_usd 290, equity_delta_usd +1, max_drawdown_usd 0, and a separate row for 2026-12-15. Actual: a single row report_date=2026-12-16, sessions=2, fills_count=2, volume_usd=150.0000, start_equity_usd=300.0000, end_equity_usd=291.0000, equity_delta_usd=-9.0000, max_drawdown_usd=10.0000.

### 24. Low: Hard stop-loss latch is found only through log_dir relative to the working directory; the migration guard looks in logs/ only, so another shipped config or another cwd restarts with a fresh baseline

`qfex-rwa-mm/src/live.rs:307`

```
    let legacy_risk_paths = [
        PathBuf::from("logs").join(&risk_filename),
        PathBuf::from("qfex-rwa-mm/logs").join(&risk_filename),
    ];
    ensure_no_unmigrated_stop_loss_checkpoint(&risk_path, &legacy_risk_paths)?;
```

The latch lives in <runtime.log_dir>/stop_loss_<env>.json (live.rs:305-306) and StopLossGuard::restore treats a missing file as a brand-new guard (stop_loss.rs:36-38). ensure_no_unmigrated_stop_loss_checkpoint exists so that a changed log_dir cannot silently drop the latch (comment at live.rs:112), but it only looks at the hard-coded relative paths logs/ and qfex-rwa-mm/logs/. The repository ships two configs for the same 300 USD live account with different directories: config/qfex_300u.toml has log_dir = "data/qfex" (the README run command) and qfex-rwa-mm/config/live_300u.toml has log_dir = "logs". A latch written under data/qfex is invisible when the engine is next started with the crate-local config, and, because every path is relative, also when the same config is used from another working directory (repo root vs qfex-rwa-mm/). The engine then takes the already-reduced equity as its new hourly and daily baseline and quotes again, although README rule 3 says a triggered hard stop refuses restart until a human reconciles. Fix without changing the design: resolve log_dir to an absolute path at load and make the latch discoverable independently of the chosen directory (scan the directories of both shipped configs, or keep the latch in a fixed per-env location) and refuse to start when a latched or pending checkpoint for the env exists elsewhere.

**Reproduction**

Test added to live.rs in a scratch copy of the crate, run in a temporary working directory. Run 1 (log_dir data/qfex): update_and_check(300) then (293) with limits 6 / 12 -> HOURLY_STOP_LOSS_BREACHED, checkpoint written to data/qfex/stop_loss_mainnet.json; restore from that path fails with 'stop-loss remains latched: HOURLY_STOP_LOSS_BREACHED (dd=$7.0000 >= $6.00); reconcile before restarting' (control). Run 2 with the statements of live.rs:305-313 for log_dir = "logs": ensure_no_unmigrated_stop_loss_checkpoint("logs/stop_loss_mainnet.json", ["logs/stop_loss_mainnet.json", "qfex-rwa-mm/logs/stop_loss_mainnet.json"]) -> Ok(()), and StopLossGuard::restore("logs/stop_loss_mainnet.json") -> a fresh guard (start_equity None, tripped_reason None). Expected: startup refused because a latched checkpoint for mainnet exists. Actual: the engine would start and set a new baseline at the post-loss equity.

### 25. Low: Live stop-loss is evaluated only when a balance frame arrives and the cached balance has no age bound, so a silent balances channel leaves quoting enabled with the loss limit frozen

`qfex-rwa-mm/src/live.rs:506`

```
                    Ok(ExecEvent::AccountUpdated(equity)) => {
                        let previous = stop_loss.clone();
                        let breach = stop_loss.update_and_check(
                            equity,
                            now_ms(),
                            risk_cfg.hourly_stop_loss_usd,
                            risk_cfg.daily_stop_loss_usd,
                        );
```

Every other risk input is age-checked before quoting (QFEX BBO: qfex_bbo_max_age_ms; Lighter WS: max_ws_age_ms; pending orders: pending_order_timeout_ms), but equity is not. The only live caller of StopLossGuard::update_and_check is this ExecEvent::AccountUpdated arm, which fires solely from TradeWsEvent::BalanceResponse (qfex_trade_ws.rs:856-862). AccountExecutionState stores `balance` without a receive timestamp, is_ready_to_quote (qfex_trade_ws.rs:109-120) only requires balances_synced && equity > 0, and nothing polls balances (the periodic reconcile queries orders). If the balances stream stops delivering frames while the socket stays up, or the venue pushes balances only on cash events and not on mark-to-market moves, the engine keeps opening inventory with the hourly / daily stop evaluated against the last frame it happened to receive; the gap between true and evaluated equity is bounded only by max_combined_notional_usd times the adverse move. Fix: timestamp each balance frame, add balance age to is_ready_to_quote while any position or order is open, and re-evaluate the stop on the 250 ms tick from a locally marked equity and/or poll balances on the reconcile interval.

**Reproduction**

Tokio test in a scratch copy of the crate using the crate's fixture() (one balance frame, equity 100, all sync flags set): is_ready_to_quote(now) = true and is_ready_to_quote(now + 36_000_000 ms), i.e. ten hours after the last balance frame with no further frame, = true; expected false once the equity sample is older than a bound. `grep update_and_check` over the live path gives one call site, live.rs:508, inside the AccountUpdated arm, so with no balance frame the stop is never re-evaluated. State: baseline 300, no further balance_response frames, positions accumulated and the underlyings fall so that true equity is below 288 (daily limit 12). Expected: quoting blocked or DAILY_STOP_LOSS_BREACHED. Actual: update_and_check is not called again and evaluate_quote keeps producing orders.

### 26. Low: UDS publisher takes the bootstrap snapshot before registering the subscriber, so a feed_status / invalidation published in between is never delivered to the new subscriber

`go-marketdata/internal/publisher/uds_pub.go:142`

```
		for _, frame := range p.SnapshotFrames() {
			select {
			case sub.ch <- frame:
			default:
			}
		}
		p.mu.Lock()
		p.subs[sub.id] = sub
		p.mu.Unlock()
```

Serve() copies SnapshotFrames() (cached venue status and cached BBOs) into the new subscriber's channel and only afterwards inserts the subscriber into p.subs. Publish() runs concurrently from the feed goroutines: it updates the cache (cacheMu) and fans out to p.subs (mu). An event published after SnapshotFrames() returned and before `p.subs[sub.id] = sub` is in neither the snapshot nor the live fan-out for that subscriber. If that event is feed_status{connected:false} or a per-symbol invalidation, the Rust client keeps the replayed 'connected' status and the replayed book and is never told to clear them; the README rule that a Go feed drop cancels quotes then rests only on the consumer-side age guards (qfex_bbo_max_age_ms, Lighter ws age) instead of the immediate clear + cancel in apply_gateway_line. The window is a few statements wide, hence low. Fix: register the subscriber and enqueue the snapshot under the same lock Publish takes for fan-out (or hold cacheMu across snapshot + registration).

**Reproduction**

Go test in package publisher in a scratch copy of go-marketdata (publisher state built as NewUDSPublisher builds it; the listener is not needed). Publish feed_status{venue qfex_mds, connected true} and qfex_bbo NBIS-USD 35.10 / 35.14; then execute Serve()'s statements for one subscriber in order - the snapshot loop of lines 142-147, then one Publish(feed_status{qfex_mds, connected false, reason 'ws closed'}) as a feed goroutine would issue, then the registration of lines 148-150. Subscriber channel contents: {"type":"feed_status","venue":"qfex_mds","connected":true,...} and the NBIS-USD qfex_bbo frame. Publisher cache afterwards: only feed_status connected:false. Expected: the subscriber receives the disconnect frame. Actual: it holds connected:true plus a BBO the publisher has already dropped, and nothing later re-sends the disconnect.

### 27. Low: Fees are structurally zero in the ledger, summary and analytics: fills hard-code fee_usd = 0 and the exchange-reported cumulative `fees` is parsed and never used, while the reported realised PnL is gr

`qfex-rwa-mm/src/execution/qfex_trade_ws.rs:1343`

```
                    fee_usd: Decimal::ZERO, // QFEX Maker 0 bps
```

The live path books every fill with fee_usd = 0 (here and at line 1426), so the ledger's fee total, the per-fill fee_usd column in SQLite / JSONL and py-analytics' fee line can never be non-zero. The venue's own number is available - BalanceResponseEvent.fees is parsed in protocol.rs - but nothing reads it: live.rs:644-650 forwards only realised_pnl, unrealised_pnl and net_funding into the summary. The summary and report therefore pair an exchange 'realised' figure that is gross of fees with a fee line of 0. The repository's own captured mainnet frame (protocol.rs:604-614) shows this matters: deposit + realised_pnl - fees + net_funding equals available_balance to 7 decimals, i.e. realised_pnl excludes fees, and fees were 47% of realised PnL on that account. Any fee the venue charges (schedule change away from 0 bp maker, a fill classed as taker) inflates the reported economics used to keep or promote markets; only the equity curve stays right. Fix: carry the per-execution fee / liquidity flag from the order response when present, and add the balance `fees` field (delta since session start) to the summary and account snapshots so analytics reports net = realised + funding - fees and can cross-check it against the equity delta.

**Reproduction**

Input: the balance frame in protocol.rs:604-614 (deposit 81.950137, realised_pnl 33.2033899, fees 15.5237547, net_funding 0.495632, available_balance 100.1254042). 81.950137 + 33.2033899 - 15.5237547 + 0.495632 = 100.1254042, so the venue's realised_pnl is before fees. In the tree, a search for `.fees` outside protocol.rs returns no reader, the two fill constructors set fee_usd: Decimal::ZERO (qfex_trade_ws.rs:1343, 1426), and the summary tuple at live.rs:644-650 carries realised_pnl, unrealised_pnl and net_funding only. Expected report for that account: realised +33.2034, fees 15.5237, funding +0.4956, net +18.1753 = equity gain on the 81.9501 deposit. Actual: realised 33.2034 and funding 0.4956 with fees 0 on every fill and in every total; realised + funding (33.70) overstates the equity gain (18.18) by 85%.

### 28. Low: Live engine trusts whatever process listens on the market-data socket (default /tmp/fhft_qfex_md.sock): no peer or ownership check on the feed that drives order prices

`qfex-rwa-mm/src/marketdata/uds_client.rs:187`

```
            match UnixStream::connect(&uds_path).await {
```

In gateway mode (config/qfex_300u.toml: use_external_gateway = true) every QFEX BBO and Lighter anchor the live engine quotes from arrives over a Unix socket whose default path is the predictable, world-writable-directory path /tmp/fhft_qfex_md.sock (config.rs:189). The client connects to whatever listens there, retries forever, and applies every line with no authentication: no SO_PEERCRED uid check, no ownership or mode check of the socket or its directory, no shared secret; `seq` is not validated and recv_ms is taken from the message and only clamped to now (uds_client.rs:52-56), so the sender also decides how fresh its data looks to the QFEX_BBO_STALE gate. The publisher does not own the name either: it creates the directory 0755, unlinks whatever is at the path, binds, and discards the chmod result (uds_pub.go:65-75). In a sticky /tmp another uid that binds the path first cannot be unlinked by the gateway (it exits with 'remove stale socket'), while the engine attaches to the foreign listener. The engine holds the trading credentials and the feed is its only input for price, inventory valuation, the jump / basis defences and the per-market halts, so any other local account or compromised low-privilege process can steer or freeze real orders. This is a local-attacker precondition, hence low. Fix keeping the two-process design: put the socket in a 0700 directory owned by the trading user (e.g. $XDG_RUNTIME_DIR), fail in the gateway if chmod fails, reject the connection in the client unless the peer uid equals the engine's uid, and stamp receive time locally.

**Reproduction**

Traced against the tree; the two-uid run itself was not executed (this review environment cannot create sockets), so treat the end-to-end step as a stated scenario. Verified in the code: uds_client.rs:185-190 connects and reads lines with no check between connect and apply_gateway_line (a search of the file for peer_cred / SO_PEERCRED / metadata / permissions finds nothing); apply_gateway_line stores a qfex_bbo with the sender's recv_ms clamped to now (lines 52-68) and clears all QFEX books on feed_status{venue:qfex_mds, connected:false} (lines 129-135). Scenario: engine started before md-gateway (or after it exited and removed the socket); local uid B listens on /tmp/fhft_qfex_md.sock and writes every 100 ms {"type":"qfex_bbo","symbol":"NBIS-USD","best_bid":"35.10","best_bid_qty":"20","best_ask":"35.14","best_ask_qty":"15","recv_ms":<now>} plus matching lighter_book frames while the real market moves to 36.00 / 36.04. Expected: the engine refuses a feed not served by its own gateway and stays halted. Actual per the code path: the book is always fresh and valid, so the resting SELL at 35.14 is not cancelled; sending feed_status connected:false every 200 ms instead keeps the books cleared and the engine unable to quote or reduce.

---

Judge's submission `0711ffeaa45964eb5e03c128366c49b2a267d22814ab7963226758663ed71cf4`, accepted on the IdentityMD network. Acceptance means the report met the job's checks;
it is not a guarantee that the code has no other defects.
