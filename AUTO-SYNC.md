# Future auto-sync design — Volvo Connect Full vs upstreams

Our repo (caiyangbiao/VolvoConnectfull) is a merged derivative, not a clean fork:
Lysview shell/dashboard/QML + nis057489 CarPlay Core (vendored) + our US/WEX/EN-中文/
day-night/car-status layer. So "Sync fork" button won't work; use scheduled PRs.

## Recommended setup
1. Vendor pins: record upstream commits we merged in `UPSTREAM.lock`
   (lysview=<sha>, carplay-core=<sha>) at repo root. Every sync PR updates it.
2. GitHub Actions, weekly + manual dispatch (workflow in .github/workflows/upstream-sync.yml):
   - checkout ours; add remotes lysview + nis (public, no token needed to fetch)
   - fetch; if upstream HEAD == lock, exit "up to date"
   - create branch sync/<date>; attempt merge of lysview main into a subtree-safe way:
     preferred: `git merge -s subtree` is fragile here; instead cherry-pick / patch
     only paths we track (qml/ dashboard files, view/ non-carplay, web/, auto/)
     and replace carplay-core/ wholesale from nis submodule pin, then re-apply
     our core patches (carplay_resize_to etc. kept as patch files in patches/)
   - build package in CI (python + ziglang + pillow) as a check; upload VBF artifact
   - open a PR with upstream commit list + diffstat; NEVER auto-merge to main,
     never auto-release: conflicts and behavior changes (e.g. Lysview removing DIM)
     need human review + in-car test.
3. Release step stays manual: merge PR -> bump version -> push repo + publish release
   (existing github_repo.py flow / release workflow on tag v*).
4. Watchers: GitHub "Watch > Releases" on all three upstreams (incl. klusekP/SensusCarPlay-Source for Volvo Connect S; every release builds Full + S) + the weekly job covers
   silent commits (neither upstream uses GitHub Releases consistently; nis ships
   via SPAppstore-Repo, Lysview tags v2.1.0).

## What automates vs manual
Automated: detection, branch, mechanical merge of untouched files, core replacement,
build check, PR with changelog draft.
Manual: conflict resolution in files we modified (qml/Fuel, Online, Car, main,
Theme, view/shell.cpp, online.c allowlist), rejecting upstream removals that break
our features, version bump, in-car test, release.

## Secrets/permissions
- Fetching public upstreams: none.
- Opening PRs from Actions: built-in GITHUB_TOKEN with pull-requests: write.
- No PAT needed unless pushing to another repo / triggering cross-repo workflows.
  (Existing fine-grained PAT stays for Muse's direct push/release flow.)

## One-time restructure to make sync clean (optional, recommended)
- Keep our changes as a small, listed patch set (patches/*.patch + OUR-CHANGES.md)
  so sync = fresh upstream + reapply patches; conflicts surface in one place.
- Move carplay-core to a real git submodule pointing at nis057489/Sensus-CarPlay-Core,
  with our core tweaks as patches; then sync = submodule bump PR (Dependabot can
  even propose it: package-ecosystem: gitsubmodule).
