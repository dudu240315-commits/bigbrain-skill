# BigBrain skill

[![Installs](https://img.shields.io/github/downloads/dudu240315-commits/bigbrain-skill/total?label=installs)](https://github.com/dudu240315-commits/bigbrain-skill/releases)
[![License: MIT](https://img.shields.io/github/license/dudu240315-commits/bigbrain-skill)](LICENSE)

A Claude skill for careful reasoning on hard tasks. It makes Claude understand the real goal, check its assumptions, verify instead of guessing, make the smallest safe change, and check its answer before replying.

Claude loads it on its own for complex problems, debugging, research, coding, planning, troubleshooting and other multi-step work.

## What it does

- **Core behavior:** break big tasks into steps, never invent facts, commands, APIs or results, and inspect existing code before changing it.
- **Coding:** find the root cause, keep working code working, and make targeted changes instead of rewrites.
- **Debugging:** reproduce the problem, test the likeliest causes first, apply the smallest fix, and confirm it worked.
- **Research:** separate verified facts from assumptions, prefer primary sources, and check dates.
- **Final check:** before answering, Claude checks that it answered the actual request and made no unsupported assumptions.

The full instructions are in [SKILL.md](SKILL.md).

## Install

### Claude Code

Download [bigbrain-skill.zip](https://github.com/dudu240315-commits/bigbrain-skill/releases/latest/download/bigbrain-skill.zip) and unzip it into your Claude skills folder (`~/.claude/skills`).

macOS / Linux:

```sh
curl -L https://github.com/dudu240315-commits/bigbrain-skill/releases/latest/download/bigbrain-skill.zip -o /tmp/bigbrain-skill.zip && unzip -o /tmp/bigbrain-skill.zip -d ~/.claude/skills
```

Windows (PowerShell):

```powershell
iwr https://github.com/dudu240315-commits/bigbrain-skill/releases/latest/download/bigbrain-skill.zip -OutFile $env:TEMP\bigbrain-skill.zip; Expand-Archive $env:TEMP\bigbrain-skill.zip $HOME\.claude\skills -Force
```

To update, run the same command again. It replaces the old version.

### claude.ai

Download [bigbrain-skill.zip](https://github.com/dudu240315-commits/bigbrain-skill/releases/latest/download/bigbrain-skill.zip) and upload it as a custom skill, without unzipping it. See [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) for where the upload button is on your plan. Code execution must be turned on.

## Install count

The installs badge counts downloads of the release zip. A `git clone` is not counted.

## License

[MIT](LICENSE)
