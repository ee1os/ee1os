# 07 — Roadmap and backlog

What gets built, in which order, and why. *How* it is built and tested — dev environment,
test levels, per-stage gates — is in `08-development-and-testing.md`.

## Status

Status as of 2026-11-11 (forks on GrapheneOS tag `2026110200`, last release tag
`ee1os-2026110622`). The fork changes of 2026-11-10 and 2026-11-11 get no release of their
own: they go out with the release for the next larger upstream update (owner, 2026-11-11).
Settings `607be4b5b37` (Users hidden in B, "Delete protected space") and `a1686106155`,
frameworks/base `caf13907cdb4` and `84faa13c5b8c` were approved and pushed on 2026-11-16
(owner); they go out with that release too.

| Stage | What | Status |
|---|---|---|
| 0 | Groundwork: docs, source, dev environment | done except adb from m3max to the emulator; baseline in `tests/results/2026-10-10-stage0-T1-T2.md` |
| 1 | Baseline experiments on the unmodified emulator | done 2026-10-10 (`tests/results/2026-10-10-stage1-T3.md`) |
| 2 | `REBOOT_BFU` alternate credential | 2a and 2b built and tested on the emulator (`2026-10-11-stage2-T3.md`, `2026-10-11-stage2b-T3.md`); storage decided 2026-10-13: scrypt record, Weaver design shelved (doc 00); reboot PIN at the real lock screen works on the phone (T13 5.1, `2026-10-30-T13-2026102911.md`). Open: 2c `RebootBfuTest`, armed escrow on hardware |
| 3 | Environment B | eviction confirmed, 3c fixed (`2026-10-11-stage3-T3.md`); now part of the layout: setup turns *Run in background* off for B and screen off returns to A (doc 04). End session not run |
| 4 | Automatic PIN dispatch | built as the A/B/duress layout (doc 04): one pad checks A, then B; emulator 2026-10-12 (`2026-10-12-layout-T3.md`), on the phone in every run since (T5, T6, T7–T13) |
| 5 | B before A after boot | required (doc 00 decision 2026-10-11); built; B first after a boot works on the phone (`2026-10-12-layout-T5.md`, T13 5.2) |
| 6 | Real device | signed user releases published, 2026103010 to 2026110622 (changes pages on the site); the test Pixel is locked on our key (`yellow`, `flash.locked=1` since T9, `2026-10-14-T9-2026101318.md`; T13) and updates by OTA; Weaver measured. Open: armed escrow, duress wipe and host tests on a second device |

All work stays in the fork for now (decision 2026-10-09, see *Fork and upstream*).

**Next, in order (2026-11-10).**

1. A phone check recorded for every published build (doc 08 *Test levels*). Releases
   2026110508 to 2026110622 have none.
2. Duress in the automatic gate, as its last step on an emulator of its own (doc 08
   *Regression gate*), and a duress wipe on hardware on a second device.
3. Armed escrow with the reboot PIN on hardware (doc 08 Stage 6 checklist item 4), never run.
4. Tell B when a duress or reboot PIN stopped working because A chose the same PIN: built
   2026-11-10 in the fork, as a flag shown only in B's Settings; A's changes are still never
   refused (doc 04 decision 2026-11-10). Awaits approval and a look on the phone. Open after
   B became an admin (same day): users added from B and what stays behind when B is deleted
   were settled 2026-11-11 (doc 04 decision, approved). The Users screen is hidden in B too
   and B is deleted from "Delete protected space" on its device unlock page (doc 04, second
   decision of 2026-11-11, approved 2026-11-16). "Uninstall for all users" is hidden in A since
   2026-11-10.
5. `RebootBfuTest` (2c) and `DuressPasswordTest` on hardware; both need the second device.
6. SystemUI unit tests for the keyguard classes: added 2026-11-16 (doc 04, *Status
   2026-11-10*); not in the gate. Approved 2026-11-16 with `607be4b5b37`, Settings `a1686106155` and
   frameworks/base `caf13907cdb4`.
7. Signed approvals: deferred 2026-11-10 (doc 08, *Tree check*); plan for a Telegram button
   under *Design notes* (2026-11-16).

Earlier lists, done or folded in: 2026-10-12 (layout gaps, built 2026-10-13; R1, R2, R5 and
the rename R8 done; Weaver-backed alternates shelved 2026-10-13; reboot PIN and auto-confirm
checked on the phone, duress wipe moved to item 2 above) and 2026-10-11.

## Release and distribution (planned 2026-10-12)

Planned 2026-10-12 as "not started; nothing is published before the owner says so". Signed
builds are on the updates channel since October (the phone updated by OTA in T10,
`2026-10-16-T10-2026101516.md`); the first with a changes page is 2026103010.

