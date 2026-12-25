# BigBrain skill

[![Installs](https://img.shields.io/github/downloads/dudu240315-commits/bigbrain-skill/total?label=installs)](https://github.com/dudu240315-commits/bigbrain-skill/releases)
[![License: MIT](https://img.shields.io/github/license/dudu240315-commits/bigbrain-skill)](LICENSE)

A Claude skill for tasks where a confident wrong answer is costly: hard bugs, risky code changes, data to interpret, and decisions between options. Claude has to write four short working notes before it may finish. The notes stay out of the reply.

## What it does

1. **The request:** open the files around the task, then list what is asked, the limits, the project's own rules, and your claims about the cause, which stay unconfirmed until checked.
2. **The starting state:** run the code or look at the raw data before changing or calculating anything.
3. **The counterexample:** try to break the result with a case it has not already passed.
4. **The evidence:** match every line of the first note to an output, file line or source. Anything a file or command can settle is checked, not just mentioned.

Small, fully specified requests skip the notes.

The full instructions are in [SKILL.md](SKILL.md).

## Test results

Tasks solved on a held-out set of 7 (code changes, a bug, data questions, decisions from documents) that was not used to write the skill:

| Model | No skill | Previous version | This version |
|---|---|---|---|
| Haiku 5.5 | 17/35 | 20/35 | **30/35** |
| Sonnet 5.5 | 12/14 | 14/14 | 14/14 |
| Opus 5.5 | 13/14 | 14/14 | 14/14 |

The gain is clear on the smaller model. Sonnet and Opus solve most of these tasks without help, so the set is too easy to show a difference there. Runs take longer: 37 seconds on average instead of 20 on Haiku.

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

Claude loads the skill on its own when you give it a task on your files or data, or a question you will act on. In a clean Claude Code setup it loaded in 71 of 78 runs of such requests, and in 0 of 60 runs of small talk, translations and quick questions. If you have many other skills or plugins, it may load less often.

To be sure it is used, invoke it by name:

- **Claude Code:** type `/bigbrain-skill` followed by your request.
- **claude.ai:** begin your message with "Use the bigbrain-skill skill".

## Install count

The installs badge counts downloads of the release zip. A `git clone` is not counted.

## License

[MIT](LICENSE)
