---
name: doctor
description: Use on the first run, and when the kid or parent says "doctor", "check my setup", "it won't build", "F5 does nothing", or Godot, git, GitHub, GD-Sync, or the builds act wrong. Checks the install and says who fixes each problem. Changes no file.
---

# Doctor: check the install

Change no file. Run each check, then show one ✅/❌ list.

## 1. Checks

| # | Check | Command or place | ✅ when |
|---|---|---|---|
| 1 | Godot | `godot --version` | It matches `GODOT_VERSION` in `.github/workflows/release.yml` |
| 2 | Project opens | `godot --headless --import` | No `ERROR` lines |
| 3 | Game runs | `godot --headless --quit-after 60` | No `ERROR` or `SCRIPT ERROR` lines |
| 4 | Export presets | Read `export_presets.cfg` | Has `Android`, `Windows Desktop`, `Linux`, `Web`; before first ship, `package/unique_name` is not `com.nicknamegames.mygame` and `package/name` is not `"My Game"` |
| 5 | Python (for `tools/`) | `python3 --version`, on Windows `py --version` | 3.10 or newer |
| 6 | Git name | `git config --get user.name` and `git config --get user.email` | Both set |
| 7 | GitHub remote & workflow | `git remote -v` and read `.github/workflows/release.yml` | A `github.com` `origin` URL exists, and `GAME:` in `release.yml` is not still `my-game` |
| 8 | Pipeline test | `git tag --sort=-v:refname` | `v0.0.1` or newer (optional until first `ship`) |
| 9 | Clean tree | `git status` | Say how many files changed. Not an error. |
| 10 | GD-Sync (online games, after G5) | `addons/GD-Sync/` exists, `project.godot` has `GDSync` under `[autoload]`, **and** `"res://addons/GD-Sync/plugin.cfg"` under `[editor_plugins]` | All three (skip if solo-only game) |
| 11 | GD-Sync keys (online builds) | `addons/GD-Sync/keys.cfg` exists (local only — check existence, never read it). Cloud builds use GitHub Secrets `GDSYNC_PUBLIC_KEY` and `GDSYNC_PRIVATE_KEY`. | Local file exists, or kid confirms both GitHub Secrets are set |
| 12 | Folder trusted | Safe commands (`git status`, `git add`) run with no pop-up | No pop-up for them |

Run checks 1–3 with no `timeout`, `cd`, or `&&` around them, so they need no approval.

## 2. Common causes

| ❌ | Likely cause | Who fixes | Fix |
|---|---|---|---|
| 1 `godot` not found | Godot is not on PATH | Parent | the kit guide `docs/1-setup.md` (github.com/acetousk/game-kit), part D, "Put Godot on the PATH" |
| 1 wrong version | Old Godot | Parent | Install the version from check 1 |
| 2 or 3 errors | A script error | Claude | Use the `bug` skill with the first error line |
| 4 missing preset or placeholder name | Starter files changed or not customized yet | Parent (or kid) | Copy `export_presets.cfg` from starter if broken. Before first Android ship, change `package/unique_name` to `com.<user>.<game>` and `package/name` to the game name (never change `unique_name` after first release). |
| 5 | Python is missing | Parent | python.org, and tick "Add to PATH" |
| 6 | Git has no name | Kid, with help | `git config --global user.name "…"` and `user.email "…"` (use GitHub's private noreply email) |
| 7 no remote or `GAME: my-game` | Repo not connected to GitHub yet (normal right after quick-start) | Kid + parent | Create a public repo on github.com, connect `origin`, and change `GAME: my-game` in `.github/workflows/release.yml` to the repo name (`ship` section 0). |
| 8 no tag yet | First release not pushed yet | Kid + Claude | Normal before first `ship`. Run `ship` when ready for `v0.1.0` (or tag `v0.0.1` to test the pipeline). |
| 10 missing `[autoload]` or `[editor_plugins]` | GD-Sync plugin is off (without `[editor_plugins]`, CI exports get NO keys) | Kid | Godot → **Project → Project Settings → Plugins → GD-Sync → On**. Save and commit `project.godot`. |
| 11 no keys | Online keys not added yet | Kid | Use the `online` skill |
| 12 | The folder is not trusted, so Claude Code ignores the allow list and asks for everything | Kid | Close Claude Code. Open it again in the game folder. Click **Yes, I trust this folder**. |
| GD-Sync or itch.io login loops, or robot check fails | Cloudflare Turnstile blocks test or embedded browsers | Kid | Log in with a normal desktop browser (Chrome, Firefox, Edge) |
| The release has no web page, or the Pages job fails | Pages is not set to GitHub Actions, or `github-pages` has no `v*` tag rule | Parent | `new-game` section 4, G7 steps 3–4. Then `ship` again. |
| The Android build fails (yellow/red), while Web/Windows/Linux pass | The 3 `ANDROID_*` secrets are missing or wrong (`release.yml` lets Web/PC still ship) | Parent | `new-game` section 4, G7 step 5. Then `ship` again. |
| Phone will not update an older APK in Obtainium | `package/unique_name` or the Android keystore changed | Parent | Keep the original `package/unique_name` and keystore; if lost, uninstall the old APK on the phone once, then reinstall. |
| Released builds can't host or join, Godot can | Missing `GDSYNC_*` GitHub Secrets, secrets added after the build, or GD-Sync missing from `[editor_plugins]` | Kid | Check #10 (`[editor_plugins]`), verify both secrets (`online` step 5), then `ship` again. |
| Game is not on itch.io after `ship` | `release.yml` publishes to GitHub only, not itch.io | Kid | Follow `ship` section 5 to upload the GitHub Release files (or `web` artifact zip) manually on itch.io. |
| The Android emulator shows no video (Linux only) | The x264 codec is missing | Parent | Install `x264-libs` (Fedora: RPM Fusion free) |

Builds red on GitHub? Ask the kid for the link to the failed run, or a screenshot of the red step. Read the error. Fix it only if it is in a file you may edit. Otherwise say it is a parent fix.

## 3. Report
1. The ✅/❌ list. One line each.
2. For each ❌: what it is for (one line), who fixes it, and the fix.
3. All ✅? Say "All good." Go back to what the kid asked for.
