# Game Kit

Make your own video game with Claude, from the first idea to a game your friends play on the web, on Android, and on Windows or Linux.

The kit is made for a 16-year-old with no coding background. **You** make every choice. Claude writes the code, and it builds only what you understand: it shows a plan, asks you 1–3 questions, and gives hints, never the answers.

- **Engine:** [Godot 4.7.2](https://godotengine.org) (free)
- **AI helper:** Claude Code
- **Builds and hosting:** GitHub (free): web, Android, Windows, Linux
- **Online:** GD-Sync rooms with a 4-digit code, up to 4 players (free)

## See it work (90 seconds)

![A kid, played by a second AI, and Claude turn an island game into a lunchroom food fight. The video plays on its own and repeats.](docs/media/stormring-kid-and-claude.webp)

With sound: [download the video with narration (MP4, 7 MB)](docs/media/stormring-kid-and-claude.mp4)

A real test run of the kit. The kid asks for a change to the example game Stormring: "no guns, a food fight in a giant school lunchroom". You see:
1. The kid says the idea. Claude splits it into small steps.
2. Claude asks questions about the plan. A wrong answer gets a hint, not the answer.
3. Nothing changes until the kid says yes. Then Claude builds one step, and the kid plays it.
4. Claude reads its own test run and finds a bug (the bots splat you in 2 seconds).
5. The finished Lunchroom Food Fight. The maintainer finished it later with the same kit.

In this test, a second AI (Claude Haiku) plays the kid. The game's own Claude does all the work, the same way as for a real kid.

## Try it yourself

On your desktop computer, open an empty folder (not in OneDrive) in **Claude Code** or **ChatGPT Codex**. Paste this prompt. It checks what is already installed, installs only what is missing, sets everything up, and starts a new game with you from scratch.

```text
Set up everything needed for the Game Kit in this folder and get a new game ready with me. I am new to this. Explain each step in one short sentence. Check what is already installed or set up first, skip anything that already works, and ask me before you install anything.

1. Check my operating system.
2. Check if "godot --version" reports 4.7.2. If not, install Godot 4.7.2 (standard, not .NET) from godotengine.org or its official GitHub releases and put "godot" on my PATH.
3. Check git, Python 3 (3.10+ with Pillow), and GitHub CLI ("gh"). Install any that are missing.
4. If git has no user.name or user.email yet, ask me for my nickname and GitHub private email and set them.
5. Check "gh auth status". If I am not signed in, run "gh auth login --web" so I can sign in with GitHub (using my Bitwarden vault). Never ask me for a password or key in chat.
6. If AGENTS.md is not in this folder yet, download https://github.com/acetousk/game-kit, copy everything inside starter/ (including hidden files like .claude, .github, and .gitignore) into this folder, and delete the download.
7. Run "git init" if this is not a git repo yet, then run "godot --headless --import" and "godot --headless --quit-after 60" to check the project.
8. Tell me to open this folder in Godot 4.7.2, turn on Editor -> Editor Settings -> Text Editor -> Behavior -> Auto Reload Scripts on External Change, and press F5 once to see "Setup works!".
9. Read AGENTS.md and follow its rules from now on. If you cannot load the skills in .claude/skills by name, read each SKILL.md file yourself when a rule says to use it.
10. Do the "First run" in AGENTS.md, then guide me through making my first playable game (G1 to G7). When it is time to ship, run "python3 tools/setup_release.py" (or "py" on Windows) to set up GitHub, Pages, Android signing, GD-Sync secrets, and optional itch.io automatically.
```

How to use it, in 5 short sections: [docs/quick-start.md](docs/quick-start.md).

## Start here

| Who | Read |
|---|---|
| **Anyone, first try** | [docs/quick-start.md](docs/quick-start.md): get an AI helper, paste the prompt, and the words to say. 5 short sections. |
| **Parent** | [PARENTS.md](PARENTS.md): what your kid does and learns, safety, cost, and your 10 minutes a week. No tech needed. |
| **Setup adult + kid** | [docs/1-setup.md](docs/1-setup.md): the one-time setup (about 4 hours). For an adult who is comfortable with computers. |
| **Kid** | [docs/2-godot-basics.md](docs/2-godot-basics.md): what Godot is, how a game is built, and how to use the editor |
| **Kid** | [docs/3-make-the-game.md](docs/3-make-the-game.md): how you work with Claude, then your first game |
| **Kid** | [docs/4-make-it-better.md](docs/4-make-it-better.md): tune the feel, new ideas, art and sound |
| **Kid** | [docs/5-ship-and-play.md](docs/5-ship-and-play.md): release a version, the 4 platforms, online rooms |
| **Kid** | [docs/6-friends-and-feedback.md](docs/6-friends-and-feedback.md): bug reports and ideas from friends, and the docs for your players |
| **Kid** | [docs/7-when-stuck.md](docs/7-when-stuck.md): common problems and what to do |

## Keep your chats out of AI training

Claude Pro is on an adult's account. If its training setting is on, Anthropic may use its chats and Claude Code sessions to train new AI models. Make sure that it is off before the first session:

1. Sign in at claude.ai with the account Claude Code uses.
2. Open [claude.ai/settings/data-privacy-controls](https://claude.ai/settings/data-privacy-controls) (your name → **Settings** → **Privacy**).
3. Turn off the switch that lets Anthropic use your chats to improve its AI models.

With the switch off:
- New chats are not used for training.
- Anthropic keeps them for 30 days, not 5 years.

The switch covers Claude Code too. The kit does the rest: [starter/.claude/settings.json](starter/.claude/settings.json) turns off `/feedback`, `/bug`, `/share`, and the session survey. Those would send the chat and code to Anthropic, kept for 5 years.

More: [Claude Code data usage](https://code.claude.com/docs/en/data-usage) and [how to change the setting](https://privacy.claude.com/en/articles/12109829-how-do-i-change-my-model-improvement-privacy-settings).

## What is in this repo

```
game-kit/
├── README.md       This page
├── PARENTS.md      For parents (no tech needed)
├── docs/           The guides, in order
├── starter/        The files for a new game repo: Claude's rules and skills, the build pipeline, an empty Godot project
└── examples/       Two games made with this kit
```

- **[starter/](starter/)**: copy everything in it into your new game repo ([docs/1-setup.md](docs/1-setup.md), part C). Then open the folder in Claude Code and say `What do we do first?`. The list of what to say to Claude is in [starter/SKILLS.md](starter/SKILLS.md).
- **[examples/](examples/)**: [Stormring](https://github.com/acetousk/stormring) (3D, online food fight) and [Lantern Deep](https://github.com/acetousk/lantern-deep) (2D, turn-based cave crawler).

## The rules Claude follows

1. You say what you want. Claude says if it is possible, and how it works.
2. Claude shows a plan and asks you 1–3 questions. Wrong? A hint, never the answer. After 3 hints, you ask Claude a question.
3. Nothing changes until you get them right and say yes.
4. Claude does one small step. You press F5 and play.
5. Nothing ships until you can explain what is new.

Claude cannot change these rules, ask for passwords or keys, make you type commands, add chat, or copy another game.

## Report a bug or contribute to Game Kit

Found a problem in the kit or want to improve a guide or skill?
- **File an issue:** open [github.com/acetousk/game-kit/issues/new](https://github.com/acetousk/game-kit/issues/new) (or tell your AI helper **"open an issue on acetousk/game-kit"**).
- **Send a Pull Request (PR):** fork this repo, make your change on a branch, test it, and open a PR to `master` (or tell your AI helper **"make a PR"** — see [docs/6-friends-and-feedback.md](docs/6-friends-and-feedback.md)). Never include personal info, passwords, or keys.
