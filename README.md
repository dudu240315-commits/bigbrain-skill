# BigBrain skill

[![Installs](https://img.shields.io/github/downloads/dudu240315-commits/bigbrain-skill/total?label=installs)](https://github.com/dudu240315-commits/bigbrain-skill/releases)
[![License: MIT](https://img.shields.io/github/license/dudu240315-commits/bigbrain-skill)](LICENSE)

A Claude skill for careful reasoning on hard tasks. It makes Claude understand the real goal, check its assumptions, verify instead of guessing, make the smallest safe change, and check its answer before replying.

Claude loads it on its own for debugging, code changes, reviews, research, plans and other multi-step work.

## What it does

- **Core behavior:** scale the effort to the task, separate facts from assumptions, and never invent facts, commands, APIs or results. Something counts as verified only if Claude ran it, read it, tested it or found it in a reliable source.
- **Coding:** read the code and its callers first, fix the root cause once, make the smallest change in the project's own style, and run the project's tests and checks.
- **Debugging:** reproduce the problem, test the likeliest cause first, apply the smallest fix, and run the reproduction again. If a fix fails, find the wrong assumption instead of stacking guesses.
- **Research:** prefer primary sources, check dates, say when sources disagree, and give sources.
- **Reporting results:** lead with the answer, and say plainly what was verified and what was not.
- **Final check:** before answering, Claude checks that it answered the actual request and relied on no unchecked assumption.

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

## Usage

Start the task by invoking the skill by name:

- **Claude Code:** type `/bigbrain-skill` followed by your request.
- **claude.ai:** begin your message with "Use the bigbrain-skill skill".

Claude rarely loads this skill on its own. Careful reasoning is close to its default behavior, so it usually goes straight to work, especially when many other skills and plugins are installed. Invoking it by name makes sure the rules apply.

## Install count

The installs badge counts downloads of the release zip. A `git clone` is not counted.

## License

[MIT](LICENSE)
