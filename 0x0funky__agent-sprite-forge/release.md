tag: v1.0.1
name: v1.0.1 — The pink that would not go away
published_at: 2026-12-25T14:20:53Z
prerelease: False

A small fix release. If a finished sprite ever kept a pink background, update.

### Fixed

- **The pink that would not go away.** Some image models, asked for a figure on flat #FF00FF, paint a darker or redder pink. The Forge then left that ground standing behind the finished sprite, or took it out together with the pink parts of the figure. Now the ground goes and the figure keeps its own reds and pinks. Of 42 real sheets that had kept their whole ground with the version of July, 40 now come out clean; the other two have white lines between the cells and a painted shadow, and need a new picture.
- It works for sprite sheets, single images, pixel finish, master stills, prop packs, platform strips, terrain overlays, and the things and effects of a stage.

### Added

- `process` tells the agent when a ground was painted in the wrong pink, and when it could not take a ground out (for example because of white lines between the cells).

Pictures that came out right before come out the same. None of 1,879 pictures that Codex painted on a pink ground is touched by the change, and 150 of them, cut out in three ways each, gave the same bytes as with v1.0.0.

### Update

- **Claude Code (plugin):** `claude plugin marketplace update agent-sprite-forge`, then `claude plugin update agent-sprite-forge@agent-sprite-forge`
- **Codex, Grok, Antigravity CLI:** `git pull` in your clone, then `python tools/install_skills.py --apply --host codex` (or `grok`, `agents`)

Everything new in 1.0, with the film: [v1.0.0](https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.0.0). Full list: [CHANGELOG](https://github.com/0x0funky/agent-sprite-forge/blob/main/CHANGELOG.md).
