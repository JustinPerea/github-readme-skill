<div align="center">

<img src="docs/assets/github-readme-skill-banner.svg" alt="GitHub README Skill banner" width="900">

# GitHub README Skill

**A Claude-authored skill that turns repository context into a README people understand in seconds.**

[Live Page](https://justinperea.github.io/github-readme-skill/) | [Skill Source](SKILL.md) | [Repository](https://github.com/JustinPerea/github-readme-skill)

</div>

<div align="center">

![Runtime](https://img.shields.io/badge/runtime-Claude%20Skill-041c1c?style=flat-square&labelColor=0c5f55)
![Codex Ready](https://img.shields.io/badge/codex-ready-4ade80?style=flat-square&labelColor=041c1c)
![Focus](https://img.shields.io/badge/focus-README.md-ffbd38?style=flat-square&labelColor=041c1c)

</div>

## What It Does

The GitHub README Skill helps an agent create or improve a repository README by treating the README as the project's front door. It looks for the real project shape first, then writes a page with fast clarity, visual proof, a quick on-ramp, and credible supporting details.

This standalone repo is the public GitHub Pages version of the Claude skill. It gives the skill a concrete page that can be shared, previewed, and used as the example artifact in the Hermes showcase video.

## How It Works

```mermaid
flowchart LR
  A[User asks for README help] --> B[Inspect repository]
  B --> C[Detect design system]
  C --> D[Find visual proof]
  D --> E[Write README.md]
  E --> F[Verify commands, links, assets, and claims]
```

## Skill Logic

| Step | What the skill checks | README outcome |
| --- | --- | --- |
| Understand | Package files, source layout, docs, examples, tests, license | A clear one-sentence project promise |
| Detect design | CSS tokens, logos, screenshots, existing visual identity | A README that feels native to the repo |
| Source assets | `docs/assets`, screenshots, GIFs, SVGs, diagrams | Visual proof before long prose |
| Compose | Hero, badges, quick start, usage, architecture, contribution path | A scannable README.md |
| Verify | Commands, links, image paths, badges, feature claims | A README that stays useful and honest |

## Use It In Claude

Place the skill in Claude's skills directory:

```bash
mkdir -p ~/.claude/skills/github-readme
cp SKILL.md ~/.claude/skills/github-readme/SKILL.md
```

Then ask Claude for README work, for example:

```text
Use the github-readme skill to turn this repo into a clear GitHub landing page.
```

## Use It In Codex

If your canonical copy lives in a reference workspace, symlink it into Codex:

```bash
mkdir -p ~/.codex/skills
ln -s ~/Documents/Workspace/Reference/skills/github-readme ~/.codex/skills/github-readme
```

The skill is then available when a task mentions README, GitHub page, repo landing page, project docs, badges, screenshots, diagrams, or visual proof.

## Repository Layout

```text
.
|-- SKILL.md
|-- README.md
|-- index.html
`-- docs/
    `-- assets/
        `-- github-readme-skill-banner.svg
```

## Why This Page Exists

This repository gives the skill an independent public home before it is proposed for inclusion in the official Hermes skills catalog. It keeps the authored Claude version visible, testable, and easy to reference from a pull request.