| # | Task | Notes |
|---|---|---|
| R1 | Our own update server | Done 2026-10-13: `packages/apps/Updater/res/values/config.xml:3` (fork branch `envs-17`) points at `https://github.com/ee1os/releases/releases/download/updates/` (`os-ivan-gg` until 2026-10-30) (rolling "updates" release; the GrapheneOS-only TLS pin set doesn't apply to it). To check on the first release: update_engine streams the payload from that URL and has to follow GitHub's redirect to its download host |
| R2 | Release script on n5 | first version 2026-10-13: `scripts/release.sh [user\|userdebug]` builds target files, signs (`script/generate-release.sh`, passphrase prompt), uploads the update zip and channel metadata to the rolling "updates" release and the install zip to a release of its own, notifies klava hq. In use since the first signed release; publishing is `scripts/publish-release.sh`. 2026-11-07: it removes a model's old OTA zips from the "updates" release once the channel files name the new build (commit `44d849e`) |
| R3 | Tester install | install zip plus a short script, later an adapted web installer page: unlock, flash, set `avb_custom_key`, lock. Done as scripts: `install.sh` (macOS, Linux) and `install.ps1` (Windows) in the site repo (`scripts/`, with tests in `scripts/tests/`), steps on `install.html`. No web installer page |
| R4 | ee1os.com page | what it is, install steps, release notes; the site repo (github.com/ee1os/site, `~/work/ee1os/site`). Live: landing, install and devices pages, a changes page per stable release (`changes/<bn>/`, doc 08 *Fork report*) |
| R5 | Tracking GrapheneOS releases | first version 2026-10-13: `scripts/track-upstream.sh`, nightly. Detects a new husky stable tag, syncs, rebases each fork's `envs-17` (stops and notifies on a conflict), builds, runs `tests/gate.sh` if present, then force-pushes the branches with a `<tag>.os` tag, rebuilds the manifest on the tag and packs the flash archive. 2026-10-15: the manifest step rebased only its last commit, which a release tag's pinned `default.xml` doesn't take anyway; it now starts from the tag, copies our `envs.xml` and adds one include. Releases only, never upstream branch `17` (doc 00 decision 2026-10-15). 2026-10-15: `scripts/upstream-watch.py` previews branch `17` nightly and flags strategic changes; a release with flags is built but held until `APPROVE=<tag>` (doc 08). Phone check and release stay manual (until 2026-11-21: once the source is pushed the tracker goes on to build and sign the stable release of every model, `scripts/release-models.sh`, and publishing waits for the owner's Publish button, doc 08 *Buttons*). Owner decision: GrapheneOS stable releases sync automatically. `tests/gate.sh` exists (emulator checks, doc 08 *Regression gate*) and the tracker runs it after the build (`scripts/track-upstream.sh`, step 4 in its header). Scheduled 2026-10-15 as TrueNAS cron jobs 25 (`upstream-watch.py preview`, 00:30) and 26 (`track-upstream.sh`, 01:00), user faeton, n5 time |
| R6 | Update compatibility test | install release N, set up the layout, update to N+1, check users, PINs, duress and reboot records still work. No script. Run by hand on the phone as T13 (`tests/results/2026-10-30-T13-2026102911.md`): OTA 2026102112 → 2026102911, users 0 and 10 kept, A's, B's and the reboot PIN work; duress not typed (the phone holds real data) |
| R7 | Naming | "a fork of GrapheneOS" as description only; no GrapheneOS name, logo or boot animation as branding. 2026-10-15: GrapheneOS's new boot animation is kept out by the `platform_build` fork (doc 00 decision). 2026-10-30: the name is ee1os, "two environments, one OS" (doc 00 decision); the site leads with "A phone OS for your personal security." and doesn't expand the name (doc 00 decision) |
| R8 | Rename to ee1os | **Done** (checked 2026-11-10): no earlier name left in the six forks at `ee1os-2026110622` or in this repo's scripts, except the note on the first keys (`scripts/generate-keys.sh:18`) and old result files; the old GitHub URLs redirect. In progress 2026-10-30. Done then: repo renamed `ee1os`; site renamed and moved to Worker `ee1os` in the "ID-Sky" Cloudflare account (ee1os.com, www); scripts, local manifest and docs point at `github.com/ee1os`; forks on `envs-17`: setup logo mask, notification label, duress text, setup screens, Updater URL (await approval and the next release). Keys: rotated to `CN=ee1os` by the owner (doc 08 *Key rotation*; the test phone is erased and reinstalled; the old keys are archived, never deleted). Local layout: one folder `~/work/ee1os` with `os/` (this repo), `site/`, `keys/` and `build/` (doc 08 *Layout on n5*); review hook in `/mnt/tank/scripts/ee1os`. Plan was: register/point ee1os.com (owner); rename the GitHub organization `os-ivan-gg` and this repo, then the Updater URL (R1), `scripts/envs-local-manifest.xml`, the release and tracking scripts, the boot logo and on-device strings that say the earlier name (doc 04, boot logo), `site/` drafts (`NAME`), key CN in `scripts/generate-keys.sh` before the release keys exist. Installed test builds update from the old URL, so the old release location keeps redirecting or serving until every tester is on a build with the new one. fri4.com stays owned |

## Stages

### Stage 0 — groundwork

- [x] Sparse checkouts + sync script (`scripts/sync-src.sh`)
- [x] Duress walkthrough (doc 03), dispatch design (doc 04), boot/update constraints (doc 06)
- [x] Full GrapheneOS 17 tree on n5 (2026-10-06; 1057 projects as of 2026-10-08).
      `frameworks/base` = `84183aff` = fork `envs-17`
- [x] All `file:line` references re-checked against the full tree (2026-10-08). Every project SHA
      equals the doc-01 table; four references corrected
- [x] Upstream issue #8505 confirmed; maintainer positions collected (doc 04)
- [x] Backlog B2–B8 (below)
- [x] Build container (`workspace/build-env/`): image built, `lunch` works inside (2026-10-09)
- [x] First emulator build of unmodified 17 (2026-10-10, super partition raised to 3584 MiB),
  emulator boots in about 25 s, `adb` works on n5
- [ ] `adb` from m3max over the ssh tunnel (doc 08)
- [x] Baseline test run on the unmodified build (doc 08, T1 + T2), results recorded: T1 797
  passed, one stock test class doesn't load; T2 needs Weaver, moves to T5
- [x] Weaver HAL on the emulator: none. Lockout there is the software limiter only

### Stage 1 — baseline experiments, no code

Unmodified GrapheneOS emulator build, scripted over `adb` (`tests/stage1.sh`). Each item
answers an open question; results go to `tests/results/`.

1. Owner PIN + one secondary user with its own PIN (`cmd lock_settings set-pin`, `pm create-user`).
2. Eviction: after `am switch-user 0`, is user N still unlocked (`am get-started-user-state N`)?
   After `am stop-user -w N`? With `no_run_in_background` set on N? Code reading predicts:
   - plain switch → N keeps running, unlocked (stop-on-switch defaults off,
     `UserController.java:581-591`);
   - with `no_run_in_background` → N stopped, CE key evicted asynchronously
     (`:1702-1713` → `LockSettingsService.java:4015-4026` → vold), so poll rather than check once.
3. Boot order: `settings put global allow_user_switching_when_system_user_locked 1`, reboot,
   switch to N before the owner unlocks (`UserManagerService.java:3362-3367`). Record what breaks.
4. Duress works on the emulator via `set-duress-credentials` (`LockSettingsShellCommand.java:417`).
   Destroys the emulator's data; run last, restart with `EMU_ARGS=-wipe-data`.
5. Lockout schedule with repeated wrong PINs (`SoftwareRateLimiter.java:107-129`): 5 failures →
   1 min, 10 → 4 h, 13 → 4 days, per the table.

**Results 2026-10-10** (`tests/results/2026-10-10-stage1-T3.md`):

- Item 2 as read: a plain switch leaves N `RUNNING_UNLOCKED`; `am stop-user -w` returns before
  the key is removed (CE names encrypted after 4–5 s); `no_run_in_background` stops N on switch
  away and locks it at once. But see 3c: one CE database stays open.
- Item 3: owner stays `RUNNING_LOCKED`; unlocking N first crashes system_server in the backup
  service (`UserBackupManagerService.java:622` → `ContextImpl.java:686-701`, checks user 0's
  unlock state for a system-context file). Stock code, reachable only through
  `allow_user_switching_when_system_user_locked`.
- Item 5: 4 mismatches, then `Request throttled`; right PIN accepted after 65 s. Goldfish has no
  Weaver, so this is the software limiter only.
- Item 4: duress fires from the shell verify (same `checkCredential` entry as the bouncer); the
  next boot stops at `init_user0_failed`. `input text` doesn't reach the keyguard bouncer, so
  keyguard entry is checked by hand (T4).

### Stage 2 — `REBOOT_BFU` alternate credential

Deliverable: commits on `envs-17` in both forks, exported to `patches/02-reboot-bfu/`, plus
test results. Design: doc 04.

