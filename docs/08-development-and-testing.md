# 08 — Development environment, testing, phases

How the work in `07-roadmap.md` is built and tested. The stage *content* lives there; this
doc is the procedure.

## Machines

GrapheneOS builds only on x86_64 Linux (<https://grapheneos.org/build>).

| Machine | Role |
|---|---|
| `n5` | Build host and emulator host. TrueNAS SCALE, so nothing is installed on the host: the build runs in a Docker container. 24 threads, 91 GB RAM shared with Immich, ollama etc. → `JOBS=12`, `MEM=44g`, `MEMSWAP=68g` (with the zram swap below), `HIGHMEM=2`. |
| m3max | Editor (remote over SSH), `adb`, `scrcpy` for the emulator screen. |
| test Pixel | Pixel 8 Pro (husky, Titan M2), set aside for this project. Runs our signed user builds, bootloader locked on our key, updated by OTA; real data in B since 2026-10-30 (rules under *Test levels*). |
| `de1` | Fallback build host (8 threads, 62 GB RAM, Debian 13 → same container). |

## Layout on n5

One folder, `~/work/ee1os`; work starts there.

```
~/work/ee1os/                           flash/home: snapshots, tank, vv
  (local notes, in no repo)
  os/                                   this repo (github.com/ee1os/ee1os)
  site/                                 the site (github.com/ee1os/site)
  keys/                                 signing keys backup, archive/ for retired keys (700)
  build/                            ->  /mnt/flash/scratch/grapheneos (not snapshotted, not backed up)
    grapheneos-17/                      repo tree, branch 17 + local manifest
      .repo/local_manifests/envs.xml -> ee1os/scripts/envs-local-manifest.xml
      keys/                             signing keys used by release.sh
      out/                              build output (~100 GiB)
    ee1os/                          ->  ~/work/ee1os/os (seen as /src/ee1os in the build container)
    .secrets/                           key passphrase (owner-only)
    bin/repo                            repo launcher
    build.log, sync.log, state/
/mnt/tank/scripts/ee1os/                review hook for upstream-watch.py (outside the repo)
```

Nothing that can't be rebuilt lives under `flash/scratch`, except `.secrets/`, which is kept
out of the backups on purpose. Commits go to the forks on GitHub
and to this repo.

## Source control

- Everything is in the GitHub organization [ee1os](https://github.com/ee1os) (since
  2026-10-13; the forks were moved from `faeton/`, whose URLs redirect; the organization was
  `os-ivan-gg` until 2026-10-30, whose URLs redirect too). Forked repos, all on
  branch `envs-17` (created from GrapheneOS `17`): `platform_frameworks_base`,
  `platform_packages_apps_Settings`, `platform_packages_apps_SetupWizard2`,
  `platform_system_sepolicy`, `platform_packages_apps_Updater` (update URL), and
  `platform_build` (since 2026-10-15, created from tag `2026100600`; keeps GrapheneOS's boot
  animation out, doc 00). Add
  `platform_system_vold` only if a stage needs it. The local manifest
  (`scripts/envs-local-manifest.xml`) points those projects at the forks; everything else syncs
  from GrapheneOS. Other repos: `ee1os` (this one, `~/work/ee1os/os`), `manifest`, `releases`, `site`, and
  `.github` (the organization's front page).
- Work in the tree: `repo start dev frameworks/base packages/apps/Settings`, commit there,
  push with `git push fork HEAD:envs-17`. n5 has no GitHub SSH key; push over HTTPS
  (`gh auth setup-git` once, then
  `git push https://github.com/ee1os/platform_frameworks_base HEAD:envs-17`).
- One commit series per stage. When a stage is done, tag it in each fork (`stage2`) and export
  it here: `git format-patch fork/17..HEAD -o <this repo>/patches/02-reboot-bfu/`.
- Commit style: short subject in the imperative, upstream style, no noise.
- **Rebase routine** when GrapheneOS publishes a release we take (see *Which releases we take*; tags like
  `2026100600` in every repo): `scripts/track-upstream.sh` does it nightly (doc 07 R5). Only
  release tags: never merge or rebase onto upstream branch `17` between releases, it is their
  development line and a merge breaks the next rebase (doc 00 decision 2026-10-15). By hand:
  1. `repo init -b refs/tags/<tag> && repo sync -j8` (in tmux, log to `sync.log`);
  2. in each fork project: `git rebase --onto refs/tags/<tag> <old base> envs-17`, then
     `git push -f fork envs-17`; the script keeps the old base per repo in `state/base/`;
  3. rebuild, rerun the regression gate (below), update pinned SHAs in doc 01, re-verify
     line references (backlog B1).
  A conflict the tracker stops on can instead be resolved once in the tree, without pushing:
  with `rerere.enabled` and `rerere.autoUpdate` set in the fork's `.git/config`, rebase a copy
  of `envs-17` onto the tag by hand, resolve, `git rebase --continue`; git records the
  resolution, and the next tracker run replays it and holds the changed commit for approval
  (first used for `build/make` `base_product.mk` on `2026120600`, 2026-12-09).
  When upstream changed what our commits build on and they have to be rewritten, port them by
  hand onto the tag in a local branch `ported/<tag>` of the fork; the tracker then takes that
  branch instead of rebasing and always holds the release, approved by hand only (no Approve
  button: a patch-id doesn't show where a hunk applies, so read the whole diff against the tag).
  Drop renames the branch to `dropped-ported/<tag>`, so a later run of that tag rebases again
  (first used for `frameworks/base` and `Settings` on `2026120600`, QPR2's new lock screen).
- **Watching upstream between releases:** `scripts/upstream-watch.py preview` (nightly) compares
  our release tag (or the release held for approval, which `envs-17` already carries) with
  upstream branch `17` and flags what needs a decision before the next
  release: projects added or removed, a new AOSP base, commits touching files our forks
  change, and commits in the areas we depend on (credentials, duress, keyguard, boot animation
  and branding, product packages, Updater, setup, users, storage, private space). Routine
  changes are listed, not flagged. Reports go to `upstream-watch/` next to the tree; new
  flags go to klava hq (OS topic) once. If `state/review-hook` is an executable, it gets each flagged
  report and its impact review is saved as `<report>-review.md`. The message leads with the
  review's verdict (decision needed / test first / nothing to do) and its to-do lines, and
  reminds about a held release with the `APPROVE=`/`SKIP=` commands (the hook is local to n5, not part of this repo; the report is untrusted upstream text, so
  the hook may only read files). Projects whose history went backwards or that are past
  GitHub's compare limits (250 commits, 300 files) are flagged as well.
- **Which releases we take** (decided 2026-11-05: upstream tags about weekly, only some are
  monthly security releases, and each one costs a build, a gate and a phone run). The monthly
  release ships within about a week; so does any release that can't wait; the rest are left out and
  arrive with the next one we take, since a rebase goes straight to the newest tag.
  `upstream-watch.py classify <tag>` runs before anything is synced and compares with the tag
  we are on, reading the release notes of every tag in between, so what a left-out release carried
  still counts when the next tag appears.
  Taken if any of: the security patch level of the `cur` release config rises; a new AOSP base; the
  release notes say "exploited", "exploitable" or "in the wild"; a commit that isn't a revert or
  fixup mentions both a topic (lock screen, keyguard, credentials, Weaver, duress, USB) and a fix
  (fix, vulnerability, security, bypass, prevent, restrict, CVE). A failed check, or commits that
  can't all be read, also means taken.
  Otherwise `track-upstream.sh` records the tag in `state/skipped-tag` and says so once;
  `FORCE_TAG=<tag>` takes it anyway, once no release is held. On the tags after `2026100600` that
  takes `2026101600` (lock screen fix) and `2026110200`, and leaves out `2026102100` and `2026110100`.
  Left to the monthly on purpose: kernel fixes (prebuilts list none; the release notes do, but
  matching USB there would take tags for unrelated drivers), other security notes such as a removed
  root certificate or a remote denial of service, and commits upstream dropped, which like reverts
  aren't fixes and get the strategic check when a later tag is taken. Not read: projects on the
  `grapheneos-gitlab` remote (Vanadium), and new paths with nothing to compare with.
  Taking a release doesn't change what follows: strategic ones are still held for approval.
- **Strategic releases wait for the owner:** `track-upstream.sh` runs `upstream-watch.py check
  <tag>` first. If it flags anything, the release is synced, rebased, built and gated as usual
  but not pushed; the message links the report. `APPROVE=<tag> scripts/track-upstream.sh`
  pushes it (refused if a fork's `envs-17` moved since the build or `out/` holds another
  build); `SKIP=<tag>` drops it and puts the forks back. While one is held, a newer release is
  announced once and waits. Routine releases go through on their own.
- **Safety rules of `track-upstream.sh`:** it starts only when every fork's local `envs-17`
  equals the fork on GitHub, rebases from `state/base/<repo>` (the upstream commit under
  `envs-17`, seeded 2026-10-15 with the `2026100600` commits), puts the branches back on any
  failure before the push, and pushes with `--force-with-lease` against what it rebased
  from. Vendor modules (`vendor/google_devices/<model>`) are generated by adevtool, not synced,
  and refuse to build once a sync moves `vendor/adevtool` past the commit they were made with
  (`adevtool-version-check.mk`). After the rebase the script regenerates each outdated module
  (husky first, then every other model in the tree) with `scripts/vendor-module.sh <model>` in
  the build container, ollama paused; the stock factory image is downloaded into
  `vendor/adevtool/dl/` when the release needs a new one. A failure stops the run like a failed
  build. Decided 2026-10-19: release 2026101600 moved adevtool and its first build failed at
  product config. After the sync it also stops if any project has files missing from its
  checkout: `repo sync` reported success for 2026101600 while `external/talkback` lacked its
  prebuilt APK (objects never fetched); deleting that project and syncing it again fixed it.
  A build that ships any `bootanimation*.zip` is refused (no GrapheneOS boot animation,
  doc 00). A release counts as done (`state/upstream-tag`) only when the forks and the manifest
  are pushed. The manifest's `envs-17` follows the fork branches; its `<tag>.os` tag sits on
  a commit that pins the forks to their `<tag>.os` tags, so a release can be synced again
  exactly.
- **Tree check before anything runs or is signed** (decided 2026-10-30): `scripts/verify-tree.sh`
  fails, with every reason, unless the tree is exactly what was reviewed. Fork commits over the
  upstream tag (`HEAD`, not the fork on GitHub) must match `patches/approved.txt` as committed
  in this repo's `HEAD`, by patch-id: no extra, none missing, no merge or empty commits. Each
  fork must sit on the tag's commit, the tag signed by GrapheneOS
  (`scripts/grapheneos-allowed-signers`, from grapheneos.org/allowed_signers) and pinned by the
  tag's signed `default.xml`. Every other project must be at that manifest's revision, with no
  project it doesn't list; `.repo/local_manifests` holds only `envs.xml`. No project may have
  uncommitted, untracked or ignored files (except `vendor/adevtool`'s `dl/` and
  `node_modules/`), assume-unchanged or skip-worktree entries, replace refs or grafts; each
  fork's `HEAD` is its `envs-17` branch, the one that gets pushed. Outside the projects, the
  dirs that hold them (the root, `device/`, `vendor/`, ...) contain only projects, the dirs
  leading to them and linkfile/copyfile targets matching their sources, plus `out*/`, `keys/`
  and `releases/` at the root: a stray `device/x/vendorsetup.sh` would run at `envsetup`. Every
  generated vendor module (soong reads them all in any build) matches `state/vendor/<model>`
  (adevtool commit, factory image with its SHA-256, a hash over paths, modes, link targets and
  contents), written by `vendor-module.sh`; the adevtool commit is required for the model being
  built (`VENDOR=<model>`). Husky and
  stallion were recorded from their existing modules on 2026-10-30 (adevtool `78aac18c`,
  images `cp3a.261005.005`, SHA-256 equal to Google's in the file names). About 7 s on n5.
  - `scripts/approve.sh <repo> <commit>...` adds lines (`<repo> <patch-id> <short-sha>
    <subject>`, only the first two are checked); `--draft` lists every commit over the tag,
    `--prune` drops lines no commit has any more (`TAG=<tag>` for a held rebase). It doesn't
    commit: the owner reviews and commits `approved.txt` from m3max. The first list
    (63 commits on `2026102100`) became the reference with the owner's OK.
  - Patch-id: `git show --binary --full-index --no-renames`, no user config, then `git patch-id
    --verbatim` (whitespace counts; it can't be combined with `--stable`, and file order is
    fixed by git anyway). A clean rebase keeps it: all 62 commits kept their ids from
    `2026101600` to `2026102100`. A rebase that changes a commit (conflict, changed context)
    gives a new id, and that commit is approved again. Reason: patch-ids survive the nightly
    rebase where commit SHAs don't; what upstream changes around our patches is
    `upstream-watch.py`'s job.
  - `release.sh` checks before the build (an unreviewed `build/make` runs at `lunch`), builds in
    an emptied `out_release/` (its old outputs and otatools would be signed or run otherwise),
    checks again, then signs. No way around the check. The signing keys and the passphrase
    are in the container only for the signing step: `run.sh` covers `keys/` and `.secrets/`
    with an empty root-only tmpfs unless `KEYS=1`; the build doesn't read them.
  - `track-upstream.sh` checks right after the rebase, before anything from the tree runs
    (adevtool included). If the only failures are commits to approve, it holds the release
    unbuilt (approve, prune, commit `approved.txt`, then `APPROVE=<tag>`, which checks, builds
    and pushes); any other failure, or a check that fails without saying why, stops it and puts
    the forks back. After the vendor modules it checks the whole tree again, and its push
    (`publish()`, also for `APPROVE=`) once more. Unapproved code is never built: a build can
    write to this repo and `state/`, so it could rewrite the check itself.
  - Not covered: root or the owner's shell on n5 (it can change the check itself); moving
    signing off n5 is a separate task. Approvals are checked against SSH signatures once
    `/mnt/tank/scripts/ee1os/allowed_signers` (root's, outside the repo) exists; until
    then anyone who can commit to this repo's `HEAD` on n5 can approve. Deferred 2026-11-10
    (owner): the file doesn't exist and isn't planned for now; approval may later be signed
    through a Telegram button instead (plan: doc 07 *Design notes*, 2026-11-16).
- **Fork report: what differs from GrapheneOS** (decided 2026-11-01, doc 00). Each stable
  release gets a public page, `ee1os.com/changes/<bn>/`, that compares the six forks with the
  signed GrapheneOS tag file by file and says why each change was made.
  - Every `patches/approved.txt` line names a group: `<repo> <patch-id> <short-sha> <group>
    <subject>`. `patches/changes.toml` explains each group in plain words (`title`, `what`,
    `why`, `docs`, `notes` for a file the text doesn't cover). `scripts/ledger.py` checks the
    two together; `verify-tree.sh` runs it (`scripts/verify-tree.sh:52-58`), so a release can't
    be built with a commit whose group isn't explained. Approve with
    `scripts/approve.sh -g <group> <repo> <commit>...`; after a rebase changes a patch-id, the
    new line takes the group of the line `--prune` drops.
  - `scripts/fork_report.py` reads the trees, not the commits, for what changed: path, mode and
    git object id at the tag against the release commit (`ls-tree`, `diff --numstat
    --no-renames`); commits only say which groups changed a file. A file changed and later
    restored is "touched, no net change". Each file gets its git blob id and the SHA-256 of
    its bytes (cached by blob id in `state/sha256/`), each project its git tree id. It stops
    without writing anything if a commit isn't approved, a group has no text, a note names a
    file its group didn't change, the tag isn't signed (`grapheneos-allowed-signers`), a fork
    isn't on the tag, or, for `--release`, the ee1os commit isn't on `origin/main`.
  - After the post-build tree check `release.sh` writes `releases/<bn>/provenance-<model>` for
    every build (upstream tag, manifest and fork commits, `scripts/release.sh:52-66`;
    `publish-release.sh` takes a userdebug build's source lines from it, a user build's from
    `report.json`), and for user builds only `releases/<bn>/changes/`
    (`scripts/release.sh:69-73`): `report.json`, `index.html` (`fork_report_html.py`)
    and `files-<bn>.tsv.gz` (every file of the six forks, ~6 MB). `publish-release.sh` tags the
    reported commits `ee1os-<bn>` in each fork and pushes the tags (never moved; `<tag>.os`
    is, so it can't anchor old pages), uploads the TSV to the GitHub release, copies the page
    into the site repo's `changes/` and rebuilds `changes/index.html`. Committing and
    deploying the site stays manual, after a look. Testing builds get no page or tags.
  - A published page is never regenerated. `fork_report.py --check releases/<bn>/changes`
    rebuilds its `report.json` from the commits it records and compares; `--preview --out
    <dir>` shows the current tree. Tests: `tests/fork-report/run.sh`.
- **Buttons** (decided 2026-11-17, owner: decisions on a release are taken in the OS topic by
  a tap; unsigned for now, the signed step is planned in doc 07 *Design notes*). Three
  messages of `track-upstream.sh` carry buttons, and still name the command:
  a release left for the next monthly one ("Take it anyway" = `FORCE_TAG=`), a built release
  held for strategic changes ("Push" = `APPROVE=`, "Drop" = `SKIP=`), and rebased commits
  waiting for approval ("Approve and build", "Drop").
  - `scripts/press.py ask` posts the message and keeps, per button, the SHA-256 of its
    one-time string (`ee1os:<22 chars>`), the action and the tag in `state/press/open/`.
    `press.py watch` (started when a button is posted and kept going by cron every minute
    while one is open; then it looks every 2 seconds, so a tap is answered in a few seconds;
    with no open button it looks once a minute) takes presses from `state/press/inbox/`. A press
    counts if the string is known and unused, the presser is the owner, and the chat and
    message are the ones it was posted in; then the action must still fit the state (the tag is
    still held, built or not as the action needs; a release left out is still newer than what
    the forks are on). While the nightly run or a build is working the press is refused and
    the button stays. A long action runs in its own tmux session,
    logged in `press.log`. The message is edited to say what happened and loses its buttons.
  - "Approve and build" is offered only when `scripts/approve-held.sh --list <tag>` can
    approve every waiting commit: in each fork the commits before and after the rebase pair
    up one to one, in order, with the same subject and author, and a changed commit is approved
    if the one it is paired with was; it keeps that group. A commit added, dropped, reordered
    or renamed is approved by hand as before. The rebased commits are pushed to `pending/<tag>` in each fork to be read
    first; the branch is removed when the release is pushed or dropped.
  - The bot's updates are received on de1, so a small relay there passes each `ee1os:` press
    to the inbox over ssh, as n5's existing diagnostics user. Its source and the settings
    (`press.conf`: owner id, chat, topic) are in `/mnt/tank/scripts/ee1os/`, outside this repo;
    without `press.conf` the messages are plain text as before. Installed 2026-11-19: the
    inbox is writable only by that user's group (mode 1730), `state/press/` is otherwise
    closed to other users, and the handler is TrueNAS cron 35.
  - Limit: n5 trusts the relay to say who pressed. Whoever can write the inbox, or runs as the
    relay's user on de1, can press an open button. They can't make it do anything but that
    button's action for that tag.
  - Signed releases (decided 2026-11-20, owner: after a release is taken, the stable builds
    for both models are made on n5 and go out on a tap, which may take up to a day).
    Since 2026-11-21 (owner) `track-upstream.sh` ends in this by itself once the source is
    pushed, on the nightly path and after "Push" or "Approve and build" alike, keeping its
    lock (`RELEASES=0` leaves it out).
    `scripts/release-models.sh build` runs `PUBLISH=0 release.sh user` for every model with
    keys, husky first, writes `state/ready` (the upstream tag, then `<model> <build number>`
    per line) and posts "Publish", the other level for the site (*Important updates*) and
    "Not now", open for 24 hours. It uploads nothing.
    "Publish" runs `release-models.sh publish <tag>`: `publish-release.sh` for each line whose
    `report.json` names that tag. "Not now" (`drop`) forgets the list; the signed files stay
    in `releases/`. After 24 hours the buttons do nothing; `release-models.sh publish <tag>`
    by hand still works. A new offer closes the one before, so a button only ever stands for
    the builds its message names. The build holds the tracker's lock; the two buttons don't
    wait for it (publishing uploads, tags `ee1os-<bn>` in the forks and copies the changes
    pages and the `updates.json` entry into the site repo). The site is still committed and deployed
    by hand.
  - Tests: `tests/press-test.py` (a local stand-in for the Bot API, nothing real is started)
    and `tests/approve-held-test.sh` (a throwaway fork); neither is in the gate.
- **Important updates** (decided 2026-11-25, owner). Someone who keeps the phone switched off
  gets no update notice; the site says when the last important update came out (a line on the
  home page, `/updates`, an Atom feed, English and Russian).
  - Important: a bypass of the lock screen, USB protection, a PIN, encryption or verified boot; a
    compromise over the network or radio without any user action; a hole that is being exploited;
    such a fault of our own. A higher patch level alone is routine. What can't be decided is
    *undecided*, never routine.
  - When a release is taken, `track-upstream.sh` runs `scripts/update_level.py record <tag>`, which
    writes `state/levels/<base>-<tag>.json` from three things: the facts `upstream-watch.py classify`
    collects (commit titles naming such a bypass, exploitation in the release notes, projects whose
    commits can't be read), the critical entries for bootloader, key storage and radios in Google's
    Android and Pixel bulletins between the two patch levels, and the `# Importance` section of
    the review of the check report. The report now also has the release notes, those bulletin
    entries and our own unpublished commits; `check` runs the review hook even with nothing flagged.
    Routine needs a review that says so and nothing against it; evidence against a routine
    review is undecided. A word such as "credential" in a title only counts through the review.
    A decided record is never replaced.
  - `release.sh` (user builds) runs `update_level.py build <bn> <model>`: everything taken since the
    last update in the site's `updates.json`, releases never published included, and our own new
    commits (groups `branding`, `look`, `apps` and `tests` aside, they count as undecided unless the
    review had them in front of it). The result, `releases/<bn>/update-<model>.json`, is not rewritten.
  - The Publish question shows the level and the evidence. "Publish" keeps the level, the other
    button changes it; an undecided update offers "Publish as important" and "Publish as routine".
    By hand: `release-models.sh publish <tag> [important|routine]`, or `LEVEL=` for
    `publish-release.sh`, which adds the build to the site's `updates.json` (working copy).
    Level and reason can still be edited there before the commit. Reasons are drafted from our own
    phrases (`CODES`), never from upstream text.
  - Builds of the same GrapheneOS tag and fork commits are one update, whatever the model. A
    model has an important update from its first build at or after it; until then the site says
    it isn't out for that model. The site's `deploy.sh` stops when a release in `changes/` isn't
    in `updates.json` or is undecided.
  - Limits: the site only changes when it is deployed, so between Publish and the deploy it still
    shows the state before; Vanadium and the kernels' own commits aren't read; a bulletin doesn't
    say which model an entry applies to, so it counts for all; a bulletin published later than
    the take, or extended afterwards, isn't seen.
  - Tests: `tests/update-level-test.py` (a temp directory, no network, nothing sent), and
    `scripts/tests/updates_test.py` in the site repo. Neither is in the gate.
- **Download counts** (decided 2026-11-22, owner). GitHub counts downloads per uploaded
  file and drops the count when the file is replaced, which every release does to the channel
  files and the old OTA zips. `scripts/download-counts.py` appends each file's count, when it
  changed, to `~/work/ee1os/state-backup/downloads.tsv` (time, release tag, asset id, name,
  downloads); `--show` prints the latest per file. The tracker runs it every night and
  `publish-release.sh` before it replaces anything. It is the only usage figure there is:
  nothing on the phone reports anything (the site's terms: the project collects no data), a
  download is not an install, and our own checks of a release are counted too.
- **Schedule** (TrueNAS cron, `sudo midclt call cronjob.query`): job 25 runs the preview at
  00:30, job 26 `track-upstream.sh` at 01:00 (n5 time, Europe/Lisbon). Logs:
  `upstream-watch.log` and `track-upstream.log` next to the tree.
- **Scripts:** `scripts/track-upstream.sh` (follow GrapheneOS, `DRY_RUN=1` to only detect and
  list the vendor modules it would regenerate), `scripts/vendor-module.sh` (adevtool, in the container), `tests/gate.sh` (the regression
  gate on the emulator, *Test levels*),
  `scripts/release.sh` (sign and publish one model), `scripts/update_level.py` (is an update important), `scripts/release-models.sh` (both models, published by button), `scripts/pack-flash.sh` (images
  for `fastboot flashall`). All report to klava hq, topic "OS" (890), through `/mnt/tank/scripts/notify-telegram.sh`.

## Build container

`workspace/build-env/` — `Dockerfile` (Ubuntu 24.04, AOSP build deps, uid 3000 so files stay
owned by `faeton`) and `run.sh`:

| Command | Does |
|---|---|
| `run.sh image` | build the image `grapheneos-build:24.04` (done 2026-10-09, 757 MB) |
| `run.sh shell` | interactive shell, `lunch` done |
| `run.sh build [targets]` | `m -j12 [targets]`, appends to `build.log` |
| `run.sh emulator` / `emulator-stop` | headless emulator in the background, adb on n5's `127.0.0.1:5555` |
| `run.sh exec '<cmd>'` | one command with `lunch` done, e.g. `adb`, `atest`, `tests/*.sh` |

Defaults: `LUNCH=sdk_phone64_x86_64-cur-userdebug`, `JOBS=12`, `MEM=44g`, `MEMSWAP=68g`,
`HIGHMEM=2` (since 2026-11-10; before, `JOBS=8`, `MEM=28g`, `HIGHMEM=1`, and the long jobs
passed the larger values themselves); all overridable by environment. `MEMSWAP=68g` needs the
zram swap below; with only `MEM` given, `MEMSWAP` equals `MEM`.

Phone builds also set `BUILD_NUMBER` and `BUILD_DATETIME`: `build/envsetup.sh` otherwise keeps
the number from `out/soong/build_number.txt`, so a new image would show the old one. `OUT_DIR`
gives a target its own output tree (e.g. `OUT_DIR=out_husky`): switching one tree between the
emulator and the phone redoes Soong's analysis and recompiles for the other architecture.
`run.sh build` logs `m`'s own exit code as `M_EXIT=` in `build.log`.

Memory: Soong sizes its highmem pool (metalava, R8, …) from the host's RAM via `sysinfo`
(`build/soong/ui/build/config_linux.go:19-27`, `config.go:1588-1616`). Inside the container
it sees all 91 GB and ignores the cap, so `run.sh` passes `NINJA_HIGHMEM_NUM_JOBS`. n5 has
no swap: exceeding the cap kills the build, not other services. The largest single process is
Soong's analysis of the whole tree. **Measured 2026-10-10:** `run.sh build nothing` with a
28 GB cap. `soong_build` was OOM-killed inside the container at 29 GB RSS, about 2 minutes
in; other services were unaffected. The analysis can't be made smaller from outside:
`soong_build` runs under `env -i` (no `GOMEMLIMIT`/`GOGC`) and with `GOMAXPROCS` = all CPUs
(`build/blueprint/bootstrap/command.go:71`). So a build host needs more than 28 GB for the
container.

What worked on n5 (2026-10-10):
- 24 GB zram swap, zstd, in RAM only; gone on reboot. Never swap on ZFS.
  `sudo modprobe zram && echo zstd | sudo tee /sys/block/zram0/comp_algorithm && echo 24G | sudo tee /sys/block/zram0/disksize && sudo mkswap /dev/zram0 && sudo swapon -p 100 /dev/zram0`
- The ollama model unloaded for the analysis (`ollama stop <model>`; the service keeps running).
- `MEM=44g MEMSWAP=68g run.sh build nothing`: analysis done in 2:20, peak **36 GB**, n5 never
  below 24 GB available.
- The analysis reruns when `Android.bp`/`.mk` files change **or a source file is added or
  removed** under a glob ("Globs changed, rerunning soong"). Edits to existing files go straight
  to compiling, which is where `JOBS`/`HIGHMEM` matter.
- A guard runs next to every long build: `/mnt/flash/scratch/grapheneos/guard.sh` in the build's
  tmux session. It kills the container below 4 GB available and logs to `mem.log`. On
  2026-10-10 it killed a re-analysis with the emulator (5.5 GB) and an ollama model loaded;
  stop the emulator (`run.sh emulator-stop`) before a build that adds files.

Incremental build times on n5 (2026-10-10, `JOBS=12 HIGHMEM=2 MEM=44g`):

| Change | Steps | Time | Peak container RAM |
|---|---|---|---|
| new files in `services/core` + an `ILockSettings.aidl` method (framework.jar changes, everything above it recompiles) | ~4500 | 46:46 | 43.7 GB (into swap), during the SystemUI compile |
| edits to existing `services/` files only | small | 2:48 | — |
| `services/` edits + a new test file in `servicestests` (analysis rerun, no framework.jar change), `droid FrameworksServicesTests`, 2026-10-11 | ~520 after analysis | 6:15 | 31.5 GB during analysis; n5 down to 9 GB available with the emulator stopped |
| test module only, existing files edited | small | <1 min | — |

So keep framework (`core/`) API changes rare and batch them.

The container uses host networking, so adb and the emulator ports are on
n5's loopback. From m3max: `ssh -L 5555:127.0.0.1:5555 n5`, `adb connect 127.0.0.1:5555`,
`scrcpy`.

Known: Soong prints "Build sandboxing disabled due to nsjail error" inside Docker. Builds
still work; the sandbox only guards against undeclared inputs.

## Edit–build–test loop

- First build: `run.sh build` (hours; watch `build.log`). Then `run.sh emulator`.
- Framework change (`frameworks/base/services`): `run.sh build services`, then
  `adb root && adb remount && adb sync && adb shell stop && adb shell start`.
  Needs the emulator started with `-writable-system` (default in `run.sh`).
- Settings change: `run.sh build Settings`, then the same `adb sync` + restart.
- Anything touching resources shared with SystemUI or the boot image: full `run.sh build` and
  restart the emulator.
- After a test that wipes (duress): `run.sh emulator-stop`, then
  `EMU_ARGS=-wipe-data run.sh emulator`.

## Test levels

| Level | What | Where | Command |
|---|---|---|---|
| T0 | It builds, no new warnings in touched files | container | `run.sh build` |
| T1 | Unit tests, locksettings | emulator (instrumentation) | `run.sh exec 'atest FrameworksServicesTests:com.android.server.locksettings'` |
| T2 | Host tests: GrapheneOS `DuressPasswordTest`, later `RebootBfuTest` | a target with a Weaver HAL (goldfish has none); since 2026-10-30 a second device, not the test Pixel | `run.sh exec 'atest DuressPasswordTest'` |
| T3 | Scripted scenarios over adb (`tests/*.sh`) | emulator | `run.sh exec /src/ee1os/tests/stage1.sh <item>` |
| T4 | Manual matrix at the real keyguard and in Settings | emulator via `scrcpy` | checklist below |
| T5 | Hardware behaviour | test Pixel | Stage 6 checklist |

Results: one file per run in `tests/results/` (`YYYY-MM-DD-<stage>-<level>.md`, build
fingerprint first line: `adb shell getprop ro.build.fingerprint`).

Every published build gets a phone-check file in `tests/results/` (rule since 2026-11-10;
releases 2026110508 to 2026110622 have none). Use the phone driver `tests/phone.sh` (added
2026-11-10) for it; the rules under *The test Pixel* below apply.

The emulator shares one adb server with every `run.sh exec` container (host network), so no
`adb connect` is needed. atest keeps its logs in the container's `/tmp`, which is gone after the
run; copy them out when a run needs a closer look:
`run.sh exec 'atest … > /src/t1.log 2>&1; cp -rL /tmp/atest_result_faeton/CURRENT /src/t1-logs'`.
The first atest run builds TradeFed, so don't pass `-it` to it. Instrumentation needs user 0 in
front and unlocked: after a reboot test, run `cmd lock_settings verify --old <owner PIN>` first.
Otherwise TradeFed reports the device unresponsive and reboots it (`sys.boot.reason` =
`reboot,shell`).

**Regression gate** (every change, every rebase): `tests/gate.sh`, run by `track-upstream.sh`
after the build and by hand after any fork change. Order (2026-11-10; the gate's own steps are
listed in its header comment, which wins if this list differs): build the emulator target;
on a wiped emulator the atest runs (`AlternateCredentialsTests`, then the whole locksettings
suite); `tests/keyguard.sh` on a wiped emulator of its own; `tests/usb-volume.sh` on another;
`tests/app-list.sh` on another (an app installed for B only isn't named in A's list of all
apps, and its page in A has no "Uninstall for all users");
`tests/other-users.sh` on another (a third user is stopped when the screen goes off; removing
B puts user 0's settings back);
`tests/delete-space.sh` on another (B's Settings has no Users screen; "Delete protected
space" asks for B's PIN, then B is gone and the phone is back in A);
on a third `tests/stage1.sh setup` (owner PIN and a second user, no protected space), then the
reboot PIN at both users' prompts (`tests/stage2.sh reboot`, `reboot-b`) and
`tests/stage5.sh storage`; last, the duress wipe on a wiped emulator of its own
(`tests/duress.sh --yes-wipe`: a protected space is set up, B enrols duress, the duress PIN is
entered as user 0; pass when the non-CE storage keys are gone and the emulator is off within
60 s). Any failure fails the gate. Duress must
still fire from every prompt it fires from today (doc 00 hard requirement). Decided 2026-11-10
(owner): duress is checked automatically on the emulator, as the last step because it destroys
the emulator's data; the wipe on hardware stays manual, on a second device, never the test
Pixel. Until 2026-11-10 the gate ran only the atest runs and `keyguard.sh`, and duress was a
manual step after it (`tests/stage1.sh duress --yes-wipe`, which now runs `duress.sh` without
a protected space; then `EMU_ARGS=-wipe-data run.sh emulator`). The duress script enters the
duress PIN through `cmd lock_settings verify`; `adb shell input text` doesn't reach the keyguard
bouncer on this build. Taps on the pad keys and single key events do: `tests/keyguard.sh`
types A's and B's PINs at the real bouncer both ways, locks B with an app open and checks that
A's lock screen comes back with nothing of B on top, and that the pad still sends every entry
during a lockout. Screenshots of the bouncer come out black (secure window), so it reads the
screen with uiautomator. Decided 2026-10-21: release 2026101600 changed the PIN pad's focus and the keyguard's
occlusion right next to our dispatch, and no automatic check typed at the lock screen.
Duress typed at the bouncer stays a T4/T5 check; the gate enters it through the shell.
`DuressPasswordTest` can't run on goldfish: it asserts Weaver reads after every verify
(`DuressPasswordTest.java:59`), so it runs at T5, on a second device (it wipes).

Known baseline failures (stock GrapheneOS 17, `tests/results/2026-10-10-stage0-T1-T2.md`):

- T1: `WeaverHidlBasedSyntheticPasswordTests` doesn't load. Its parent switched to
  `JUnitParamsRunner` in `18b79a00` but the HIDL subclass still uses `AndroidJUnit4`
  (`WeaverHidlBasedSyntheticPasswordTests.java:28`), so atest reports "Completed With ERRORS".
  Everything else passes.
- T2: fails at `:59` on goldfish (no Weaver). The second test then fails at `:52` because the
  first left a password set.

What the emulator can't show: secure-element / Weaver throttling (goldfish has no Weaver HAL,
so lockout is the software limiter, doc 03), eSIM wipe, verified boot with our own key, A/B
slots (goldfish is not A/B, doc 06).

**The test Pixel** (Pixel 8 Pro `3A101FDJG000C4`) holds real data in B since 2026-10-30: updates
by OTA, tests over adb only. No wipe, `-w` flash or duress PIN on it without the owner's OK for
that run; duress-wipe tests run on another device. Its USB-C port is set to "Charging-only when
locked, except before first unlock" (T12). Leaving B with the power button switches to A's
locked lock screen and adb disappears (from the Mac's USB list too) until A is unlocked: the new
USB session after the switch counts as locked. Locking inside A, and locking B after a
reboot-PIN boot (A still before first unlock), keep adb (T13). Drivers stop at that step and
wait for the owner to unlock A; don't count the steps run meanwhile as results. Not yet
confirmed against the setting itself (shell can't read `persist.security.usb_mode`).

## Phases

Each stage from the roadmap runs through the same steps: read → build → test → record. The
gate says when a stage is done.

| Stage | Dev work | Tests | Gate |
|---|---|---|---|
| 0 | container, first build, emulator up | T0; T1 + T2 on unmodified build as **baseline** | baseline recorded in `tests/results/`, failures there are known and listed |
| 1 | none (unmodified build) | T3 `tests/stage1.sh` items 1–5, T4 for keyguard steps | every item has an observed result; doc 07 Stage 1/3/5 updated with it |
| 2a | `frameworks/base`: reboot credential slot, `RebootBfu`, shell command, collision checks, lifecycle | T0, T3 `tests/stage2.sh` (every item), T1 incl. `AlternateCredentialsTests` (real helper, counting actions), regression gate | every check prints PASS; stock T1 unchanged; duress unchanged |
| 2b | `packages/apps/Settings`: Reboot PIN screens | T0, T3 `tests/stage2b.sh screens` (uiautomator), T4 Settings checklist | enrol / update / delete / collision errors work; no-lock, corrupt-record and second-factor states checked in T4 |
| 2c | `RebootBfuTest` host test | T2, T4 matrix | matrix fully green, wrong-PIN timing unchanged (D4) |
| 3 | `AccountsDb` close fix (3c); maybe wording in Settings | T3 eviction scenarios, `tests/stage3.sh openfiles`, T4 End session | eviction confirmed for restriction and End session; no CE file open after a stop |
| 4 | keyguard dispatch (fork-only) | T1, T3 crossing script, T4 | design notes 1–7 in doc 07 each covered by a test |
| 5 | experiment; backup fix; storage service on the first unlocked user | T3 `tests/stage5.sh storage` | every check PASS, then in/out decision recorded in doc 00 |
| 6 | flash test Pixel (manual); since 2026-10-14 signed builds, bootloader locked, OTA | T5, a phone-check file per published build | hardware throttling observed (2026-10-12); wipe and armed escrow on hardware still open (second device) |

### T4 checklist for `REBOOT_BFU` (Stage 2)

1. Owner PIN unlocks normally; nothing else happens.
2. Reboot PIN at the keyguard → device reboots; after boot it asks for the PIN (BFU).
3. Reboot PIN at an in-app credential confirmation (Settings → re-enter PIN) → reboots.
4. Reboot PIN at the fingerprint second-factor prompt → reboots (doc 04 Q4).
5. Duress PIN still wipes from the keyguard (destructive, last).
6. Enrolment rejects: reboot PIN = owner PIN, = duress PIN, = second-factor PIN. The
   collision checks add no failed attempt (the owner check itself may reset earlier ones).
7. A wrong PIN looks the same (message and timing) with 0, 1 and 2 alternates enrolled.
8. Storage upgrade: duress enrolled on an unmodified build, then the patched build boots and
   duress still wipes.
9. With PIN auto-confirm on, a reboot PIN of another length than the owner PIN: note when it
   can be submitted (the OK button is hidden until it is, `KeyguardPinViewController.java:113-121`).
10. Lockout countdown: the service fires the reboot PIN even then (doc 04 *Decisions*, Q5),
    but the keyguard blocks input during the countdown. Note which prompts still accept it.
11. Boot reason after the reboot PIN equals the one after a power-menu restart.

### Stage 6 (manual, human-run)

Current state (2026-11-10): the test Pixel runs our signed user builds with the bootloader
locked on our key (`yellow`, `flash.locked=1`, first seen in T9,
`tests/results/2026-10-14-T9-2026101318.md`; key rotated 2026-10-30, *Key rotation* below)
and updates by OTA. The first and second pass below are history; the checklist at the end
still applies, except that duress (item 5) never runs on this phone. Item 4 (armed escrow)
has not been run.

First pass (decided 2026-10-11, owner; done 2026-10-12): a `husky-cur-userdebug` build with test keys, flashed
with the bootloader left unlocked (`verifiedbootstate` = `orange`), so root and `adb` are
available for the Weaver measurements (doc 04, *Weaver-backed alternates*); nothing from
official GrapheneOS goes on the device first. The vendor module comes from adevtool
(`vendor/adevtool/bin/run generate-all -d husky`), with its helper tools from the main `out/`:
`run.sh exec scripts/vendor-module.sh husky`, which the tracker also runs after a sync that
moves adevtool.
Second pass (done; locked since 2026-10-14): build for the device target with release signing (GrapheneOS build guide, *Generating
release signing keys*), flash with the bootloader unlocked, set our AVB key, lock the
bootloader again. In the tree: `script/generate-keys husky` (keys under `keys/husky/`, AVB key
`avb.pem`, public part `avb_pkmd.bin`; owner-run, backed up offline), then `m
target-files-package otatools-package` and `script/finalize.sh`, then
`script/generate-release.sh husky <BUILD_NUMBER>` for the signed factory image and update
package under `releases/`. On the phone (owner-run): `fastboot erase avb_custom_key`,
`fastboot flash avb_custom_key avb_pkmd.bin`, flash the signed images, `fastboot flashing
lock` (wipes). A userdebug build signed with the same keys keeps root for tests; once locked,
every image must carry these keys. Then repeat the T4 checklist and observe Weaver throttling with repeated
wrong PINs. Never automated from this repo.

One key set for all models (decided 2026-10-14, owner): the keys made for husky also sign
every other model, so there is one passphrase, one backup and one verified boot fingerprint
(`70b98fe0…669f`) on the site. GrapheneOS uses a set per model, which limits a leak to one
model; with one holder and one build machine that buys little here. A new model gets
`keys/<codename>` as a copy of `keys/husky`, its vendor files from adevtool
(`generate-all -d <codename>`), then `DEVICE=<codename> scripts/release.sh`. Each model
still needs its own build: the images carry that model's kernel, drivers and firmware.
Moving a model to its own keys later means a wipe and reinstall on its phones.

#### Key rotation

Decided 2026-10-30 (owner): the first keys (2026-10-13, CN of the earlier name, fingerprint `65894abf`) are
replaced by a new set with `CN=ee1os`. Only one phone runs our builds, the test Pixel, locked
on the old key. The old keys are never deleted: they move to an archive and stay in the
backups. Reason: the rename (doc 00 decision 2026-10-30); a later rotation costs a wipe on every
tester's phone.

Why a wipe: a locked phone boots only images signed with the key in `avb_custom_key` (AVB),
and update_engine takes only a payload signed with the running build's OTA key (releasekey);
both change, so a new-key build can't arrive over the air. `avb_custom_key` can be changed only with the bootloader unlocked,
and unlocking erases the phone. Until step 9 the phone stays on the old key and keeps working;
nothing signed with the new key goes on the updates channel before that, or the phone would
download an update it then refuses.

Owner-run, in order:

1. **Before the erase** (the unlock in step 7 erases A and B; on the test phone both are test
   users, nothing to back up): note the layout to rebuild (B's PIN, the reboot PIN).
2. **Approve the fork commits** that are not in `patches/approved.txt` yet (`approve.sh
   --draft`, then `approve.sh <repo> <commit>…`, commit `approved.txt` signed from m3max), or
   `verify-tree.sh` stops the release build.
3. **New keys** on n5: `scripts/generate-keys.sh --rotate`. It checks the tree's keys match the
   backup, asks for `ROTATE`, moves the current keys to `grapheneos-17/keys/archive/<date>-65894abf/`
   and `~/work/ee1os/keys/archive/<date>-65894abf/`, the passphrase file to
   `.secrets/archive/`, then asks for a new passphrase (twice, at least 12 characters), makes
   the keys in the container, backs them up and copies them for every model that had keys.
   It prints the new fingerprint. If it stops after archiving, run `scripts/generate-keys.sh`
   without `--rotate`, then copy the keys for the other models (`cp -a keys/husky
   keys/stallion`). At the end it asks whether to save the passphrase in
   `.secrets/key-passphrase` (mode 600), so `release.sh` signs without asking.
4. **Offline copy** of `~/work/ee1os/keys/` (the new keys and the archive) next to the
   existing offline copy. Keep the old passphrase with the old keys.
5. **Fingerprint**: `scripts/set-fingerprint.sh` puts the new one on the site pages, in both
   install scripts and their tests, the release notes template and this doc. Run the site's
   install tests (`scripts/tests/run.sh`, then `KIND=ps`) and commit both repos. Don't deploy
   the site yet.
6. **Build and sign, don't publish**: `PUBLISH=0 scripts/release.sh user`. The install zip is
   `grapheneos-17/releases/<bn>/release-husky-<bn>/husky-install-<bn>.zip`. On m3max, copy it
   and the new installer:
   `scp n5:/mnt/flash/scratch/grapheneos/grapheneos-17/releases/<bn>/release-husky-<bn>/husky-install-<bn>.zip .`
   and `scp n5:work/ee1os/site/scripts/install.sh .`
7. **Phone**: in user 0, Settings → System → Developer options → OEM unlocking on (needs a
   network connection). Then on m3max: `bash install.sh --zip husky-install-<bn>.zip`. It
   checks the zip's key against the new fingerprint, asks for `UNLOCK` (confirm on the phone
   with the volume keys; this erases everything), flashes, installs the new `avb_custom_key`
   and asks for `LOCK` to lock the bootloader again.
8. **Check**: the yellow boot notice shows the new fingerprint's first 8 characters;
   `adb shell getprop ro.boot.verifiedbootstate` = `yellow` once adb is on. Set up user 0, turn
   OEM unlocking off, rebuild B and the PINs, restore the backups. Don't test the duress PIN on
   this phone.
9. **Publish**: `DEVICE=husky scripts/publish-release.sh <bn> user` (updates channel, the
   install zip, the changes page and the entry in `updates.json`), then look at `changes/<bn>/` and
   that entry, commit and deploy the site
   (`./deploy.sh` in the site repo). OTAs work again from
   here. Record the run in `tests/results/`. Then build and publish every other model in
   `keys/` the same way (`DEVICE=<model> PUBLISH=0 scripts/release.sh user`, then
   `DEVICE=<model> scripts/publish-release.sh <bn> user`): until then that model's channel
   still offers an old-key build, and the installer refuses it.

Going back before step 7: nothing on the phone changed; move `keys/<model>` aside and the
archived ones back, and restore the old fingerprint with `git revert` of step 5's commits.
After step 7 the old key is still usable: the last old-key release (2026102911 on GitHub) and
the old installer (`git show <step 5's parent>:scripts/install.sh` in the site repo) flash the
phone back onto it, again with an erase.

No security preview releases (decided 2026-10-15, T9 U2): GrapheneOS's preview builds carry
embargoed patches we don't get, so there is nothing to publish on those channels. The Updater
fork ignores and hides the opt-in and no longer offers its screen, which makes setup skip that
step (`UpdaterSecurityPreviewActivity`, SetupWizard2). Each release publishes every channel
file the Updater can ask for (stable, beta and alpha for a user build, all the same build) and
a `-security-preview` copy of each for phones that opted in on 2026101406, the only build that
offered it. Reason: a phone asking for a missing channel file never updates, silently.

Checklist for the first session, shell first so the hour goes to what only hardware shows
(userdebug-style `adb` access is assumed for the shell steps; on a user build use the
screens). Record each result in `tests/results/` like the emulator runs.

1. Baseline: owner PIN, envB with its own PIN (`stage1.sh setup`). `getprop
   ro.boot.verifiedbootstate` = `yellow` (own AVB key, locked).
2. Weaver: wrong owner PINs one at a time, note each response and timeout
   (`cmd lock_settings verify --old 0000`), stop before a long lockout. Compare with the
   emulator (software limiter only, Stage 1 item 5).
3. Reboot PIN at the owner's and envB's prompt (`stage2.sh reboot`, `reboot-b`): BFU after
   boot, owner data intact, boot reason equal to a power-menu restart.
4. Armed escrow: `cmd recovery request-lskf com.android.shell`, unlock, `cmd recovery
   is-lskf-captured com.android.shell` = true, then the reboot PIN. After boot the owner
   must be `RUNNING_LOCKED`. Then once with a real resume-on-reboot update, to see that the
   normal path still works when the reboot PIN isn't used.
5. Duress, last: duress PIN at the keyguard; device off, next boot can't decrypt, eSIM gone.
   Reflash afterwards. Since 2026-10-30 on a second device only, not the test Pixel.
6. Stage 5 on hardware, if still in: `stage5.sh storage`.

