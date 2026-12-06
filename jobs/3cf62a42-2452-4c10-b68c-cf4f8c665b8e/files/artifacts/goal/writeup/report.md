**Consumer mobile encrypted file vaults: market assessment**

Evidence snapshot: **6 December 2026**. Scope: consumer iOS and Android apps for private personal documents, photos, videos and other files. This report synthesizes all 25 supplied research results and the goal's three episodes of notes, with selected primary-source rechecks during write-up.

**The strongest opportunity is a private mixed-file library with dependable recovery and exit.** Encryption and offline viewing are already common. The differentiation to test is organization plus user-controlled backup, demonstrated replacement-phone restore and export preserving originals and structure. This is a product hypothesis, not a measured market-size or willingness-to-pay finding.

Cryptomator's device-local mode is the closest established cross-platform benchmark. Disk Decipher on iOS and DroidFS on Android offer format portability through more technical workflows. Truvark, Tella and LibreCrate demonstrate other parts of the proposition. Commercial media vaults bring familiar galleries and large accumulated audiences. These are fit assessments, not security rankings. Sources: b03–b05; [Cryptomator][cm-android], [Disk Decipher][dd-local], [DroidFS][droid-readme].

Free built-ins cover simple hiding and device-handoff needs. Cloud services win on automatic remote copies and convenient replacement-device access. Switching requires spare space, usable secrets and confidence that originals and organization survived. A local entrant must address these advantages and costs together.

**Scope and evidence.** Direct competitors have evidence of an app-encrypted, device-resident library with local import, access, organization and export without a mandatory app-service account/cloud backend. Optional backup is compatible with this definition. Store purchases and license activation are separate dependencies. Cloud-backed modes are classified separately; media-only products cannot replace a general-file library. Provisional means a necessary property is unproved; adjacent means overlapping use without equivalent library scope.

“Direct” is an architecture/workflow assessment, not a security certification. Labels: **S** = contributor inspected release source/package; **D** = publisher documentation; **M** = marketing/store declaration; **A** = scoped independent assessment; **R** = customer report; **I/U** = inference/unknown. Source inspection is not runtime verification. Privacy labels are self-declared; historical audits do not certify current releases.

No contributor or writer ran these apps. Offline cold starts, extended disconnection, current-binary traffic, large-library performance and actual restores remain untested. Android discovery initially favored F-Droid, then expanded commercial coverage. US storefront/USD is a comparison convention; EUR offers remain EUR. VPNs, browsers, ad blockers, anonymity tools, password managers and desktop-only products are excluded. Desktop references concern mobile backup/exit only.

**Direct and provisional competitors.** Versions identify assessed evidence, not guaranteed delivered builds. Accepted file types and built-in preview formats differ.

| Product / identity | Classification, storage and dependencies | Local operations, organization and usability |
|---|---|---|
| **Cryptomator — Skymatic**. iOS 3.2.1, ID 1560822163; Android 3.0.0, Play org.cryptomator / org.cryptomator.freemium; F-Droid variants. | **Direct, general files with writes enabled.** User-selected encrypted folder; no service signup. Free mode mainly reads existing vaults. **S/D.** | iOS On My iPhone via Other File Provider; Android Local storage. Folders/import/export; iOS Files, Android 3.0 system picker, thumbnails and folder search. Offline activation/receipt behavior U. b04-cryptomator; [iOS][cm-ios], [setup][cm-setup], [operations][cm-files]. |
| **Disk Decipher — Richard Huveneers**. iOS/iPadOS 17+, 7.2.6, ID 516538625; no Android edition. | **Direct, general files.** Local encrypted container; no service signup. Linked/remote modes differ. **D.** | Files/Photos/share import, folders, previews, playback, plaintext/encrypted-ZIP export. Format/filesystem choices add complexity; cold offline launch U. b03-ios/b08; [overview][dd-home], [Local Disk][dd-local]. |
| **DroidFS — Hardcore Sushi**. Android 5+, 2.3.3; sushi.hardcore.droidfs, F-Droid/APK. | **Direct, general files.** gocryptfs/CryFS local directories or hidden app-private volumes. No account; inspected manifests lack network permission. **S/D.** | Recursive import/export, rename/move/sort, PDF/text/media viewers; external viewers for other types. No global search/tags surfaced. SD/path restrictions complicate use. b04-droidfs; [docs][droid-readme], [distribution][droid-store]. |
| **Truvark — Lukas Pieper**. Android 12+, 2.1.0; de.lukaspieper.truvark, F-Droid. | **Direct, general-file storage; media viewing.** Local directory/password; no network permission. No iOS opener established. **S/D.** | Nested folders, bulk/recursive import, rename/move, media previews. Documents need plaintext export to use elsewhere; global search/tags U. b04-truvark; [release][truvark-release], [design][truvark-design]. |
| **Tella — Horizontal**. iPhone 3.4.0, ID 1598152580; Android/FOSS 3.5.0, org.hzontal.tella / org.hzontal.tellaFOSS. | **Direct, general files, evidence-capture focus.** Account-free standalone encrypted vault. Server connections are separate. **S/D.** | Capture, folders/rename/move and previews. iOS previews more documents; inspected Android keep-original import is single-select and export flattens folders. Nearby Sharing available. b04-tella; [features][tella-features], [FAQ][tella-faq]. |
| **LibreCrate — David Neurieder**. Android 8+, arm64, 0.6.2; com.librecrate.app, F-Droid. | **Direct, limited document/image library.** Local encrypted blobs/index; no account/network. PDF, EPUB, PKPass, CBZ, images, Markdown; no video/audio/Office intake found. **S.** | Reading, favorites/sort and extracted-text search; no OCR found. Android collections/tags UI unresolved. Young project, no consumer reviews. b03-android; [README][lc-readme], [listing][lc-store]. |
| **Private Vault — Qubrid**, formerly NDLab. iOS 3.1.5, 18+, ID 1360629260; Android jp.ndlab.privatevault. | **Provisional direct.** Local/no-account encryption claimed; iOS any-file intake. Android mixed-file workflow remains U despite expanded December policy claims. **D/M.** | iOS nested/smart albums, rename/covers, bulk import. Cold starts, document preview scope and plaintext bulk exit U. b05-private-vault-qubrid; [listing][pv-store], [product][pv-product]. |
| **Folder Lock — NewSoftwares**. iOS 10.0.22, ID 372925917; Android 10.0.17, com.newsoftwares.folderlock_v1. | **iOS provisional; documented Android account mode indirect.** Newer email-verification setup conflicts with older PIN-only guidance. **D/M/R.** | Broad files/media, categories/albums and Wi-Fi transfer advertised. Offline startup and complete mobile exit unproved; desktop features cannot establish mobile capabilities. b05-folder-lock; [setup][fl-setup], [iOS][fl-ios]. |
| **LockMyPix — fourchars / LockMyPix**. Android free com.fourchars.lmpfree / paid com.fourchars.lmp, tracked 6.1.5.8; iOS 4.1.2, ID 1491039513. | **Provisional direct.** Local-secret vault, optional recovery email. Android documents supported; iOS strongest for media. Offline activation/entitlement U. **D/M.** | Nested folders, ordering, disguise and batch export. Android documents may require external viewers; iOS document parity U. b05-lockmypix; [setup][lmp-setup], [import][lmp-import]. |
| **Photok — Leon Latsch**. Android dev.leonlatsch.photok, F-Droid 3.8.1 / inspected source 3.9.1; iOS 3.0.1, ID 6824465126. | **Android direct media; iOS provisional.** Local encrypted photos/videos, no account. **Android S; iOS D/M.** | Multiple-membership albums, sorting, bulk import/export. Folder-tree reconstruction absent; rename/search/tag gaps reported. Recent iOS launch, parity U. b05-photok; [FAQ][photok-faq], [source][photok-readme]. |
| **Pic Safe — Legendary Software Labs**. iOS 30.1, ID 417571834; Android com.enchantedcloud.photovault, tracked 7.6.2. | **iOS local direct media; Android provisional.** Account-free local use/AES documented; Android exit unresolved. Paid Cloud Vault/Space Saver indirect. **D/M; historical A.** | Albums, viewing/editing and Photos export. General-file intake and complete structure-preserving exit U; cloud-only originals require download. b05-private-photo-vault; [offline guide][ppv-offline], [encryption][ppv-aes], [FAQ][ppv-faq]. |

