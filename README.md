# BigBrain skill

[![Installs](https://img.shields.io/github/downloads/dudu240315-commits/bigbrain-skill/total?label=installs)](https://github.com/dudu240315-commits/bigbrain-skill/releases)
[![License: MIT](https://img.shields.io/github/license/dudu240315-commits/bigbrain-skill)](LICENSE)

A Claude skill for tasks where a confident wrong answer is costly: hard bugs, risky code changes, data to interpret, and decisions between options. It gives Claude a five-step method instead of general advice.

## What it does

1. **Define done:** decide what observable result would prove the task is finished.
2. **Question the premise:** treat your diagnosis as a guess, reproduce the problem, and look at the raw data for duplicates, test records and mixed units before calculating.
3. **Test rival explanations:** name at least two, then run the cheapest check that tells them apart.
4. **Act, then attack the result:** make the smallest change, try inputs that could break it, and look for the same mistake elsewhere.
5. **Report:** the answer first, then the evidence, what was not checked, and related problems found.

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
