# BigBrain skill

[![Installs](https://img.shields.io/github/downloads/dudu240315-commits/bigbrain-skill/total?label=installs)](https://github.com/dudu240315-commits/bigbrain-skill/releases)

A reasoning and problem-solving skill for Claude.

## Install

Download [bigbrain-skill.zip](https://github.com/dudu240315-commits/bigbrain-skill/releases/latest/download/bigbrain-skill.zip) and unzip it into your Claude skills folder (`~/.claude/skills`).

macOS / Linux:

```sh
curl -L https://github.com/dudu240315-commits/bigbrain-skill/releases/latest/download/bigbrain-skill.zip -o /tmp/bigbrain-skill.zip && unzip -o /tmp/bigbrain-skill.zip -d ~/.claude/skills
```

Windows (PowerShell):

```powershell
iwr https://github.com/dudu240315-commits/bigbrain-skill/releases/latest/download/bigbrain-skill.zip -OutFile $env:TEMP\bigbrain-skill.zip; Expand-Archive $env:TEMP\bigbrain-skill.zip $HOME\.claude\skills -Force
```

The badge counts downloads of the release zip. A `git clone` is not counted.