- 2a. system_server, first version 2026-10-10 (fork `envs-17`): one reboot credential in its own storage
  slot instead of a table (doc 04 *Decisions*), checked after duress in
  `DuressPasswordHelper`; `RebootBfu` (`lowLevelReboot`); collision checks in memory against
  the owner credential, the second-factor PIN and duress, both directions;
  `ILockSettings.setRebootCredential` / `hasRebootCredential`;
  `cmd lock_settings set-reboot-credential` for scripted enrolment. Tests: `tests/stage2.sh`.
  **Results 2026-10-10:** every collision refused in both directions; reboot PIN at the
  owner's and at envB's prompt → down within 2 s, back in BFU after ~25 s, owner PIN unlocks with
  data intact, boot reason a plain `reboot,` (since changed, below); wrong/right PINs never
  reboot; wrong-PIN response time unchanged with 0, 1 or 2 alternates (D4; shell + adb
  latency, so it rules out a large difference, not a small one). Not covered then: the
  second-factor collision and password enrolment (password is now in `stage2.sh`, the second
  factor in the unit tests only). Patch: `patches/02-reboot-bfu/`.
- **Review fixes, 2026-10-11** (fork `7187029c`, tests `f554fde6`), from a code review of 2a:
  - a stored record that can't be parsed disabled nothing before and crashed system_server on
    any wrong entry (the worker thread let the exception out); now it disables only its own
    action, logs a fixed message, and deleting never parses;
  - an armed reboot escrow would have unlocked the users again after the reboot: cleared first;
  - a reboot queued behind the real credential of the same user is dropped;
  - owner removes the lock, or picks a primary / second-factor credential equal to the reboot
    credential → reboot credential deleted (all change paths pass `onPostLockCredentialChanged`);
  - boot reason `userrequested`, the power menu's, instead of none;
  - credential arguments zeroized on every path (binder methods incl. the inherited duress
    ones, shell command early returns);
  - collision check + write under one lock;
  - the wipe / reboot actions sit behind `DuressPasswordHelper.Actions`, so tests use the real
    helper: `AlternateCredentialsTests`, 15 tests.
  Decisions and accepted limits (precedence per attempt, accounting, lockout) in doc 04
  *Decisions*. Results: `tests/results/2026-10-11-stage2-T3.md`.
- 2b. Settings screen as drafted in doc 04 → *Settings flow*.
- 2c. Host test `RebootBfuTest` modelled on `DuressPasswordTest` (needs Weaver, so T5), manual
  matrix (doc 08). Keyguard entry of the reboot PIN is a T4 check, as for duress. The unit
  tests with the real helper are done (above); `LockSettingsServiceTestable` still returns a
  mock, so the stock tests don't exercise the hook.

### Stage 3 — environment B via the existing lockscreen user switcher

No new verifier. B is a secondary user; the user id is chosen on the lockscreen before any
credential is checked, so there is no cross-user throttling and no duress race.

**Code reading 2026-10-08: probably no framework patch needed.** Paths relative to
`frameworks/base/`; `UC` = `services/core/java/com/android/server/am/UserController.java`.

- **Eviction exists today without a device owner.**
  - `DISALLOW_RUN_IN_BACKGROUND` on N makes every switch away from N call
    `stopUsersLU(N, allowDelayedLocking=false)` (`UC:2736-2747`). The owner sets it in
    Settings → Users → N → *Run in background*
    (`packages/apps/Settings/src/com/android/settings/users/UserDetailsSettings.java:242-243`) or with
    `pm set-user-restriction --user N no_run_in_background 1`. Setting it while N is in the
    background stops N at once (`UserRestrictionsUtils.java:735-742`).
  - Power-menu **End session** (`GlobalActionsDialogLite.java:1281-1305`) falls back to
    `ActivityManager.logoutUser` when there is no device-owner logout
    (`UserLogoutInteractor.kt:59-67`). That switches to user 0, then
    `stopUser(N, allowDelayedLocking=false)` (`UC:1182-1230`). It only requires N to be a
    non-system user allowed to switch (`UserManagerService.java:3396-3411`). The device-owner
    gate (`DevicePolicyManagerService.java:12652-12656`, `:19467-19472`) applies to the DPM
    path only.
- **Any stop of a full secondary user evicts its key.** `config_multiuserDelayUserDataLocking`
  is false (`core/res/res/values/config.xml:3307`), and only Private space allows delayed
  locking (`UserTypeFactory.java:345`), so `canDelayDataLockingForUser` is false
  (`UC:1785-1794`). Chain: `finishUserStopped` → `dispatchUserLocking` →
  `LockSettingsInternal.lockUser` → `StorageManager.lockCeStorage` + keystore lock
  (`UC:1660-1713`). Skipped if N is restarted before the FgThread task runs (`UC:1709-1711`).
- **Without the restriction** a plain switch leaves N running and unlocked until an LRU stop
  past the running-user limit (`max(RAM_GB-2, 3)`, `ActivityManagerService.java:9733-9736`),
  26 h in the background (`config_backgroundUserConsideredDispensableTimeSecs`), or an
  explicit stop.
- `UserControllerHelper` (GrapheneOS) only adds the per-user
  `disallow_delayed_locking_on_user_stop` setting (`UserControllerHelper.java:14-24`, read at
  `UC:1786`); it matters for Private space only.
- User 0 can never be stopped (`UC:1323-1324`), so A's key stays in memory until reboot
  (accepted, doc 00 *Decisions*).
- 3a. Confirm on the emulator (Stage 1 item 2) that the restriction and End session behave as
  read. Patch only if Stage 3 must not depend on a setting; the minimal patch is in
  `stopUserOnSwitchIfEnforced` (`UC:2741-2747`).
- 3b. The toggle exists (*Run in background* off). Remaining work is wording: say that it
  evicts the user's keys on every switch.
