---
name: ship
description: Use when the kid says "ship", "release", "publish", "put it online", "update my phone", "Android build", "itch.io", or a card or fix ends with "ship it". Checks repo/build readiness, commits, tags, and pushes a release, checks the 4 GitHub builds, and gives optional itch.io upload steps.
---

# Ship: release a version

You do every git step. The kid only says "go" and clicks **Allow** on each pop-up. Never ask the kid to type a command.

## 0. First-ship preflight (check once before tagging)
Check these before the first release (or if the last release had missing platforms). You cannot edit `.github/workflows/release.yml` or `export_presets.cfg`, so guide the user one step at a time if anything is missing:

1. **GitHub remote:** Run `git remote -v`. No `origin` pointing to `github.com`? Stop and walk the user through:
   - Sign in to github.com → **+** → **New repository** → pick the game name → **Public** → **Create repository** (empty, no README).
   - Paste the new repo URL here; connect `origin` (`git remote add origin <url>`) or let GitHub Desktop publish it.
2. **Locked starter placeholders:** Read `.github/workflows/release.yml` and `export_presets.cfg`:
   - If `GAME: my-game` is still in `release.yml`, tell the user (or parent) to change `my-game` to the GitHub repo name.
   - If `package/unique_name="com.nicknamegames.mygame"` or `package/name="My Game"` is still in `export_presets.cfg`, tell the user (or parent) to change them to `com.<github-username>.<game>` and the game's title. **Warn once:** never change `package/unique_name` after the first Android release.