**Encryption and privacy are separate competitive dimensions.** The presence of AES, a biometric gate, open code or a privacy label does not settle key custody, readable metadata, temporary copies or recovery. “No account” also does not mean “no network traffic.”

| Product | Evidence for protection and key control | Boundaries that matter to a private library |
|---|---|---|
| Cryptomator | Open code and documented content/name encryption; user password, optional device-bound biometric convenience. **S/D.** | Sizes, timestamps, counts and vault existence remain observable. Unlocked views and external editors expose readable copies; current cache-erasure guarantees U. The 2017 Cure53 assessment covered crypto libraries, not today's complete mobile clients. [Security target][cm-security], [audit][cm-audit]. |
| Disk Decipher | Implements standard encrypted-container formats; app itself closed source, with no current app audit found. **D.** | Container filename/size are visible. Developer explicitly documents decrypted temporary files and Files/File Provider copies that can remain available after unmount. These use OS protection, not the locked container's protection. [Data security][dd-security], [File Provider][dd-provider]. |
| DroidFS | gocryptfs/CryFS integration inspected; upstream cryptographic designs documented. **S/D.** | gocryptfs exposes more tree/size information; CryFS conceals structure in blocks. DroidFS forks were not audited here. External-app opening can fall back to plaintext temporary files for large content; explicit export stays readable. [Release docs][droid-readme], [gocryptfs design][gocryptfs], [CryFS design][cryfs]. |
| Truvark | Reviewed code uses Tink streaming authenticated encryption, Argon2id-wrapped keys, encrypted indices and thumbnail cache. **S/D.** | Vault existence, ciphertext sizes/counts/times remain visible. Original files and the export directory remain outside protection. No independent audit found. [Threat model][truvark-threat]. |
| Tella | Public source plus a scoped independent 2026 audit of earlier builds and Nearby Sharing. **S/D/A.** | Export and third-party sharing produce readable copies; server submissions are readable to recipients. Play includes Firebase tooling; FOSS differs; opt-in aggregate metrics are documented. Current binaries and traffic untested. [Security/telemetry][tella-security]. |
| LibreCrate | At commit c80bc59, AES-256-GCM blobs, Argon2id key wrapping and SQLCipher catalog. **S.** | Decrypted viewer cache found; legacy plaintext fallback remains in code, with upgrade re-encryption unresolved. “Everything encrypted” is too broad. No audit found. [Security specification][lc-security], [viewer code][lc-viewer]. |
| Private Vault / Qubrid | Publisher claims ChaCha20-Poly1305, Argon2id and user-held Vault Key; no independent implementation evidence. **D/M.** | Policy expressly leaves organizing metadata readable in app storage. December policy also discloses Crashlytics on Android, correcting the dossier's older statement. iCloud metadata treatment remains publisher-described; no traffic or binary test. [December policy][pv-policy]. |
| Folder Lock | Local encryption/AES-256 claimed, with unclear mobile key design and integrity protection. **D/M.** | Ads/tracking disclosures; local metadata, preview residue and at-rest behavior unverified. A report of readable older files cannot establish current failure or distinguish retained originals. [Mobile guide][fl-mobile], [iOS listing][fl-store]. |
| LockMyPix | Seller claims per-file AES-CTR and AES-CTR-256 backups. Current KDF/authentication and cache protection U. **D/M.** | Optional recovery email stores an encrypted password with publisher and retrieves the original secret after an email challenge. Recovery therefore introduces service trust. Ads/analytics disclosed; historical certification and forensic work do not certify current builds. [Recovery][lmp-recovery], [privacy][lmp-privacy]. |
| Photok | Android specification/code describes AES-CBC media, per-file IVs and password-wrapped vault key. **S/D.** | Reviewed format has no authentication tag; ordinary catalog and backup metadata can expose names/associations. Play telemetry on by default, F-Droid off by default with opt-in; network permission exists. iOS implementation U. [Encryption spec][photok-crypto], [privacy][photok-privacy]. |
| Pic Safe | Publisher explicitly claims AES for local media and an extra client-encrypted Cloud Vault layer. **D/M.** | Cipher mode, PIN-to-key binding, metadata/cache coverage and current implementation U. Historical iOS/Android forensic results concern older builds. Ad/analytics and tracking declarations coexist with file-encryption claims. [AES description][ppv-aes], [privacy policy][ppv-privacy]. |

For Tella, b04-tella reports that the July 2026 Convocation audit's final retest used internal iOS 3.1.0 (149) and Android 3.2.0 (244), not the assessed 3.4.0/3.5.0 releases. It reported 21 of 24 findings fixed and verified, with three accepted risks, including authentication rate limiting and Android memory wiping. The writer confirmed the publisher's audit index; the PDF could not be independently retrieved during this write-up, so those detailed counts remain attributed to the supplied dossier. [Audit report][tella-audit]. Cryptomator's historical audit likewise supports only its stated library scope. No “audited app” badge is treated as current end-to-end assurance.

**Backup, recovery and exit must be evaluated independently.** An encrypted copy is useful only if it includes all data and required metadata, remains accessible after phone loss, and can be decrypted with available secrets. Resetting an account, restoring a purchase, restoring app settings and restoring a library are different operations.