- 3c. **Found 2026-10-10, patched in the fork.** After N stops, system_server kept
  `/data/system_ce/N/accounts_ce.db` (+ `-wal`, `-shm`) open, so vold removed the key with busy
  files and that database stayed readable. `purgeUserData` calls `AccountsDb.close()`
  (`AccountManagerService.java:1581-1596`), which closed only the DE helper
  (`AccountsDb.java:1456-1458` at `84183aff`). Since AOSP e866ee92 / 083147324f7b ("Remove detach_de_ce
  flag") the CE database is a separate `CeDatabaseHelper` (`:181`, `:1362-1365`) that nothing
  closed. `lsof` after a stop (`probe` with Settings, Dialer, Camera, Sync opened in N): 89 CE
  files open while N runs, only these three after the stop. Fix: close `mCeDatabase` too
  (fork `ce54caed`, `patches/03-environment-b/`). Retest on the fixed build: 93 CE files open
  while N runs, none after the stop, no vold warning. Stage 3 depends on this patch.

**Isolation evaluation, first version (2026-10-11; doc 00 goal 3).** What the emulator runs
show, with the fork's 3c patch:

| Property | Status | Evidence |
|---|---|---|
| B has its own credential, synthetic password and CE key | by construction | secondary user, doc 02 (not separately tested) |
| B's CE storage locked after *Run in background* off + switch away | shown | Stage 1 item 2: CE names encrypted at once |
| … after `am stop-user` | shown | CE names encrypted after 4–5 s; 3c: no CE file left open (`2026-10-11-stage3-T3.md`) |
| … after power-menu End session | read, not run | `UC:1182-1230`; T4 |
| Plain switch without the restriction | **not isolated**: B stays unlocked | Stage 1 item 2 (checked to 30 s) |
| A's CE key while B is in use | stays in memory until reboot | `UC:1323-1324`; accepted (doc 00 *Decisions*); `REBOOT_BFU` covers it |
| After a reboot, nothing is unlocked until a credential is entered | shown | Stage 2 `reboot` / `reboot-b`: owner `RUNNING_LOCKED`, sentinel unreadable |
| B usable before A after boot | experiment, works on the emulator | Stage 5 (backup fix + storage patch) |
| Duress still wipes everything from any prompt | shown for the shell prompt | Stage 1 item 4, 2026-10-11 regression; keyguard entry is T4 |
| Throttling of B's PIN | software limiter only on the emulator | Stage 1 item 5; Weaver is Stage 6 |

Not evaluated yet (no claim either way): what A and B share at device level (radios and
their configuration, public volumes, device identifiers, the user list itself; existence of B
is visible by design, doc 00 *Non-goals*); whether apps or services of A keep anything of B
in memory after B stops beyond the 3c case; behaviour on hardware.

### Stage 4 — automatic PIN dispatch

"The PIN decides": a credential typed at the keyguard is tried against the other environment
when it does not match the selected user. PIN-only, owner already unlocked since boot.
Upstream has rejected switch-to-user PINs (#8675, #8409), so this is fork-only by nature.

- 4a. Keyguard-only verify flag; second verification through user N's normal protector;
  duress check completed before the second verification; result names the target user;
  switch + dismiss for that user. In-app confirmation prompts never carry the flag.
- 4b. Accounting: a successful dispatch must not be reported as an owner failure
  (`KeyguardSecurityContainerController.java:1300`); remove the matched credential from the
  other user's wrong-guess cache (`SoftwareRateLimiter.java:400`); a throttled user blocks
  fallthrough.
- 4c. Try the last-used user first (stored user id, not credential-derived); measure counters
  over a scripted week of crossings.
- 4d. PIN A typed while B is foreground: switch to user 0, then stop N as in Stage 3.
- 4e. Enrolment-time collision check of PIN B against duress / alternates / PIN A.

**Status 2026-11-10.** The list above is the plan before the layout. What was built is the
A/B/duress layout (doc 04, *Built 2026-10-12* and *Decisions*):

- 4a built as one privileged call, `LockSettingsService.dispatchCredential`
  (`frameworks/base/services/core/java/com/android/server/locksettings/LockSettingsService.java:4662`),
  called from user 0's pad
  (`frameworks/base/packages/SystemUI/src/com/android/keyguard/KeyguardAbsKeyInputViewController.java:380`);
  in-app prompts don't dispatch.
- 4b partly: lockouts are per target and show their countdown on user 0's pad (doc 04
  decision 2026-10-21); the first B unlock after a boot still counts one failed attempt for A
  (doc 04 decision 2026-10-13, accepted).
- 4c not built: the order is always A, then B (doc 04 *Lock screen*).
- 4d moot: B has no lock screen of its own; screen off in B switches to user 0
  (`frameworks/base/packages/SystemUI/src/com/android/systemui/keyguard/KeyguardViewMediator.java:1989-2001`),
  and B stops because it can't run in the background.
- 4e built as the layout's collision rules: B's changes and alternate enrolments are checked
  against A's PIN and the alternates, A's own changes are not (doc 04 decision 2026-10-13).

### Stage 5 — B before A after boot (experiment, may be dropped)

Only if Stage 1 item 3 looked workable. Decide in/out and record it in doc 00. Decided: in,
required by the layout (doc 00 decision 2026-10-11).

Stage 1 item 3 (2026-10-10): unlocking N while the owner is locked crashes system_server in
`BackupManagerService` (Stage 1 results). Cause, read 2026-10-10:

- `UserBackupPreferences` opens `/data/system_ce/N/backup/backup_preferences` (N's CE, unlocked)
  with `getSharedPreferences(File)` on the system context (`UserBackupPreferences.java:37-41`).
- The system context is flagged credential-protected because its `LoadedApk` has no data dirs
  (`ContextImpl.java:3947-3952`), and `credentialProtectedStorageCheck` throws unless
  `myUserId()`, always 0 in system_server, is unlocked (`:687-701`). It is a throw, uncaught on
  the backup thread.
- Fix: `createDeviceProtectedStorageContext().getSharedPreferences(file, …)`: same file, no
  check. The same idiom is used in `services/usb/java/com/android/server/usb/UsbDeviceManager.java:1132-1136`.
- Sweep of every `getSharedPreferences` in `services/` and `core/java/com/android/server`: no
  other call on the raw system context runs for N after boot. `AuthenticationStatsPersister`
  (`biometrics/AuthenticationStatsPersister.java:69`) uses it but only receives user 0's
  unlock; `RecoverySystemService` (`:229-233`) runs before `setSystemProcess`, when the check is
  off.

**Experiment 2026-10-10 with the fix** (fork `d34c6e71`, `patches/05-boot-order/`): N unlocks
first, owner stays `RUNNING_LOCKED`, no crash. Next blocker: N's shared storage stays
`unmountable` ("Reporting emulated;10 unmounted due to system locked", "Not ready to bind to the
ExternalStorageService for user 10").

**Cause, corrected 2026-10-11.** The first reading ("user 0's MediaProvider serves every user")
was wrong. Each user binds its own ExternalStorageService: the connection is per volume user
(`storage/StorageSessionController.java:83-93`), the bind is `bindServiceAsUser(…,
UserHandle.of(mUserId))` (`storage/StorageUserConnection.java:546-550`), and the service isn't
`singleUser` (`packages/providers/MediaProvider/AndroidManifest.xml:220`). Two owner-first
gates instead:

- the service component was looked up only in user 0's unlock (`onUnlockUser`,
  `StorageSessionController.java:273-282`, resolved as `USER_SYSTEM`, `:379`); until then the
  component is null and every connection fails with "Not ready to bind"
  (`StorageUserConnection.java:488-490`);
- `getVolumeList` reports every volume unmounted to callers other than MediaStore until user 0
  has unlocked (`StorageManagerService.java:3931-3935`, `:4003`).

**Patch 2026-10-11** (fork `066afecc`): the first user to unlock looks the component up, as
itself; user 0 still does it again when it unlocks. `getVolumeList` also reports volumes to a
user that has unlocked on its own. Result: `tests/stage5.sh storage` PASS: N's `emulated;10`
mounts, files can be written and read, MediaStore of N answers, the owner stays locked
throughout; after the owner unlocks, both users' storage works
(`tests/results/2026-10-11-stage5-T3.md`). Before in/out: next-list item 2.

### Stage 6 — real device

Dedicated test Pixel, own signing keys, never a daily device (since 2026-10-30 it holds real
data in B, doc 08 *Test levels*). Purpose: Weaver/secure-element
throttling, eSIM wipe and the real boot chain, none of which the emulator has. Manual steps
in doc 08.

## Fork and upstream

- **Decision 2026-10-09:** everything stays in the forks (branch `envs-17`). Nothing is
  proposed upstream for now.
- **Decision 2026-10-13:** the project moves to the GitHub organization `os-ivan-gg`, all
  public: the forks (frameworks/base, Settings, SetupWizard2, sepolicy, Updater), this repo
  (renamed from `grapheneos-envs`), `manifest`, `releases`, `site`. Reason: several repos that
  belong together, clean URLs for releases, room for testers. The site goes live only on the
  owner's go.
  *Added 2026-10-15:* a sixth fork, `platform_build` (build/make), keeps GrapheneOS's boot
  animation out (doc 00 decision 2026-10-15) and, since 2026-10-30, Auditor and Info (doc 00).
  The fork list is in doc 08 *Source control*.
- If that changes: GrapheneOS takes code as GitHub PRs on the per-component repos and feature
  requests on `os-issue-tracker`; discussion belongs in their chat rooms or forum, not the
  tracker ([#29](https://github.com/GrapheneOS/os-issue-tracker/issues/29)). Style is upstream
  style, 4-space indent, braces always, 100 columns (<https://grapheneos.org/build>). Expect
  maintainers to split, reword and reorder commits. #8505 is the place for a `REBOOT_BFU`
  proposal; Stages 4–5 would stay in the fork regardless.

## Not planned

- Multi-OS / multi-slot boot (doc 06).
- Environment concealment / deniability (doc 00, non-goals).
- There is no doc 05.

## Backlog

| # | Task | Result |
|---|---|---|
| B1 | Re-verify line references after each tree update | recurring; last full pass 2026-10-08 at frameworks/base `84183aff`. Not redone since: the tree is now on tag `2026110200` with our patches, so docs 01–03 and 06 read as a snapshot of upstream at their SHAs (stated at the top of each); doc 03 *In the fork today* has the current locations of the hook and the dispatch (2026-11-10) |
| B2 | Callers of `doVerifyCredential`, UI surfaces | 7 call sites, doc 03 *Who reaches the hook* |
| B3 | Duress code, branch `16` vs `17` | doc 03 *Changes since 16* |
| B4 | Stretch cost per failed attempt with N alternates | ~1.4 ms per scrypt on n5, one per same-type alternate, off the response path; doc 04 D6 |
| B5 | `Secondary` lock domain and the hook | duress fires there too; doc 04 Q4 |
| B6 | Existing locksettings tests | no duress unit test; `DuressPasswordTest` host test is the template; doc 04 *Test plan* |
| B7 | fstab / first-stage mount on `17` | `system/fs/fs_mgr`; emulator is not A/B; doc 06 |
| B8 | Settings screen flow | duress enrolment has no collision check; doc 04 *Settings flow* |
| B9 | Where can enrolment probe a candidate against the owner's Secondary PIN without the duress hook and without counting a failure? | nowhere: every path hits the rate limiter and Weaver; ask for the second-factor PIN at enrolment instead (doc 04 *Settings flow* 5) |
| B10 | PIN scrambling vs alternates (doc 04 Q4) | layout only, credential unchanged, no effect |
| B11 | Release provenance: `publish-release.sh` names the checkout's current SHAs, not what the signed build was made from | opened 2026-10-15: record the manifest, fork SHAs and upstream tag next to the artifacts at build time and publish that record. Partly done 2026-11-01: a user build writes `report.json` at build time (`scripts/release.sh`, doc 08 *Fork report*) and `publish-release.sh` tags those commits `ee1os-<bn>` in each fork. Done 2026-11-10: a user build's release notes take the upstream tag, manifest and fork SHAs from `report.json` instead of reading them from the checkout at publish time; a userdebug build's come from `releases/<bn>/provenance-<model>`, which `release.sh` writes after the post-build tree check. Builds older than that fall back to the checkout, with a warning |
| B12 | `state/base` and `upstream-watch` reports are on `flash/scratch` (not backed up) | done 2026-11-10 for the tracker's state: after each push `track-upstream.sh` copies `state/upstream-tag` and `state/base/*` to `~/work/ee1os/state-backup/` (flash/home); how to reseed is in the comment above `backup_state` in the script. The `upstream-watch` reports are still on scratch only |
| B13 | Post-quantum migration (ML-KEM key exchange, ML-DSA signatures) | opened 2026-11-25; doc 00 decision 2026-12-09 (PQ wherever it applies, said on the site where not); details under *Design notes* → *Post-quantum migration* |
| B14 | Mobile-data SIM of its own for the protected space | opened 2026-11-25, an idea, not scheduled; details under *Design notes* → *SIM for the protected space* |
| B15 | Motorola Signature 27 (`wukong`) | opened 2026-12-08, waiting for GrapheneOS (support expected 2027, after a Motorola firmware update; doc 00 decision 2026-12-08: test builds from their first alpha/beta). Facts: SM8975 (Snapdragon 8 Elite Extreme Gen 6), retail build `A172CW.36-19-4`, GKI 6.18; Motorola hasn't published its kernel or device source (MotorolaMobilityLLC/kernel-msm issue 907); OEM unlocking appears 7 days after the phone is first online, no unlock code; unlock and lock use Motorola's own `fastboot oem custom_os_*` commands, which GrapheneOS says will change; whether our own AVB key can be enrolled is not known. To do before their first release: (1) read-only checks on the phone: `fastboot getvar all`, `fastboot oem help`, whether an `avb_custom_key` partition exists, i.e. whether a lock with our own key is possible (the fact that decides *Hard requirements* for it; result into doc 06); (2) scripts take `TREE`, `STATE`, `DEVICE` and a tag channel (`alpha|beta|stable`) as variables, today's values as defaults (`track-upstream.sh:34` and its husky-only tag detection, `release.sh:21-25`, `release-models.sh:27`, `pack-flash.sh`, `generate-keys.sh`, `set-fingerprint.sh`); (3) a second tree `wukong-17` on scratch, never `keys/wukong` in the main tree: `release-models.sh:27` and `track-upstream.sh:91` treat every folder in `keys/` as a model to build and sign; needs ~250-350G (scratch had ~118G free on 2026-12-08; owner, 2026-12-08: an extra drive in n5 for it, the quota stays; `repo init --reference` to the main tree still saves ~100G); its own keys, not a copy of husky's; (4) `publish-release.sh` refuses wukong for the stable channel, and wukong never feeds `fork_report.py` or the site; (5) `upstream-watch.py` flags new `device_motorola_*` projects in GrapheneOS's manifest; watch kernel-msm issue 907. GrapheneOS's `script/generate-release.sh` knows Pixel codenames only; theirs will change with wukong support. On the phone, once ours runs: Weaver slot budget and that a wrong guess counts on A's and B's slots together (doc 00 threat model); duress wipe (secret deletion, eSIM reset); B switch and screen off back to A; reboot PIN; install page for Motorola's unlock and relock steps. Our own wukong port before GrapheneOS's (looked at 2026-12-08): not as a product. No device or kernel source; the needed firmware isn't shipped; a full port is 3-6+ months and thrown away when theirs lands. A generic system image (`aosp_arm64`, still in the tree) on Motorola's stock vendor and boot would run our framework changes but needs an unlocked bootloader and loses the hardened kernel, MTE, vendor-side sepolicy and firmware updates; Weaver depends on Motorola's vendor image. Allowed only as a lab test of at most two weeks: unlocked, no real data, never published |

## Design notes

Findings from design reviews of the secondary-user approach, kept because later stages rely
on them. Line numbers re-checked 2026-10-08.

- **Concealment is not achievable** with a secondary user: its existence is visible in system
  metadata (doc 00 non-goals).
- **Never let a software-comparable value select anything that grants access** (→ D2 in doc 04);
  alternates need collision rules (→ D1, D3).
- **Entering user N from the owner's keyguard** is feasible with N's normal hardware-backed
  verification and no new credential blob, but:
  1. hook a keyguard-only coordinator, not `doVerifyCredential` (`LockSettingsService.java:2689`,
     `:2709` would drag in every confirmation prompt);
  2. the duress check is asynchronous (`DuressPasswordHelper.java:50`), so a fallback to N must
     wait for it, or N can unlock before a colliding wipe;
  3. a throttled user 0 must block fallthrough, or primary precedence breaks;
  4. keyguard failed-attempt accounting would count every PIN B as an owner failure
     (`KeyguardSecurityContainerController.java:1300`);
  5. the software rate limiter keeps copies of wrong guesses (`SoftwareRateLimiter.java:400`),
     so a valid PIN B sits in memory as an owner wrong guess — doc 03 P5 is too absolute;
  6. the limiter is steep (5 failures → 1 min, 10 → 4 h, 13 → 4 days,
     `SoftwareRateLimiter.java:107-129`), and Weaver persists a failure before comparing
     (`IWeaver.aidl:83-98`), so try-0-then-N locks the owner out quickly;
  7. collisions can't be checked offline; enrolment has to submit the candidate once to the
     other user's verifier (→ D3).
- The explicit user picker avoids all of the above, which is why Stage 3 comes before Stage 4.
- Switching to N before the owner unlocks is blocked by UI policy only
  (`UserManagerService.java:3362-3367`); no cryptographic owner-first dependency found. Before
  owner unlock `getVolumeList` reports every volume unmounted, except to MediaStore
  (`StorageManagerService.java:3931-3934`, `:3995-4001`). Stage 1 item 3 tests what else breaks.

### Signed approvals by a Telegram button (plan, 2026-11-16; the signature is not built)

Owner, 2026-11-16: until the project releases to others, approvals stay unsigned and releases
are signed on n5 as now. For that point the approval is to be one tap in the OS topic, signed
by a key kept on de1. The same pattern already runs on de1 for another project's deploy
approvals (a relay plugin in the chat gateway that polls the bot, and a press socket), so the
parts below follow it.

First step, built 2026-11-17 (owner: buttons now, without a signature, new accounts or new
ssh access): the tracker's messages carry buttons and a press starts the action on n5
(doc 08 *Buttons*). It has the request, the `pending/<tag>` branches and the relay of the
plan below, with the press delivered to n5 by the relay itself; the signer and the check in
`verify-tree.sh` are the next step.

1. **Request (n5).** After the rebase the tracker already holds the tag when commits need
   approval (`scripts/track-upstream.sh:359-380`). It then writes the proposed `approved.txt`
   (a changed commit keeps the group of the line it replaces, a new one gets a proposed group),
   pushes the commits to a `pending/<tag>` branch of each fork so they can be read on GitHub,
   and posts one message in the OS topic through the Bot API: tag, the new lines, links, and
   two buttons, Approve and Skip.
2. **What the button carries.** `callback_data` is `ee1os:a:<22 chars>` (Skip: `ee1os:s:`),
   the first 128 bits of SHA-256 over the tag, the SHA-256 of the proposed `approved.txt` and
   a nonce. It names the list, so a press can't be moved to another list. Telegram allows 64
   bytes there.
3. **Press (de1).** A relay plugin claims the `ee1os` namespace, so the press is never passed
   on as chat text, and passes `{data, from_id, chat_id, message_id}` to a local
   socket of a small signer. The signer runs as its own user, holds an ed25519 key nobody
   else reads, accepts the socket only from the relay's user, checks the owner's Telegram id
   and the chat and topic, and signs `ee1os-approve v1 <data> <from_id> <chat_id>
   <message_id> <time>` (`ssh-keygen -Y sign`, namespace `ee1os-approve`).
4. **Back to n5.** The statement and its signature reach n5 either by a forced-command ssh
   user that can only drop that file, or by n5 asking de1 while a request is open (to decide;
   the first is a host change on n5).
5. **Check (n5).** The tracker stores tag, nonce, statement and signature next to
   `approved.txt` and commits them. `verify-tree.sh` then requires: a valid signature by a
   key in `/mnt/tank/scripts/ee1os/allowed_signers` (root's, doc 08 *Tree check*); `<data>`
   equal to the value computed from the tag, the committed `approved.txt` and the nonce; the
   owner's id in the statement. A request expires and is single use. Then `APPROVE=<tag>`
   runs as today, and the message is edited to say what happened.

What this adds: a process on n5 that isn't root (a build, a script, anything that can commit
to this repo) can no longer approve code for itself.

What it doesn't cover:
- The signer trusts the relay to say who pressed, so anything running as the gateway's user
  on de1 can forge a press. Fixed only by a receiver with its own bot token that the gateway
  never sees.
- Root on de1, a taken-over Telegram account, and root or the owner's shell on n5 (which can
  also reach de1 over ssh and change the check itself).
- The release keys are still on n5. The signature earns its keep together with moving release
  signing off n5; both are one task.

The command-line approval (`approve.sh`, then a signed commit from m3max) stays as the
fallback.

### Post-quantum migration (B13, 2026-11-25; waiting)

Read in the tree on tag `2026111800`; nothing was tested on a phone. Not urgent for signatures:
forging one needs a working quantum computer at that time. Traffic recorded today is exposed
later, so key exchange comes first.

| Part | Today | State of the code |
|---|---|---|
| Verified boot | RSA-4096 (`script/generate-release.sh:78` @ `01b6eac`) | `libavb` and `avbtool` know ML-DSA-65/87 (`external/avb/libavb/avb_crypto.h:104` @ `f957210`). Open: whether the husky and stallion bootloaders take an ML-DSA `avb_custom_key` |
| OTA payload | RSA-4096 releasekey | RSA and EC only: `system/update_engine/payload_consumer/payload_verifier.cc:154`, `:174` @ `79f478a4`; recovery the same, `bootable/recovery/otautil/verifier.cpp:279`, `:288` @ `42012428` |
| APK signatures | RSA-4096, husky and stallion | ML-DSA verified by the platform (`ApkSigningBlockUtils.java:446`, frameworks/base @ `7fdfbe8063cb`) and signed by `tools/apksig` (`SignatureAlgorithm.java:156` @ `54c5f4f`) |
| Keystore | — | ML-DSA behind `android.security.keystore2.mldsa_support`, enabled in `build/release/aconfig/cp2a`; StrongBox is declared KeyMint v3 on both models (`vintf/vendor/manifest/android.hardware.security.keymint-service-v3.citadel.xml`). Open: TEE KeyMint version, so hardware ML-DSA is unconfirmed |
| TLS | X25519, P-256, P-384 by default (`external/boringssl/src/ssl/ssl_key_share.cc:456` @ `0cd1f6a9`) | Conscrypt knows `X25519MLKEM768` (`NativeSsl.java:295`, external/conscrypt @ `73f37d85c`), no default found. Open: what the phone offers |
| Keystore super key | ECDH P-521, for `UnlockedDeviceRequired` keys created while locked (`system/security/keystore2/src/super_key.rs:81`, `:116` @ `cbb2ef16`) | no replacement in this code |

Plan:

- No ML-DSA for AVB or OTA now. Start when upstream GrapheneOS supports it, update_engine and
  recovery verify it, and a model's bootloader takes such a key.
- A new AVB key needs an unlocked bootloader, which erases the phone (doc 08 *Key rotation*), so
  the change goes with a planned rotation. The test phone holds real data and is not the first
  device.
- TLS groups: first see what the phone offers. A patch means a new fork (boringssl or Conscrypt)
  and may break servers; wait for upstream unless there is a reason.

Update 2026-12-09 (doc 00 decision of the same day; read in release notes and the tree during
the sync to `2026120600`, nothing tested on a phone):

- **TLS from apps:** GrapheneOS `2026120400` enables post-quantum key exchange for apps by
  default (its release notes). Comes with taking `2026120600`. Then check on the phone that the
  Updater offers `X25519MLKEM768`.
- **Update channel:** the Updater's URL is `https://github.com/ee1os/releases/releases/download/updates/`
  (packages/apps/Updater `res/values/config.xml:3`). Tested 2026-12-09 with a client offering only
  `X25519MLKEM768`: `github.com` and `api.github.com` refuse it; the download hosts
  `release-assets.githubusercontent.com` and `objects.githubusercontent.com`, and `ee1os.com`
  (Cloudflare), accept it. So the metadata request (which build a phone has and asks for) is
  classical today. Option: serve that path from `ee1os.com` (the Worker redirects to the GitHub
  asset), then point the Updater there. That is a new Updater fork commit, so it needs approval.
  Integrity doesn't depend on TLS: packages are checked against our releasekey.
- **Trust in upstream:** from `2026120600` GrapheneOS signs tags with ECDSA P-521 instead of
  Ed25519; the new `allowed_signers` is signed by the old key. Still classical; we follow their
  choice. Added 2026-12-09 after checking that signature (`ssh-keygen -Y verify`, namespace
  `allowed signers`); tag `2026120600` verifies with it.
- **AVB:** reported elsewhere that Pixel 10 bootloaders take an ML-DSA `avb_custom_key` but
  don't verify with it; husky unknown. Unchanged: wait, and test only on a spare device.
- **Site:** `ee1os.com` already negotiates `X25519MLKEM768` (Cloudflare). The guides now say per
  app whether it is quantum-safe (`site/guides/apps.json`, field `quantum`); recheck those
  lines with each app-list review.

### SIM for the protected space (B14, 2026-11-25; idea, not scheduled)

Wish: while B is in front, mobile data uses the SIM chosen in B; when B is left, A's SIM comes
back. Read in the code on tag `2026111800`; nothing was built or tried on a phone.

`T` = `frameworks/opt/telephony/src/java/com/android/internal/telephony` @ `f861adfc4c39`,
`C` = `packages/modules/Connectivity` @ `6ab5be47d49a`, `F` = `frameworks/base` @ `7fdfbe8063cb`,
`S` = `packages/apps/Settings` @ `a1686106155f`.

What the code allows:

- The SIM for data is one device-wide value, `Settings.Global.MULTI_SIM_DATA_CALL_SUBSCRIPTION`
  (`T/subscription/SubscriptionManagerService.java:863-872`). No code was found that changes it
  on a user switch, so a choice made by hand in B stays after B is left.
- Two SIMs can't carry internet for two users at once: an unrestricted internet request for
  the other SIM is refused, apart from network validation (`T/data/PhoneSwitcher.java:1320-1331`).
  Only switching is left, which fits B, since B runs in front only.
- `setDefaultDataSubId` needs `MODIFY_PHONE_STATE` and has no user check (`:3610-3618` in the
  same service), so system_server can call it with no change in telephony.
- Changing the default turns user data off on the other active SIMs
  (`T/MultiSimSettingController.java:541-543`, `:997-1017`), so putting A's SIM back is not enough:
  A's "mobile data on/off" has to be restored too.
- Turning user data on for a SIM that isn't the default makes it the default and writes
  `user_preferred_data_sub` (`:383-398`). Such an event can still be queued when B is left.
- With one active SIM left the platform picks it (`:653-657`), so "B's SIM is missing, so no
  data" doesn't hold by itself.
- Each user has its own VPN (`F/services/core/java/com/android/server/VpnManagerService.java:103`,
  UID ranges `connectivity/Vpn.java:1650`), and A's may stay up while B is in front. It doesn't
  choose the SIM. VPNs need nothing from this work.

Design:

1. Settings: one entry "SIM for mobile data" on B's device unlock page
   (`S/res/xml/safety_center_device_unlock_subpage.xml:85`), shown in B only
   (`S/src/com/android/settings/ext/ExtSettingControllerHelper.java:69`). Default "Same as main
   space". It only stores the choice, in B's `Settings.Secure`.
2. A new class in `F/services/core/java/com/android/server/ext`, started from
   `SystemServerExt.initBgThread`. It listens with `IUserSwitchObserver`, answers at once and
   works on one handler thread. It watches B's choice, SIM changes and the default as well.
3. Before the first change it saves A's state to a file in `/data/system`: default SIM, user
   data on/off, `user_preferred_data_sub`, B's serial number. The file isn't overwritten until
   the restore is finished, so a quick second entry can't save a half-switched state.
4. Entering B: set the default, then turn data on for that SIM, in that order. SIM not active:
   turn data off on A's SIM until B is left.
5. Leaving B, and at boot when the file exists: put all three values back, again after the
   subscriptions have loaded, and delete the file only when they match and stay so. Telephony
   handles these calls from a queue, so a read right after the call proves nothing. A's data
   stays off if A had it off. B deleted: the same.
6. If the default moves away while B is in front: set it again, a few times per entry at most.

Limits: a preference, not isolation. Either space may use the other's SIM for a moment around a
switch, with no known upper bound, and after a reboot in B until the restore. A's background apps
use B's SIM while B is in front. Auto data switch has to be off by hand on both SIMs. Both SIMs
stay registered from one phone. A still sees the second SIM. Wi-Fi, calls and SMS are not
touched (SMS stays off in B, doc 04 decision 2026-10-13).

Not chosen:

- Remembering the stock picker's choice per user: Settings writes it in several places and the
  platform changes it too.
- Per-user routing in Connectivity: the one-internet limit above, and
  `setProfileNetworkPreferences` takes only work profiles or a device owner
  (`C/service/src/com/android/server/ConnectivityService.java:15515-15527`).
- Turning the other SIM off with `setUiccApplicationsEnabled`: no calls on A's SIM while B is open.
- A firewall (`FIREWALL_CHAIN_OEM_DENY_*`) that keeps A's apps offline while B is in front and B's
  offline until its SIM carries data: the next step if strict separation is wanted, about
  as much work again. System UIDs stay exempt (`C/bpf/progs/netd.c:827`).
- Hiding the second SIM from A (`setSubscriptionUserHandle`,
  `T/subscription/SubscriptionManagerService.java:4704`): a filter for apps, depends on a flag
  whose value here is unknown (`:4842`).

Size: about 250-350 lines and tests, an estimate. Rebase: two upstream files get a line or an
entry each (`SystemServerExt.java`, the device unlock XML); the rest is new files and
`strings_protected_space.xml`. No new fork. The risk is a silent change of behaviour in
`MultiSimSettingController` or of the `user_preferred_data_sub` name, which no conflict shows.

Plan, if it is taken up (each step needs the owner's go-ahead):

1. By hand, no code: two active SIMs in the test Pixel, switch the SIM for data 5-10 times and
   time the gap without internet. A few seconds: go on. Much longer or unstable: drop the idea.
2. Decide whether B may use Wi-Fi, and whether a preference is enough or strict separation
   is needed.
3. The class in `F` with unit tests: entry and leaving, quick re-entry, late enable event, boot
   with the file, B deleted, SIM inactive, A's data off.
4. The entry in Settings.
5. On the Pixel with two SIMs: the same cases, screen off, reboot in B, a call on A's SIM; then
   the unit tests into the gate and the phone check repeated for each release.
6. Decision in doc 04, approval, changes page.

Open: how long a switch takes on husky and stallion; whether the models' overlays set
`config_voice_data_sms_auto_fallback` (default false, `F/core/res/res/values/config.xml:6845`),
which makes the platform go back to `user_preferred_data_sub`; what a call does to the data SIM.

### Lock screen dispatch on the scene container (QPR2 port, 2026-12-09; plan)

GrapheneOS `2026120600` is the first stable release on Android 17 QPR2. Its release config
(`cur` -> `aosp_current` -> `cp4a`, was `cp2a`) inherits `cp3a`, which sets
`com.android.systemui.scene_container` ENABLED and READ_ONLY
(build/release `aconfig/cp3a/com.android.systemui/scene_container_flag_values.textproto`).
`SceneContainerFlag.isEnabled` is that flag alone. So the legacy bouncer
(`KeyguardAbsKeyInputViewController`, `KeyguardSecurityContainerController`), where Stage 4 and
the protected-space keyguard commits live, no longer runs. Turning the flag off isn't an option:
it is READ_ONLY, `transition_to_bouncer_while_switching_users` is also on, and GrapheneOS's
biometric second factor PIN is a scene-container auth method. Decision: rebuild those five
SystemUI commits on the scene container. The services side ports as before (frameworks/base
branch `port-2026120600-wip`, notes in `port-2026120600-notes.md` next to the tree).

Plan (read at tag `2026120600`; all paths under packages/SystemUI/src/com/android/systemui):

- **Check:** `authentication/domain/interactor/AuthenticationInteractor.kt:253` `authenticate()`.
  On user 0 with a protected user and a PIN, call `dispatchCredential` instead of
  `repository.checkCredential`. Duress and reboot stay inside that binder call. Before it,
  `shouldSkipAuthenticationAttempt` (`:376`) returns on user 0's lockout alone (`:383`), which
  would block B and duress: on the dispatch path, skip only while every target is locked out.
- **No success for user 0 on a B match:** don't `notifyOnAuthResultListeners(true)` or report
  SUCCEEDED; `DeviceUnlockedInteractor` turns that into a process-wide `BouncerInput` unlock
  (`deviceentry/domain/interactor/DeviceUnlockedInteractor.kt:255`), which would drop user 0's
  keyguard before the switch.
- **Switch, then finish B's lock screen:** store B's user id (single use), `switchUser`. With
  `transition_to_bouncer_while_switching_users` the mediator shows B's bouncer and waits for it
  (`keyguard/KeyguardViewMediator.java:726`, `:740`); unlocking first would stall that wait. After
  the switch, if the selected user is the stored id and `StorageManager.isCeStorageUnlocked(id)`,
  set the unlock status for B as a bouncer unlock; drop the mark on any other switch. Ignore trust
  on this path (`DeviceUnlockedInteractor.kt:254`, `:349`): user 0's trust must not open B. If a
  SIM PIN is needed, don't go straight to Gone.
- **Lockout:** the stock countdown and the pad's input gate follow the selected user's lockout only
  (`BouncerMessageViewModel`, `BouncerOverlayContentViewModel`). Keep the pad usable while any
  target can still be tried, show our own countdown, and don't report a lockout for user 0 when
  only B is throttled.
- **Known gap to keep closed:** verification of B also unlocks B's CE storage in system_server
  (`doVerifyCredentialInner`); a switch that is cancelled leaves B unlocked behind user 0, as on
  the legacy path (`onCancelled` there still switched). Keep that rule: finish the switch.
- A B match doesn't clear user 0's failures or satisfy user 0's second factor.

Tests: the emulator gate's keyguard cases (B switch, screen off back to A, lockout of either user,
duress and reboot PIN on user 0's pad) and T13 on the phone before any release.

## Review log

Outside reviews, advisory only, no file writes.

| Date | Reviews | Subject | Outcome |
|---|---|---|---|
| 2026-10-30 | 3 | Project domain fri4.com | Best reading `4` = `a`, *fría*, "cold" → BFU; also Scandinavian *fri*, "free"; `3744` on a phone keypad. Risks: Frida, FRIA (EU AI Act), cold-boot attacks, spoken ambiguity |
| 2026-10-30 | 2 | Project domain ee1os.com | Both rank "two environments, one OS" first; one adds "encrypted environments". Risks: Eelo (old /e/OS name), `1`/`l`/`I`, EE carrier, "-os" reads as a fork (accurate for us). One summary: "ee1os has the cleverer explanation; fri4 has the cleaner brand." Owner chose ee1os (doc 00 decision 2026-10-30) |
