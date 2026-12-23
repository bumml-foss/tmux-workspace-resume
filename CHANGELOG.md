# Changelog

## Unreleased

- Added a resumer for Google Antigravity CLI (`60-agy`): detects live conversations via open
  `~/.gemini/antigravity-cli/presence/<uuid>.lock` / `conversations/<uuid>.db*` files (falling
  back to `--conversation <id>`, `history.jsonl`, or the original command line) and relaunches
  with `agy --conversation <id>`.
- Moved project agent instructions from `CLAUDE.md` to `.agents/rules/project.md` with `AGENTS.md`
  and `GEMINI.md` symlinks so all CLI coding agents share one tool-agnostic harness.
- `make audit` accepts outside contributors: author, committer and trailer lines such as
  `Signed-off-by:` are no longer checked, GitHub noreply addresses are allowed, and it reads the
  history of HEAD instead of every local branch. It checks the content (files and commit
  messages) for secrets, e-mail addresses, home paths and private hosts, the same for everyone.
- Snapshot names come from a single clock reading instead of `date`: the Rust coreutils `date` of
  Ubuntu 26.04 can pair the milliseconds with the previous second, so names did not always sort by
  age (and `test-auto-restore.sh` failed intermittently). This needs bash 5.0, so the package now
  depends on `bash (>= 5.0)`.
- `enable` and `status` accept a degraded systemd user manager (one failed unit anywhere); they used
  to report "no systemd user session" and skip the timer.

## 0.2.0 — 2026-10-09

- Renamed from ai-revive to tmux-workspace-resume: the command (and `byobu-tmux-workspace-resume`),
  the Debian package, man pages, systemd units, the config, state and runtime directories, the
  `.tmux.conf` marker block and the log prefix. Environment variables use the prefix `TWR_`
  (resumers read `$TWR_PANE_PID`, `$TWR_CWD`, ...). There is no automatic migration: run the old
  `ai-revive disable`, move `~/.config/ai-revive` and `~/.local/state/ai-revive` to the new name,
  then run `tmux-workspace-resume enable`.
- The README covers install and use only; development notes moved to `CONTRIBUTING.md`.

## 0.1.0 — 2026-09-14

Initial release.

- `save` / `restore` of tmux sessions, windows, panes, names, layouts and directories, with
  one session per byobu session group and idempotent restores. Layouts are rescaled
  proportionally to the window size at restore time (tmux itself does not scale them).
- Resumers: Claude Code by session id (via `~/.claude/sessions`), OpenAI Codex CLI, Gemini CLI
  and GitHub Copilot CLI by the session file their process holds open, the session id on their
  command line (how a restore relaunches them) or the session file created after they started
  (written from the published formats, tested against fakes), ssh by command line, whitelist.
- Auto-save through tmux hooks (debounced) and a systemd user timer; best-effort shutdown save;
  `tmux-workspace-resume reboot` / `shutdown` for an exact snapshot.
- Auto-restore at server start (`AUTO_RESTORE=reboot|always|never`), once per server. A
  snapshot from a previous boot is protected from being overwritten until a restore ran.
- `enable` / `disable` for byobu (`$BYOBU_CONFIG_DIR/.tmux.conf`) and plain tmux; TPM entry point.
- Works without a UTF-8 locale (bare systemd units, containers): tmux is always called with `-u`.
- Debian packaging, man pages, test-suite on private tmux servers.