| Product | Backup and loss/forgotten-secret recovery | Device migration and independent exit |
|---|---|---|
| Cryptomator | Copy the entire closed backing folder, including key/config files and encrypted data tree. This is a documented-layout inference, not a tested restore. Desktop can create a recovery key in advance; mobile convenience keys may be device-bound. No second copy means no phone-loss recovery. | Compatible vault format supports encrypted transfer across Android/iOS; both clients must register the complete folder. Plain file/folder export available; iOS free-tier bulk copy-out and exact metadata fidelity U. [Password/recovery][cm-recovery], [Android operations][cm-files]. |
| Disk Decipher | Local Disk containers are included in iOS backup by default, unless excluded. Manual encrypted-container copy gives a separate route; password/keyfiles remain necessary. No vendor password reset established. | Enable Allow transfer and copy an unmounted container; standard format helps, but Android requires another compatible app. Plaintext or encrypted ZIP exit. Container preserves internal files/folders; Photos album metadata is separate. [Local Disk backup/transfer][dd-local], [ZIP export][dd-zip]. |
| DroidFS | Copy entire encrypted volume including configuration/sidecars. Hidden-volume copy-out is built in. App-private and app-specific SD storage can be deleted on uninstall; ordinary shared paths may survive. No escrow; biometric access alone is not a portable password. | Android replacement and compatible desktop backends; iOS encrypted restore unproved. Recursive plaintext export preserves tree in reviewed code; timestamp fidelity and CryFS rollback-state transfer U. [Release documentation][droid-readme]. |
| Truvark | Manual idle copy of vault, index and complete files directory; exclude readable decrypted exports. No in-app backup wizard. Original password needed; no recovery service. | Reopen intact folder on supported Android. iOS encrypted restore unproved. Recursive export recreates hierarchy in a plaintext decrypted folder. Version 1.x→2.x required decrypt/update/reimport. [FAQ][truvark-faq], [2.0 release][truvark-v2]. |
| Tella | Nearby Sharing can leave a second encrypted copy on another phone. No documented standalone encrypted archive or recovery key. Android backup disabled; Apple migration may copy data without transferable keys. Forgotten lock/uninstall without usable copies can mean loss. | Nearby transfer documented in both iOS↔Android directions over local Wi-Fi/hotspot; complete catalog/folder preservation U. Android ordinary export flattens folders. Server copies and ordinary exports require separate protection. [FAQ][tella-faq], [Nearby Sharing][tella-nearby]. |
| LibreCrate | One encrypted .librecrate-backup; restore merges into a library. Android OS backup/transfer excluded. Losing device without manual backup loses app-private content. Recovery-secret behavior beyond the password is unresolved. | Android↔desktop backup documented; no iOS client. Ordinary ZIP exit is flat and omits collections/tags/reading state. Large backups decrypt in memory; scale needs testing. [Security][lc-security], [export code][lc-export]. |
| Private Vault / Qubrid | Policy claims sealed .pvbackup plus a 54-character Vault Key; optional Apple backup. Key loss can defeat recovery. December policy describes sealed export for Android too. **Publisher claims only.** | Second-device restore needs a copy and Vault Key. Cross-OS archive interoperability and ordinary full-library exit remain unverified. This is an existing backup proposition to benchmark, not an absent feature. [Policy][pv-policy]. |
| Folder Lock | Documented restore mainly uses Folder Lock credentials and linked cloud provider. Password reset is not recovery of old encrypted files and can delete cloud data. Account-independent mobile archive unproved. | Wi-Fi/clear-copy transfers advertised; complete offline export and structure fidelity U. Desktop .flk/.flka/.flkb formats do not establish mobile backup portability. [Sync instructions][fl-sync], [FAQ][fl-faq]. |
| LockMyPix | Manual encrypted archive to phone/SD and then off-device; retain password from backup time. Optional recovery methods must be configured beforehand. iOS uninstall removes vault; Android depends on hidden-folder survival. | Publisher documents manual archive transfer both ways between iOS/Android. Direct Google Drive→iOS/iCloud→Android restore unsupported. Free restore limits, large-library entitlement and notes/document parity U. Plaintext export with structure option documented in shared help. [Migration][lmp-migrate], [export][lmp-export]. |
| Photok | Android archive retains encrypted media and album relationships, but readable metadata is included. Replacement restore needs historical backup password; optional recovery phrase helps unlock existing Android vault. A backup on the lost phone is insufficient. | Android shared-code restore supported; Android↔iPhone advertised but untested. Ordinary export copies original received bytes into one folder, losing album memberships unless reconstructed manually. [Backup implementation][photok-restore], [export discussion][photok-discussion]. |
| Pic Safe | Free local vault has no Cloud Vault backup. Apple computer/device backup is a possible route, with failed iCloud restores acknowledged in FAQ. Optional email recovery for local lock differs from the unrecoverable Cloud Vault secret. | Paid cloud restores uploaded media across OSs; Space Saver may leave full originals cloud-only. Local album-by-album exit is documented more clearly on iOS. Complete tree, filename/EXIF fidelity and Android exit remain U. Basic downgrade retains local photos per FAQ; cloud-only outcomes need verification. [FAQ][ppv-faq], [Cloud Vault][ppv-cloud]. |

A compatible encrypted format reduces lock-in but does not make migration automatic. The specific **Disk Decipher→Arcanum→Disk Decipher** investigation found a conditional route, not a demonstrated round trip: transfer a closed VeraCrypt container, use mutually supported filesystem/unlock parameters, allow space for full copies, and verify persisted writes at both ends. FAT32 limits apply separately to the outer transport file and files inside the container; larger media may need exFAT and an iOS filesystem purchase. Hardware/keyfile/PIM settings and ext4 features can stop interoperability. An iOS device backup is not established as directly importable by Arcanum. Source: b08-ios-android-veracrypt; [Disk Decipher write support][dd-write], [Arcanum filesystems][arc-fs], [Arcanum backup distinction][arc-backup].

**Additional discovery leads are not full dossiers.** Valv (Android, se.arctosoft.vault) has account-free encrypted-media and portable-file claims with public source; Arcanum (Android, zip.arcanum) supports VeraCrypt-style containers and was examined only for the migration journey. Privoto (iOS 1595672907) and iLockBox (1064360258) remain provisional: Privoto advertises offline media storage and paid migration, while iLockBox's backup encryption does not by itself establish encryption of the active vault. They should not be given the same confidence as the detailed profiles. Sources: b01-ios/android, b08, b11; [Valv listing][valv], [Arcanum listing][arc-store], [Privoto][privoto], [iLockBox][ilockbox].

**Free adjacent substitutes set a demanding baseline.** Local features below have no separate vault fee; device availability and optional app/cloud costs apply. They often suffice for small collections or casual privacy.

| Substitute | Fit, account and protection | Organization, exit and recovery limits |
|---|---|---|
| **Files by Google Safe folder**, Android 8+ | Local encrypted documents/media with PIN/pattern; no service activation documented. Cipher/key design U. **Adjacent with direct overlap for simple vault jobs.** | Flat, outside search/categories; no supported encrypted backup. Move-out restores original paths. Forgotten lock/reset can lose files permanently. b04-files-safe-folder; [help][safe-folder]. |
| **Apple Photos Hidden / Recently Deleted** | Media in existing Photos library; local use without sign-in. Default lock from iOS 16; device authentication, separate vault keys not established. Optional iCloud changes copy location. | No evidenced private folder hierarchy; Recently Deleted is a 30-day queue. Unhide/recover before ordinary export. Hidden-status migration U. b10-apple; [Hidden][apple-hidden], [recovery][apple-delete]. |
| **Apple locked Notes** | Local custom-password notes provide account-free access; passcode mode needs iCloud Keychain. Apple documents AES-GCM. | Titles visible; PDFs/video/audio/general-file attachments and tags prevent locking under published rules. Reset cannot open old notes. Bulk library exit U. b10-apple; [rules][apple-notes], [design][apple-notes-security]. |
| **iOS/iPadOS App Lock/Hide**, 18+ | OS gate over eligible apps; does not establish additional encryption of their files. | Storage, accounts, organization and backup remain app-specific. Hidden app presence may remain visible in settings/history. b10-apple; [guide][apple-app-lock]. |
| **Samsung Secure Folder**, supported Galaxy | Samsung-account setup; Knox-protected app/file space. My Files/Gallery cover mixed-file management and search. | Move/copy and move-out; new cloud backup discontinued. US Smart Switch guidance conflicts with Australian help; model/region transfer coverage U. Reset recovery is opt-in. b10-android; [US][samsung-us], [Australia][samsung-au]. |
| **Android Private Space**, supported 15+ devices | Separate local profile, Google account optional. 16 QPR2+ bulk copy/move imports to private Downloads; apps provide organization. | OS boundary, no unified portable catalog. Apps stop while locked; space excluded from device backup. Reset/delete destroys local contents. b10-android; [AOSP][private-space], [help][private-space-help]. |
| **Google Photos Locked Folder** | Local media with device screen lock; optional Google-account backup. Separate local key design and signed-out provisioning U. | Outside albums/search; no separate PIN. Unbacked items excluded from phone transfers and lost on reset/clear/uninstall. Move-out before sharing/editing. b10-android; [help][photos-locked]. |
| **Ente Gallery**, iOS/Android | Account-free OS-media browser with local discovery; rollout may be feature-flagged. No separate encrypted repository established. | Ente albums/Favorites/Archive/Hide need sign-in. App lock does not encrypt OS originals; no Ente backup in this mode. b07-encrypted-cloud; [docs][ente-gallery]. |

