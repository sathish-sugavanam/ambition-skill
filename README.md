# Ambition

A skill that makes an AI agent aim higher before it starts working. It runs in Claude, Codex and OpenCode.

Ask an agent for a home page and you get a home page. AI made that fast, so the interesting question is what to do with the time you saved. This skill spends it in three ways:

| | What it asks | What changes |
|---|---|---|
| **Height** | What is this really for? | The work serves the goal behind the goal |
| **Range** | Who else should be in the room? | Ideas and tools arrive from unrelated fields, plus someone who wants it to fail |
| **Depth** | What would an expert insist on, in the part that matters most? | Original sources, real techniques, and evidence that isn't the agent's word |

Two tests keep it honest. An idea is **too safe** if nobody would mention it to anyone, and **too clever** if you can't say in one sentence why it is there.

## What it looks like

On a substantial task, the agent opens with a short brief you can correct:

> **Real goal:** one sentence
> **Crew:** each role and what it changes
> **Going deep on:** the slice, its source and the craft
> **Proof:** the evidence

For creative or hard-to-reverse work it offers two or three directions first. Trivial requests skip all of this.

## Install

Clone the repository, then follow the steps for your tool.

```sh
git clone https://github.com/sathish-sugavanam/ambition-skill.git
cd ambition-skill
```

### Claude Code

```sh
mkdir -p ~/.claude/skills
cp -R skills/ambition ~/.claude/skills/
```

Or install it as a plugin, with no clone needed:

```
/plugin marketplace add sathish-sugavanam/ambition-skill
/plugin install ambition@ambition-skill
```

Run it yourself with `/ambition` (or `/ambition:ambition` for the plugin).

### Claude apps

Zip the skill, then upload the file in the Skills section of Claude's settings.

```sh
(cd skills && zip -r ../ambition.zip ambition)
```

### Codex

```sh
mkdir -p ~/.agents/skills
cp -R skills/ambition ~/.agents/skills/
```

Run it yourself with `$ambition`, or pick it from `/skills`.

### OpenCode

```sh
mkdir -p ~/.config/opencode/skills
cp -R skills/ambition ~/.config/opencode/skills/
```

Run it yourself with `@ambition`.

OpenCode also reads `~/.agents/skills` and `~/.claude/skills`, so skip this if you already installed the skill for Codex or Claude Code.

### One project only

Copy `skills/ambition` into the project instead: `.claude/skills/` for Claude Code, `.agents/skills/` for Codex, or `.opencode/skills/` for OpenCode.

## Use it on every task

An installed skill runs when the agent decides it fits. To make that much more likely, add the short rule in [always-on-rule.md](always-on-rule.md) to your global instructions. These commands append to the file and create it if it doesn't exist.

| Tool | Command |
|---|---|
| Claude Code | `(echo; cat always-on-rule.md) >> ~/.claude/CLAUDE.md` |
| Codex | `(echo; cat always-on-rule.md) >> ~/.codex/AGENTS.md` |
| OpenCode | `(echo; cat always-on-rule.md) >> ~/.config/opencode/AGENTS.md` |
| Claude apps | Paste it into your personal preferences |

Two things to know:

- OpenCode uses `~/.claude/CLAUDE.md` when it has no global `AGENTS.md`. If that is your setup, add the rule there instead, because creating `AGENTS.md` stops OpenCode from reading it.
- Codex ignores `~/.codex/AGENTS.md` if `~/.codex/AGENTS.override.md` exists. Add the rule to the override file in that case.

## Update and uninstall

To update, run `git pull` and repeat the copy step. To uninstall, delete the `ambition` folder from the place you copied it to, and remove the rule from your global instructions. For the plugin, run `/plugin uninstall ambition@ambition-skill`.

## Files

```
skills/ambition/SKILL.md   the skill
always-on-rule.md          the optional global rule
.claude-plugin/            lets Claude Code install it as a plugin
LICENSE                    MIT
```

## Credits

The ideas come from Felix Rieseberg's essay [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) (13 October 2026), which describes speed, altitude, depth and range. This skill is an independent interpretation, and is not affiliated with or endorsed by the author.

Created by [Sathish Sugavanam](https://github.com/sathish-sugavanam), and written with [Claude Code](https://claude.com/claude-code).

## License

[MIT](LICENSE). The license covers this skill, not the essay it is based on.
