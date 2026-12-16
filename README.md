# Free tools for Roblox developers

I build a Roblox game with AI agents. Every tool here fixed a real problem in it first, and every one has tests you can run yourself.

![Three checkers find six bugs in an AI-written shop script](demo.svg)

## Start here

**[roblox-agent-skills](../../../roblox-agent-skills)**: 39 skills that make Codex and Claude Code build Roblox games properly, and tools that check their work. 161 tests in Studio, 101 in Python.

## Check your game before players do

| Tool | What it finds | Proof |
| --- | --- | --- |
| [roblox-preflight](../../../roblox-preflight) | Exploitable remotes, save bugs, leftover test cheats | One Python file, runs in GitHub Actions |
| [place-changes](../../../place-changes) | What an agent or teammate really changed | 2 hidden changes in 45,000 parts, 4 seconds |
| [ui-fit](../../../ui-fit) | Buttons off-screen or under the jump button | Six screen sizes, no emulator |
| [lag-check](../../../lag-check) | What makes your map slow, and where | A 45,000-part town in 0.2 seconds |
| [build-lint](../../../build-lint) | Flickering walls and floors, fixed in one click | Locks finished areas so nothing moves |
| [joint-upgrade-kit](../../../joint-upgrade-kit) | Scripts the 18 February 2027 avatar change breaks | Shows the exact lines |

## Drop into your game

| Kit | What you get |
| --- | --- |
| [npc-walker](../../../npc-walker) | NPCs that don't stop at every corner |
| [npc-senses](../../../npc-senses) | Guards that notice bit by bit and hear noises |
| [ragdoll-kit](../../../ragdoll-kit) | Ragdolls for new and old avatar joints, R15 and R6 |
| [road-drive](../../../road-drive) | Cars that follow your roads smoothly |
| [placement-kit](../../../placement-kit) | Grid building that cheaters can't break |
| [round-keeper](../../../round-keeper) | Rounds that never get stuck |
| [global-board](../../../global-board) | Leaderboards without request warnings, any size of number |
| [loot-budget](../../../loot-budget) | Loot you can balance before players see it |
| [sfx-prep](../../../sfx-prep) | Sounds trimmed, split, looped and levelled |

Everything is free and MIT licensed. Found a bug, or is something unclear? Open an issue on that project. I read all of them.