**Account-dependent consumer vault: Keepsafe.** Keepsafe Software's iOS App Store 510873505 and Android com.kii.safe are important indirect competitors even when their optional Private Cloud is disabled. Publisher onboarding requires verified email before PIN/import, independently rechecked for this report. Imported items reside locally; requiring an account does not mean every item is cloud-only. Existing-session offline cold starts remain undocumented/untested. Its scope is primarily photos/videos plus documented PDF support, with familiar albums and gallery viewing. b09-keepsafe; [account setup][ks-login], [supported files][ks-types].

The seller claims AES-256 at rest, but cloud key custody and provider blindness were not established. Basic cloud backup is described as 200 items; recurring Premium 10,000; Lifetime 100,000. Only successfully synced items can be recovered through that service after device loss. Publisher guidance treats uninstall as logout and warns that unsynced files are lost. Multi-select export within albums to Camera Roll/Gallery has no stated paid prerequisite; a complete archive preserving album structure is unproved. Ads, tracking disclosures, purchase entitlements and optional backup are separate considerations. [Backup][ks-backup], [logout][ks-logout], [export][ks-export].

**Encrypted-cloud alternatives are indirect even when encryption is strong.** Proton Drive and Filen cover general files; signed-in Ente Photos covers media. All provide native iOS/Android apps and depend on account/server availability for the shared hosted library. They offer a valuable remote copy that device-only storage does not create by itself.

| Service | Encryption/privacy evidence and offline behavior | Backup, recovery, migration and organization/exit |
|---|---|---|
| **Proton Drive — Proton AG** | Publisher describes end-to-end encryption of contents, names and thumbnails; encrypted size, times and some account/permission metadata remain visible. Login required. Both mobile clients document file/folder offline pinning. A 2022 claim that pins are encrypted is not a current cache audit. Offline import/mutation, session expiry and post-logout access U. | Uploaded files available after sign-in on replacement phone. Password reset alone cannot decrypt old data; old password/recovery phrase/recovery file needed. Folders, photo albums, previews and upload tools; mobile full-library export/fidelity U. iOS Save to Files and Android Download create independent copies; web offers ZIP. b07-encrypted-cloud; [mobile operations][proton-mobile], [privacy][proton-privacy], [data recovery][proton-recovery]. |
| **Filen — Filen Cloud Dienste** | Activated email account; E2EE claimed. 2021 whitepaper describes AES-256-GCM and encrypted metadata, not necessarily every current mobile path. **Help explicitly says offline copies are unencrypted on device**; OS protection is a different layer. Current cache implementation untested. PIN/biometrics do not change this documented boundary. | Saved master key or surviving session can preserve access when password is forgotten; reset without old key material strands old files. File organization, media/PDF previews, camera upload and iOS Files integration advertised. Help says whole-folder mobile download unsupported; recursive phone exit remains a weakness to test. b07-encrypted-cloud; [mobile setup][filen-mobile], [knowledge base][filen-kb], [historical design][filen-whitepaper]. |
| **Ente Photos — Ente Technologies, signed-in mode** | E2EE claimed for media, names, album/EXIF/location data and synced ML indexes; on-device discovery. Verified email/password required. Local originals and cloud-only assets must be distinguished. Full offline mobile availability, cache eviction and initial model downloads U. Historical crypto/app and later server audits have different scopes. | Same-account recovery on either OS for uploaded items. Surviving mobile session or saved 24-word recovery key can help after forgotten password; support cannot reconstruct the secret. Albums, faces, natural-language discovery and migration tools are strong retention benefits. Desktop/CLI export retains originals, album folders and JSON sidecars; multi-album items can duplicate. Equivalent full phone export U. b07-encrypted-cloud; [account help][ente-account], [security FAQ][ente-security], [export][ente-export]. |

Encrypted cloud does not remove every privacy trade-off: account metadata, local readable exports, preview caches and external sharing remain relevant. Ente's account-free Gallery is not its signed-in encrypted backup service. Filen's downloaded copies illustrate why cloud E2EE cannot be assumed to provide app-level encryption for phone-resident files.

**Mainstream cloud alternatives compete on convenience and integration.** All require provider accounts and keep hosted library state. Encryption in transit and at rest is not the same as user-exclusive decryption keys.

| Service | Storage, encryption and offline functionality | Recovery, importing/exporting, organization and switching cost |
|---|---|---|
| **iCloud Drive — Apple** | Native Files integration on iOS; native Android parity not established. Standard protection uses Apple-held service keys. Optional Advanced Data Protection (ADP) makes Drive/Photos/Backup content end-to-end encrypted; some metadata and sharing exceptions remain. Keep Downloaded retains selected files; offline edits sync later. Cold-start/sign-out survival U. | Same-account retrieval with appropriate recovery. Under ADP, device credential/contact/key replaces Apple's ability to decrypt for recovery. Files multi-select copy to local/external storage; optimized items first download. Folder and native OS convenience are reasons to stay. Android switch, tags, permissions and exact metadata fidelity need work. b07-mainstream-cloud; [security overview][icloud-security], [copy/export][icloud-export], [offline guide][icloud-offline]. |
| **Google Drive — Google LLC** | Native iOS/Android, provider-managed storage encryption and content processing for search/security. Consumer E2EE not established; business Workspace controls are outside scope. Selected offline files/previews and companion Docs editors do not establish an independent encrypted vault. | Cloud login retrieves uploaded data; offline-only changes are separate. Folder/name/content search, scanning and collaboration are major advantages. Android Download and iOS Save to Files/gallery are distinct from offline preview. Export archives carry folders and selected metadata; Google-native documents require conversion and may lose semantics. b07-mainstream-cloud; [privacy/security][gdrive-security], [offline][gdrive-offline], [export formats][gdrive-export]. |
| **OneDrive / Personal Vault — Microsoft** | Native iOS/Android; TLS and provider-managed per-file keys. Personal Vault adds verification and auto-lock, not documented user-exclusive mobile keys. Ordinary files can be read offline; OS-specific guides describe paid folder pinning. iOS Office editing is supported; Android guide says offline edits create a new file. Vault offline unlock U. | Re-login and configure Vault per device; account recovery is distinct from file-version/restore features. Office, camera upload and scanning encourage retention. Vault items excluded from search and must move out before sharing. Web ZIP export differs from mobile pinning; organization/permissions may not transfer. b07-mainstream-cloud; [cloud key handling][onedrive-security], [Vault][onedrive-vault], [iOS offline][onedrive-ios], [Android offline][onedrive-android]. |

Apple's September 2025 notice, rechecked during write-up, says new UK users cannot enable ADP and existing users will receive guidance/time to disable it. It does not establish that every existing UK account has already lost ADP. Microsoft still publishes conflicting Personal Vault quota language: one section includes Basic subscribers up to storage quota, another limits users without Personal/Family to three files. The free/Basic boundary remains unresolved. [Apple UK notice][icloud-uk], [Microsoft Vault article][onedrive-vault].

**Pricing, observed 6 December 2026.** Advertised, not purchased; US/USD unless stated. IAP ranges do not identify a plan or interval. Device space bounds local storage; unobserved in-app caps are not assumed absent.