3. **GitHub Pages (for Web):** If no `v*` tag exists yet, ask: "Has GitHub Pages been set to **GitHub Actions** with the `v*` tag rule?" Not yet → give `new-game` section 4, G7 steps 3–4.
4. **Android signing (for phone APK):** Ask if the 3 `ANDROID_*` GitHub Secrets (`ANDROID_KEYSTORE_B64`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`) are set.
   - **Not set yet?** Tell the user plainly: **Web, Windows, and Linux will still build and release without Android signing** (`release.yml` skips Android softly). To get the Android APK now, do `new-game` section 4, G7 step 5 first; otherwise ship Web/PC now and add Android later.
5. **GD-Sync (online games only):** If `addons/GD-Sync/` exists, check `project.godot` has `"res://addons/GD-Sync/plugin.cfg"` under `[editor_plugins]` (required so CI embeds keys). If the kid has not added `GDSYNC_PUBLIC_KEY` and `GDSYNC_PRIVATE_KEY` in GitHub Secrets yet, say: "Online rooms work only in Godot until we do the `online` steps."

## 1. Ready?
1. `git status`. Nothing changed and no new commits since the last tag? Say "Nothing new to ship." Stop.
2. Run the checks: `godot --headless --import`, then `godot --headless --quit-after 60`. Errors → use `bug`. Stop.
3. Tests in `tools/` (for example `python3 tools/net_test.py`)? Run them yourself. They fail → run the same test on the last released tag (`git worktree add .godot/last <tag>`, then `git worktree remove --force .godot/last`).
   - It passes there → the new change broke it. Use `bug`. Stop.
   - It fails there too → this computer blocks the test, not the change. Tell the kid in 1 line, in game words. Use the kid's own 2-window play test instead, and go on.
4. A step the kid has not played yet? Ask for one ▶ Play round first.
4b. Docs match? Each `Added:` line that changes controls or rules is in `README.md`. Each `Fixed:` line that players may meet is in `FAQ.md`. Missing → do `feature` step 5.3 or `bug` step 5 first.
5. **Quiz: does the kid know what ships?** Read `CHANGELOG.md` since the last tag. Do not read the list to the kid. Ask, one at a time:
   - "What is new in this version? Say it in your own words."
   - "Pick one change. How does it work?"
   - "Who will get it, and where?" (web, phone, PC)
   Wrong or unsure → a hint as in `game-plan` 3.4, never the answer. After 3 hints, do step 4 of `game-plan` 3.4: the kid asks you a question. Do not ship a change the kid cannot explain.

## 2. Pick the version
Read `git tag --sort=-v:refname`. Ask the kid: "Is this only fixes, or something new?" Their answer picks the number:
- Only fixes → the patch goes up: `v1.2.0` → `v1.2.1`
- New features → the minor goes up: `v1.2.1` → `v1.3.0`
- The first playable → `v0.1.0`, or the next free minor if older tags exist.

In `CHANGELOG.md`, change "not released yet" to the version and today's date.

## 3. Tell the kid, then go
Say, in 3 lines:
> Ready to ship **v1.2.1**: <the 1–3 changes>.
> I'll save it (commit), name it (tag), and send it to GitHub (push). Claude Code shows a pop-up for the name and the send. Click **Allow** each time.
> Say **go**.

After `go`:
1. `git add` the changed files by name. Never `git add -A`. Never add secrets (`keys.cfg`, `*.keystore`).
2. `git commit -m "v1.2.1: <one line>"`. Lines in this version with `(#N)`? Add one more `-m "Fixes #N"` for each, so GitHub closes those issues. Nothing left to commit (save points have it all)? Use `git commit --allow-empty` with the same messages.
3. `git tag v1.2.1 -m "v1.2.1"` (exactly this form, so the pop-up matches)
4. `git push`, then `git push origin v1.2.1`

A command was denied? Do not try another form of it. Say once: "That pop-up needs a click on **Allow**. Say go when you're ready." Do not retry until the kid answers. Never ask the kid to do the git steps by hand, or a parent to change a setting. Never ask for Allow on a command that is not in this list.

## 4. After the push: the 4 platforms
One push of a `v*` tag builds all 4 platforms on GitHub (`.github/workflows/release.yml`), in about 10 minutes:

| Platform | Where the kid gets it | File on the Releases page | How to play |
|---|---|---|---|
| Web | GitHub Pages: `https://<user>.github.io/<repo>/` (the link in `README.md`) | none (the web page) | Open the link. Press Ctrl+Shift+R the first time after a new version. |
| Android | Obtainium, from the Releases page | `<game>-<version>.apk` | Obtainium → tap update. First time: add the repo URL in Obtainium. |
| Windows | The Releases page | `<game>-<version>-windows.zip` | Unzip, then double-click the `.exe`. Windows warns once: More info → Run anyway. |
| Linux | The Releases page | `<game>-<version>-linux-x86_64.tar.gz` | Extract, then double-click the `.x86_64` file (or right-click → Run as a program). |

macOS and iPhone are not supported: they need a paid Apple account.

Use plain words. Say what each new word means the first time: a **tag** is the version name; **Obtainium** is the phone app that updates the game; **Ctrl+Shift+R** makes the browser load the new version.

An online game with no GitHub secrets yet (the kid has not done the `online` skill)? Add: "Online rooms work only in Godot until we do the `online` steps."

Say:
> Sent! GitHub builds it now, about 10 minutes.
> Then play it: web — `<the Pages link>` (press Ctrl+Shift+R once). Phone — Obtainium, tap update. PC — `<the Releases page link>`: Windows zip or Linux file.
> Tell me what you see.

Check that all 4 built: the Releases page for the new version has 3 files (apk, windows zip, linux tar.gz), and the web page shows the new version. If Android signing secrets are not added yet, the Release has 2 files (windows zip, linux tar.gz) and the Android job shows yellow/red while Web, Windows, and Linux succeed. One is missing, a build is red, or the game did not change? Use `doctor`.

## 5. Optional: publish to itch.io (manual)
`.github/workflows/release.yml` publishes to **GitHub Pages** and **GitHub Releases** only. It does **not** upload to itch.io automatically. When the kid asks to put the game on itch.io, wait for a green GitHub release, then guide them one step at a time in a **normal desktop browser** (Cloudflare blocks test/embedded browsers):

1. Open `https://itch.io/game/new` and sign in (login is saved in Bitwarden).
2. Enter the game title, set Classification to **Games**, and pick one option:
   - **Option A — Easiest (downloads + web link):** set Kind of project to **Downloadable**. Download `<game>-<version>-windows.zip`, `<game>-<version>-linux-x86_64.tar.gz`, and `<game>-<version>.apk` from GitHub Releases and upload them. Paste your GitHub Pages play link (`https://<user>.github.io/<repo>/`) in the description.
   - **Option B — Playable inside itch.io (HTML5):** set Kind of project to **HTML**. In GitHub Actions, open the green **Release** run, download the `web` artifact (a `.zip` containing `index.html`), upload it, and tick **This file will be played in the browser**. Leave **SharedArrayBuffer support** **OFF** (`export_presets.cfg` uses `variant/thread_support=false`). You can also upload the Windows, Linux, and Android files on the same page.
3. Click **Save & view page** and play-test it.
4. Change Visibility from **Draft** to **Public** when ready.

Only re-upload to itch.io on big milestones (`v0.1.0`, `v1.0.0`). GitHub Pages and Obtainium update automatically on every `ship`.