| Product / channel | Free and paid observations | Qualification / source |
|---|---|---|
| Disk Decipher, Apple | $0.99 app; exFAT and each APFS/NTFS/HFS write license $2.99; bundle $7.49. | One-time; filesystem affects cost. b03/b11; [listing][dd-store]. |
| Cryptomator, Apple / Play | Apple read-only free, 30-day write trial; Full entries $14.99/$9.99. Play Full $14.99; Freemium IAP $9.99–$29.99. | December sale; SKU eligibility/terms U. Publisher €14.99 offer, €39.99 announced from 1 Jan 2027; separate platform entitlements. b04/b11; [Apple][cm-store], [sale][cm-sale]. |
| DroidFS / Truvark / LibreCrate | Free in assessed F-Droid/upstream channels; no paid unlock found. | Optional backup destination costs separate. b03/b04. |
| Tella | Free Apple/Play/F-Droid; no paid tier found. | Connected service terms separate. b04/b11. |
| Private Vault / Qubrid, Apple | Free core; Pro $4.99 one-time advertised. | Android price U. b05/b11; [listing][pv-store]. |
| Folder Lock, Apple / Play | Free with ads. Apple $3.99 Feature Pack, $39.99 Subscription (interval absent); Play $1.99–$39.99/item. | Web $39.95/year is a separate quote; legacy paid apps are different packages. Mobile lapse/export U. b05/b11; [Apple][fl-store], [Play][fl-play]. |
| LockMyPix, Apple / Play | iOS $29.99/year; $17.99/$20.49 per six months. Free Android IAP $0.99–$162.99; separate PREMIUM app $149.99 upfront. | Free caps, large-restore gates and cross-store entitlement U. b05/b11; [Apple][lmp-store], [paid Play][lmp-paid]. |
| Photok, Apple / Play / F-Droid | Free core; Play one-time Pro described, IAP range $12.99–$19.99. F-Droid and observed iOS free. | Range-to-SKU mapping U; late snapshot fills earlier price gap only partially. b05/b11; [Play][photok-play], [Apple][photok-store]. |
| Pic Safe, Apple / Play | Free with ads; Apple IAP $6.99–$39.99; Play $2.99–$179.99. | Terms not reliably mapped. Rival pricing tables not adopted as authoritative. b05/b11; [Apple][ppv-store], [Play][ppv-play]. |
| Keepsafe, Apple / Play | Free/ad-supported; Apple $9.99 Monthly / $23.99 Yearly Premium among other offers; Play $0.99–$299.99/item. | Cloud item quotas are not local allowances; Android billing mapping U. b09/b11; [Apple][ks-store], [Play][ks-play]. |
| Proton Drive, US Apple | Up to 5 GB free after checklist; Drive Plus $4.99/one month. | Help identifies Plus as 200 GB; matched checkout untested. b07; [Apple][proton-store], [setup][proton-setup]. |
| Filen, web EUR | 10 GiB free; 200 GiB €1.99/month; 100 GiB €11.99/year in plan data. | Store pricing/tax/settlement U; retain GiB. b07; [pricing][filen-pricing]. |
| Ente Photos, web / Apple | 10 GB free. Homepage 50 GB $2.49/month or $29.88/year; US comparison US$2.99/month; Apple $2.99/$29.90 entries without intervals. | Region/ISO-currency/checkout conflict unresolved. b07; [homepage][ente-pricing], [comparison][ente-compare], [Apple][ente-store]. |
| iCloud+, Apple US | 5 GB free; 50 GB $0.99/month. | Shared quota; ADP is a setting. b07; [pricing][icloud-pricing]. |
| Google One / Drive, US Play | 15 GB shared free; 100 GB from $1.99/month. | Gmail/Photos share quota; other checkout terms U. b07; [listing][gdrive-play]. |
| OneDrive, Microsoft US web | 5 GB free cloud quota; Basic 100 GB $1.99/month or $19.99/year. | Separate mailbox allowance; Vault entitlement conflict above. b07; [pricing][onedrive-price]. |

Cryptomator's sale helps reconcile older $29.99 reviews with the $14.99 snapshot; its $9.99 SKU is not proven universally available. These prices do not establish willingness to pay for a new entrant.

Lapse matters: Filen terms/FAQ describe different expiry/nonpayment windows, so no universal deletion grace is assumed. Pic Safe says Basic retains local photos and removes cloud backup; cloud-only Space Saver consequences remain U. Hosted recovery requires service availability and credentials; pins are not proven permanent exports. Local apps still need usable secrets and compatible software. [Filen terms][filen-terms], [Pic Safe FAQ][ppv-faq].

**Store signals show incumbent visibility, not addressable-market size.** The late snapshot b11-us-stores used US Apple lookup/pages, US-locale Play pages and F-Droid. Selected Apple figures below were independently re-fetched during write-up and matched. Play values remain the supplied snapshot, rounded/global; re-fetching selected Play pages through the browser reader failed. Apple counts are US storefront counts. Neither is active users, paying customers, downloads during a period, nor revenue.

| Product/edition | US Apple average / rating count | Play average / displayed count / install band |
|---|---|---|
| Pic Safe | 4.82 / 1,021,237 | 4.8 / 239K / 10M+ |
| Keepsafe | 4.75 / 387,520 | 4.7 / 2.07M / 50M+ |
| LockMyPix free listing | 4.74 / 2,578 | 4.5 / 333K / 10M+ |
| Folder Lock | 4.15 / 1,751 | 3.5 / 128K / 10M+ |
| Cryptomator iOS / Android Full | 4.38 / 467 | 3.5 / 1.69K / 50K+ |
| Disk Decipher | 4.59 / 97 | No Android edition established |
| Private Vault / Qubrid | 4.83 / 6 | Average/count not shown / 10K+ |
| Tella | 3.75 / 4 | 4.6 / 285 / 100K+ |
| Photok | No ratings / 0 | 4.1 / 388 / 10K+ |

Source locators are the corresponding official listing links in the price table and b11-us-stores. Apple lookup is reproducible with the listed app ID and country=us, for example [Pic Safe lookup][ppv-lookup]. Counts are copied, not summed across platforms or free/paid packages. Tella install counts concern the whole evidence-capture app, not consumer personal-vault use. Pic Safe and Keepsafe's listings date from 2011/2012; Photok's current iOS listing began 30 November 2026. A zero or six-rating listing is not evidence of failed demand.

The accumulated visibility of media vaults is much larger than that of the specialized local file tools in this sample. That supports studying media-vault expectations for usability and migration, but does not measure demand for a mixed-file, account-free entrant. F-Droid provides no comparable install/rating denominator. GitHub stars are omitted from demand estimates.

**Customer evidence: recurring tasks and frustrations.** Two separate rule-based samples anchor the findings: b06-ios selected four substantive reviews per app from Cryptomator, Folder Lock and Pic Safe; b06-android selected four each from Cryptomator Full, Photok and LockMyPix free. Both used a 6 December 2024–6 December 2026 window and stopped after four eligible entries per listing, without selecting by star rating.

The iOS sample screened 4, 5 and 14 entries respectively in Apple's most-recent feed: **23 screened, 12 included**. Android screened 5, 10 and 7 respectively using Play's Newest response: **22 screened, 12 included**. These are selection counts, not complaint rates. Store pages can reorder or remove reviews; b06 records dates, IDs and versions. Dossier anecdotes are purposive supplements, not additional independent samples when they repeat a b06 review. The Disk Decipher pilot's 27 November 2024 row is outside the stated window and excluded from any within-window interpretation. Truvark issues 114 and 122 came from the same requester.

| Customer job / frustration | Concrete evidence, including positive counter-evidence | Interpretation and switching barrier |
|---|---|---|
| **Reach years of stored files after an update or credential change** | Folder Lock iOS reviews dated 10 Nov 2025, 7 Dec 2025 and 7 Aug 2026 describe apparently empty folders/vaults or inaccessible prior data. LockMyPix Android 27 Nov 2026 reports about 600 photos absent from view. | Access anxiety is well grounded; physical deletion and causes are not proven. A new importer cannot recover data the old app no longer opens. Verified pre-change copies and restore rehearsal address a preventable part of this risk. b06-ios/android; [Folder Lock feed][review-fl], [LockMyPix review][review-lmp]. |
| **Organize a growing library without exporting it** | Photok Android 15 Oct and 5 Nov 2026 request in-vault rename; 28 Aug edited review praises improved sorting and says the user returned. Pic Safe iOS 3 Dec 2026 reports a free subalbum limit. | Organization can drive both switching and retention. Plain export can lose album memberships and force manual reconstruction. These reports do not prove all current releases still lack the features. b06; [Photok rename review][review-photok], [Pic Safe feed][review-ppv]. |
| **Know a move, delete or backup actually completed** | Photok 16 Oct 2026 reports duplicates and deletion crashes. LockMyPix 3 Dec reports failed moves/deletes and reappearing items. Truvark's June 2026 requester wanted a safer backup-copy action; developer declined it as outside scope. | Visible progress, interruption recovery and verified copies matter. Reports do not share an established root cause. Truvark already permits manual backup; its gap is guidance and checking. b04-truvark/b06; [backup request][truvark-114], [follow-up][truvark-122]. |
| **Use private files in familiar system workflows** | Cryptomator iOS 21 Oct/9 Nov 2026 reports broken Shortcuts jobs. Android 8 Nov requests better other-app access; 27 Nov welcomes the new system-picker integration. | A standalone gallery alone will not satisfy document workflows. Earlier “no Android Files integration” criticism is superseded by 3.0. Integration can expose plaintext to editors, so privacy and convenience need explicit choices. b06; [iOS feed][review-cm], [3.0 release][cm-release]. |
| **Retain what was paid for** | Folder Lock 30 Apr 2026 reports failed subscription verification. Pic Safe 2 Dec says formerly paid features moved behind subscriptions. Cryptomator 31 Oct reports an expected promotion price differing from checkout. | Durable read/export and intelligible terms may build trust. These are experiences with unspecified or changing SKUs, not verified contract breaches or proof originals were paywalled. b06-ios; [feeds][review-ppv]. |
| **Keep sensitive media discreet with little effort** | LockMyPix 18 Nov 2026 praises disguise; 25 Nov asks for a less recognizable icon. Pic Safe 3 Dec praises its private, ad-free experience. Keepsafe's selected long-time users value a familiar gallery. | Concealment and habit are retention benefits. A technically stronger product can still lose if imports, unlocks and finding a photo become harder. Disguise is not cryptographic protection. b06/b09; [LockMyPix listing][lmp-free], [Keepsafe reviews][ks-reviews]. |

Cloud reports add a different trade-off. The corrected memos retain Proton iOS slowness (20 August 2025), Filen missed camera uploads/PDF previews (27 March 2025), and praise for Ente's independent exports (15 February 2025). Mainstream reports include iCloud Keep Downloaded confusion, Google Drive gallery-download confusion and OneDrive capacity provisioning trouble. They indicate workflow friction while also showing why remote backup, exports and familiar services retain users. They do not establish current failure rates. Sources: b07-encrypted-cloud/mainstream-cloud; [Proton listing][proton-store], [Filen listing][filen-store], [Ente listing][ente-store], [iCloud discussion][icloud-review].

No included rule-based review describes a verified complete replacement-phone restore or completed cross-vendor migration. No consumer review sample was found for LibreCrate; F-Droid issue threads are not equivalent to store reviews. Reviews cannot establish cryptographic quality, demand prevalence or willingness to pay.

**Unmet needs and entrant priorities.** The suggested initial audience is people with a growing sensitive mixed-file collection who want device ownership but find manual backup and migration intimidating. Media-only users satisfied by free hidden folders, and users who primarily need shared cloud collaboration, are less compelling first targets. This segmentation is inferred from workflows; it requires direct interviews and trials.

| Priority | Proposed product promise and evidence | Existing competition, trade-off and validation |
|---|---|---|
| **1. Dependable recovery without signup** | User-held encrypted backup, clear backup age/completeness and guided restore on a fresh phone. Optional separately stored recovery secret. Motivated by manual Truvark/DroidFS backups, Tella's archive gap and access-loss reports. | Cryptomator, LibreCrate, Photok, Qubrid and LockMyPix already offer parts of this. Win on successful unassisted recovery. Test with source phone unavailable; compare restored bytes/catalog and secret comprehension. A recovery code cannot replace a missing data copy; storing both together increases exposure. |
| **2. Reversible migration and exit** | Copy-first resumable import, duplicate/collision policy, ordinary originals plus a documented folder/album manifest, and encrypted archive export. | Open formats and Ente's desktop exports are strong incumbents. Photok/LibreCrate/Tella expose structure-loss gaps. Test overlapping albums, duplicate names, Unicode, Live Photos and large videos across iOS↔Android. Measure missing/changed files, preserved relationships and temporary storage. |
| **3. One useful mixed-file organizer** | Photos/videos/PDFs/documents with private search, rename, folders/tags and predictable bulk actions. Add on-device OCR only after validating the filing/search job. | LibreCrate already has document-text search; commercial vaults have albums; Ente has sophisticated media discovery. Rich indexing costs battery/storage and must itself be protected. Compare finding receipts, identity documents and media at realistic collection sizes; test accessibility too. |
| **4. Durable access and clear pricing** | No mandatory service account; existing files remain readable/exportable after downgrade. Explain platform purchases, restore rights and optional hosted costs before import. | Free FOSS, free built-ins and Cryptomator's one-time option set the baseline. Avoid promising indefinite hosted storage for one payment. Test paid conversion only after successful restore/export; compare transparent one-time and recurring offers without inventing a market-clearing price. |
| **5. Evidence users can inspect** | Published format/threat model, exact metadata disclosures, release-scoped audit and clear external-viewer/source-copy behavior. | Open source alone is not assurance; an audit ages with releases. Benchmark locked-state storage, caches and backups, and keep audit findings tied to versions. Trust documentation supports the first four promises but is not by itself a demonstrated mass-market acquisition channel. |

For a first validation round, use consenting current vault users and synthetic files, not their only copies of irreplaceable material. A practical fixture is 1,000 mixed files with nested folders, overlapping albums, duplicate names, embedded metadata and a video over 4 GiB. Exercise offline setup after installation, reboot, import/search/export, interrupted copying, wrong secret, changed password, clean-device restore and simulated lapsed entitlement. Proposed engineering acceptance is zero silent losses or altered originals in completed operations, with explicit reports of skipped/unsupported items. A proposed usability gate is at least 90% unassisted restore completion; this is a design target, not a result or population estimate. Test willingness to adopt/pay separately. No such test was performed for this report.

**Unknowns and reconciliation.** This shortlist supports positioning hypotheses, not current security certification or an exhaustive census. Real offline activation/restarts, cross-OS restores, metadata fidelity, closed-source key/cache handling, accessibility, scale, checkout eligibility, acquisition economics and retention remain unresolved.

Later dossiers correct discovery on Cryptomator local mode, Tella scope and Safe folder encryption. b07 supersedes b02 on Filen offline/recovery, Ente Gallery/prices, OneDrive offline behavior and UK ADP. The initial encrypted-cloud memo's 7 December date conflicts with the other collection dates; uncorroborated temporal/price claims are not used.

Writer rechecks corroborated selected primary claims, not all dossier details. Qubrid's December policy now identifies the publisher transition and extends Android backup/diagnostic claims; these supersede older statements as vendor claims. Photok Play identity remains unresolved: upstream source 3.9.1 versus b11's 3.8.1. No automatic parity is assumed.

The source screen flagged 13 results without reasons: both b02, b04-cryptomator/files-safe-folder/tella, b05-private-vault-qubrid/private-photo-vault, both b07, b08-ios-android-veracrypt, b09-keepsafe, b10-android and b11-us-stores. Acceptance is not source validation; an unexplained flag is not proof of falsehood. Claims stay attributed, disputes remain unknown, and rechecks do not imply every flag was cleared.

**Research provenance.** The supplied goal records 25 accepted items in 11 settled batches. Each item handled one bounded piece; its required result contents and delivered IDs are recorded below. Original briefs are truncated in goal.json, so this summarizes the excerpts and landed reports rather than claiming to audit missing full text.

| Batch / one-item assignment | Result contents / supplied IDs |
|---|---|
| mobile-discovery-e1: one platform discovery | Candidate identities, classification evidence, sources/gaps, pilot choice: b01-ios, b01-android. |
| indirect-alternatives-e1: one alternative category | Service comparison, price/reviews and uncertainties: b02-encrypted-cloud, b02-mainstream-cloud; superseded where corrected. |
| direct-pilots-e1: one selected product/platform | Detailed capability/recovery/export/price evidence: b03-ios (Disk Decipher), b03-android (LibreCrate). |
| file-vaults-e2: one named product | Platform verdict, technical/workflow evidence, continuity, price/reviews: b04-cryptomator, b04-droidfs, b04-truvark, b04-files-safe-folder, b04-tella. |
| consumer-vaults-e2: one named product | Same dimensions with account/encryption qualifications: b05-folder-lock, b05-private-vault-qubrid, b05-photok, b05-private-photo-vault, b05-lockmypix. |
| customer-reviews-e2: one platform sample | Selection/counts, dated locators, tasks/outcomes, themes/limits: b06-ios, b06-android. |
| cloud-evidence-e2: one category correction | Rechecked claims, replacement matrix and disputes: b07-encrypted-cloud, b07-mainstream-cloud. |
| migration-check-e2: one switching journey | Compatibility, steps, failure points and test gaps: b08-ios-android-veracrypt. |
| mass-market-vault-e3: one Keepsafe dossier | Account/offline verdict, encryption/export/recovery/price/reviews: b09-keepsafe. |
| builtin-private-spaces-e3: one platform comparison | Account/protection/workflow/recovery boundaries: b10-apple, b10-android. |
| store-scale-e3: one store snapshot | Dated identities, ratings/install bands/prices and comparability: b11-us-stores. |

Research only: **trunk = null**; no code repository or wave commit exists. The final orchestration record is embedded as one JSON object because report.md is the sole authorized output:

~~~json
{
  "notes": "All 25 accepted research results and goal notes are synthesized. Direct, provisional, adjacent and cloud-dependent modes are separated; claims, technical evidence, reviews, corrections and unknowns remain distinct. No code trunk or further batches.",
  "spawn": [],
  "finish": true
}
~~~

[apple-app-lock]: https://support.apple.com/en-mide/guide/iphone/iph00f208d05/ios
[apple-delete]: https://support.apple.com/en-sg/104967
[apple-hidden]: https://support.apple.com/en-gb/104987
[apple-notes]: https://support.apple.com/en-gb/102537
[apple-notes-security]: https://support.apple.com/en-gb/guide/security/sec1782bcab1/web
[arc-backup]: https://arcanum.zip/docs/backup/
[arc-fs]: https://arcanum.zip/docs/filesystems/
[arc-store]: https://f-droid.org/en/packages/zip.arcanum/
[cm-android]: https://docs.cryptomator.org/android/vault-management/
[cm-audit]: https://cryptomator.org/audits/2017-11-27%20crypto%20cure53.pdf
[cm-files]: https://docs.cryptomator.org/android/access-vault/
[cm-ios]: https://docs.cryptomator.org/ios/cloud-management/
[cm-recovery]: https://docs.cryptomator.org/desktop/password-and-recovery-key/
[cm-release]: https://github.com/cryptomator/android/releases/tag/3.0.0
[cm-sale]: https://cryptomator.org/blog/2026/12/01/december-sale-2026/
[cm-security]: https://docs.cryptomator.org/security/security-target/
[cm-setup]: https://docs.cryptomator.org/android/setup/
[cm-store]: https://apps.apple.com/us/app/id1560822163
[cryfs]: https://www.cryfs.org/howitworks
[dd-home]: https://disk-decipher.app/
[dd-local]: https://disk-decipher.app/local-disk/
[dd-provider]: https://disk-decipher.app/file-provider/
[dd-security]: https://disk-decipher.app/data-security/
[dd-store]: https://apps.apple.com/us/app/id516538625
[dd-write]: https://disk-decipher.app/write-support/
[dd-zip]: https://disk-decipher.app/zip-export/
[droid-readme]: https://raw.githubusercontent.com/hardcore-sushi/DroidFS/v2.3.3/README.md
[droid-store]: https://f-droid.org/en/packages/sushi.hardcore.droidfs/
[ente-account]: https://ente.photos/help/photos/features/account/
[ente-compare]: https://www.ente.photos/compare/ente-vs-google-photos/
[ente-export]: https://ente.com/help/photos/features/backup-and-sync/export
[ente-gallery]: https://ente.photos/help/photos/getting-started/gallery-mode
[ente-pricing]: https://ente.com/
[ente-security]: https://www.ente.photos/help/photos/faq/security-and-privacy
[ente-store]: https://apps.apple.com/us/app/id1542026904
[filen-kb]: https://filen.io/knowledgebase
[filen-mobile]: https://docs.filen.io/docs/mobile/
[filen-pricing]: https://filen.io/pricing
[filen-store]: https://apps.apple.com/us/app/id1549224518
[filen-terms]: https://filen.io/terms
[filen-whitepaper]: https://filen.io/hub/content/files/2025/06/whitepaper.pdf
[fl-faq]: https://www.newsoftwares.net/folderlock/faq/
[fl-ios]: https://www.newsoftwares.net/folderlock/iphone/
[fl-mobile]: https://www.newsoftwares.net/blog/folder-lock-mobile-secure-photos-videos-notes-wifi-transfer/
[fl-play]: https://play.google.com/store/apps/details?id=com.newsoftwares.folderlock_v1&gl=US
[fl-setup]: https://www.newsoftwares.net/blog/how-to-install-folder-lock-on-android/
[fl-store]: https://apps.apple.com/us/app/id372925917
[fl-sync]: https://www.newsoftwares.net/folderlock/howto/sync-files-across-all-devices/
[gdrive-export]: https://support.google.com/drive/answer/9759608?hl=en
[gdrive-offline]: https://support.google.com/drive/answer/2375012?co=GENIE.Platform%3DiOS&hl=en
[gdrive-play]: https://play.google.com/store/apps/details?id=com.google.android.apps.docs&hl=en_US&gl=US
[gdrive-security]: https://support.google.com/drive/answer/10375054?hl=en
[gocryptfs]: https://nuetzlich.net/gocryptfs/forward_mode_crypto/
[icloud-export]: https://support.apple.com/en-us/108306
[icloud-offline]: https://support.apple.com/en-jo/guide/iphone/iphe9aff429a/ios
[icloud-pricing]: https://support.apple.com/en-us/108047
[icloud-review]: https://talk.tidbits.com/t/problem-with-icloud-drive-after-ios-update/30795
[icloud-security]: https://support.apple.com/en-ca/102651
[icloud-uk]: https://support.apple.com/en-us/122234
[ilockbox]: https://apps.apple.com/us/app/id1064360258
[ks-backup]: https://support.getkeepsafe.com/hc/en-us/articles/209134046-How-does-the-Keepsafe-backup-work
[ks-export]: https://support.getkeepsafe.com/hc/en-us/articles/360035023472-Exporting-Photos-from-Photo-Vault
[ks-login]: https://support.getkeepsafe.com/hc/en-us/articles/360039059152-Keepsafe-Login-How-to-Access-the-Photo-Vault
[ks-logout]: https://support.getkeepsafe.com/hc/en-us/articles/360047765312-Logging-Out
[ks-play]: https://play.google.com/store/apps/details?id=com.kii.safe&gl=US
[ks-reviews]: https://apps.apple.com/us/app/id510873505?see-all=reviews&platform=iphone
[ks-store]: https://apps.apple.com/us/app/id510873505
[ks-types]: https://support.getkeepsafe.com/hc/en-us/articles/360035394211-Supported-media-file-types
[lc-export]: https://raw.githubusercontent.com/DavidNeurieder/LibreCrate/c80bc59d5c2be9342df03bf7c68014540ffa4659/app/src/main/java/com/librecrate/app/ui/export/ExportViewModel.kt
[lc-readme]: https://raw.githubusercontent.com/DavidNeurieder/LibreCrate/c80bc59d5c2be9342df03bf7c68014540ffa4659/README.md
[lc-security]: https://raw.githubusercontent.com/DavidNeurieder/LibreCrate/c80bc59d5c2be9342df03bf7c68014540ffa4659/SECURITY.md
[lc-store]: https://f-droid.org/en/packages/com.librecrate.app/
[lc-viewer]: https://raw.githubusercontent.com/DavidNeurieder/LibreCrate/c80bc59d5c2be9342df03bf7c68014540ffa4659/app/src/main/java/com/librecrate/app/ui/viewer/ViewerViewModel.kt
[lmp-export]: https://docs.en.lockmypix.com/organize-and-sort/unlock-files
[lmp-free]: https://play.google.com/store/apps/details?id=com.fourchars.lmpfree&gl=US
[lmp-import]: https://docs.en.lockmypix.com/import-documents
[lmp-migrate]: https://docs.en.lockmypix.com/backup-your-vault/copy-to-new-device
[lmp-paid]: https://play.google.com/store/apps/details?id=com.fourchars.lmp&gl=US
[lmp-privacy]: https://lockmypix.com/privacy/
[lmp-recovery]: https://docs.en.lockmypix.com/password/password-recovery
[lmp-setup]: https://docs.en.lockmypix.com/create-your-vault
[lmp-store]: https://apps.apple.com/us/app/id1491039513
[onedrive-android]: https://support.microsoft.com/en-us/onedrive/read-files-or-folders-offline-in-onedrive-for-android
[onedrive-ios]: https://support.microsoft.com/en-us/onedrive/read-files-or-folders-offline-in-onedrive-for-ios
[onedrive-price]: https://www.microsoft.com/en-us/microsoft-365/onedrive/onedrive-plans-and-pricing
[onedrive-security]: https://support.microsoft.com/en-us/onedrive/how-onedrive-safeguards-your-data-in-the-cloud
[onedrive-vault]: https://support.microsoft.com/en-us/onedrive/protect-your-onedrive-files-in-personal-vault
[photok-crypto]: https://raw.githubusercontent.com/leonlatsch/Photok/3.9.1/ENCRYPTION.md
[photok-discussion]: https://github.com/leonlatsch/Photok/discussions/669
[photok-faq]: https://photok.app/faq/
[photok-play]: https://play.google.com/store/apps/details?id=dev.leonlatsch.photok&gl=US
[photok-privacy]: https://photok.app/privacy/
[photok-readme]: https://raw.githubusercontent.com/leonlatsch/Photok/3.9.1/README.md
[photok-restore]: https://raw.githubusercontent.com/leonlatsch/Photok/3.9.1/app/src/main/java/dev/leonlatsch/photok/backup/domain/RestoreBackupRunner.kt
[photok-store]: https://apps.apple.com/us/app/id6824465126
[photos-locked]: https://support.google.com/photos/answer/10694388?hl=en
[ppv-aes]: https://privatephotovault.com/features/aes-encryption/
[ppv-cloud]: https://privatephotovault.com/cloud-vault-encrypted-backups/
[ppv-faq]: https://privatephotovault.com/faq/
[ppv-lookup]: https://itunes.apple.com/lookup?id=417571834&country=us
[ppv-offline]: https://privatephotovault.com/guides/offline-photo-vault/
[ppv-play]: https://play.google.com/store/apps/details?id=com.enchantedcloud.photovault&gl=US
[ppv-privacy]: https://www.iubenda.com/privacy-policy/82130333
[ppv-store]: https://apps.apple.com/us/app/id417571834
[private-space]: https://source.android.com/docs/security/features/private-space
[private-space-help]: https://support.google.com/android/answer/15341885?hl=en
[privoto]: https://apps.apple.com/us/app/id1595672907
[proton-mobile]: https://proton.me/support/proton-drive-mobile-upload-download
[proton-privacy]: https://proton.me/drive/privacy-policy
[proton-recovery]: https://proton.me/support/drive-data-recovery
[proton-setup]: https://proton.me/support/set-up-proton-drive
[proton-store]: https://apps.apple.com/us/app/id1509667851
[pv-policy]: https://ndlab.jp/private-vault/privacy
[pv-product]: https://ndlab.jp/private-vault/
[pv-store]: https://apps.apple.com/us/app/id1360629260
[review-cm]: https://itunes.apple.com/us/rss/customerreviews/page=1/id=1560822163/sortby=mostrecent/json
[review-fl]: https://itunes.apple.com/us/rss/customerreviews/page=1/id=372925917/sortby=mostrecent/json
[review-lmp]: https://play.google.com/store/apps/details?id=com.fourchars.lmpfree&gl=US&reviewId=ce72ede7-b8a8-4792-9325-d7ba4a96d07c
[review-photok]: https://play.google.com/store/apps/details?id=dev.leonlatsch.photok&gl=US&reviewId=a2e05408-266a-4dde-8605-249411211730
[review-ppv]: https://itunes.apple.com/us/rss/customerreviews/page=1/id=417571834/sortby=mostrecent/json
[safe-folder]: https://support.google.com/files/answer/9935264?hl=en
[samsung-au]: https://www.samsung.com/au/support/mobile-devices/using-secure-folder/
[samsung-us]: https://www.samsung.com/us/support/answer/ANS10001401/
[tella-audit]: https://tella.app/assets/files/2026.07%20-%20Horizontal%20x%20Convocation%20Research%2BDesign%20%20A%20Comprehensive%20Security%20Audit%20for%20Tella%203.0.0%2B-88536eebfe781b0c58f5df54006b3c51.pdf
[tella-faq]: https://tella.app/faq/
[tella-features]: https://tella.app/features/
[tella-nearby]: https://tella.app/nearby-sharing/
[tella-security]: https://tella.app/security-and-privacy/
[truvark-114]: https://github.com/lukaspieper/Truvark/issues/114
[truvark-122]: https://github.com/lukaspieper/Truvark/issues/122
[truvark-design]: https://raw.githubusercontent.com/lukaspieper/Truvark/5c54ddcd3c349883d4eac5fcd493c86201063b66/docs/features-principles.md
[truvark-faq]: https://raw.githubusercontent.com/lukaspieper/Truvark/5c54ddcd3c349883d4eac5fcd493c86201063b66/docs/faq.md
[truvark-release]: https://github.com/lukaspieper/Truvark/releases/tag/v2.1.0
[truvark-threat]: https://raw.githubusercontent.com/lukaspieper/Truvark/5c54ddcd3c349883d4eac5fcd493c86201063b66/docs/threat-model.md
[truvark-v2]: https://github.com/lukaspieper/Truvark/releases/tag/v2.0.0
[valv]: https://f-droid.org/en/packages/se.arctosoft.vault/

