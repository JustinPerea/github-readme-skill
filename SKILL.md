---
name: github-readme
owner: Justin Perea
origin: authored-fork
canonical_path: ~/Documents/Workspace/Reference/skills/github-readme
source_runtime_path: ~/.claude/skills/github-readme
website_publish: false
website_repo: https://github.com/JustinPerea/skills
context: fork
description: >
  Create beautiful, visually compelling GitHub README files that make repositories
  immediately understandable. Use this skill whenever the user wants to create,
  rewrite, or improve a README.md — whether starting from scratch by analyzing a
  codebase, or beautifying an existing README. Also use when the user mentions
  "README", "project documentation", "repo landing page", "make my repo look good",
  "GitHub page", or wants to add diagrams, badges, screenshots, or visual elements
  to their project's README. Even casual requests like "clean up my readme" or
  "nobody understands what my project does" should trigger this skill.
---

# GitHub README Skill

You create README files that make people stop scrolling. A great README is the front door to a project — visitors should understand what it does, why it matters, and how to use it within seconds of landing on the page.

## Core Philosophy

A README is not documentation. It's a pitch. The goal is:

1. **5-second clarity** — A visitor glances at the page and knows what this project is
2. **Visual proof** — They see it working (screenshot, GIF, diagram) before reading a word of prose
3. **Instant on-ramp** — They can install and try it in under a minute
4. **Credibility signals** — Badges, architecture diagrams, and clean structure signal quality

## Process

### Step 1: Understand the Project

Before writing anything, understand what you're working with.

**If a README already exists**, read it first. Identify what's working and what's not — maybe the content is good but the structure buries the lede, or maybe it's a wall of text with no visuals.

**If starting from scratch**, explore the codebase:
- Read `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, or equivalent to understand the project's identity, dependencies, and scripts
- Scan the source directory structure to understand architecture
- Look for existing docs, examples, or test files that reveal usage patterns
- Check for CI/CD configs (`.github/workflows/`) to understand build/test/deploy setup
- Look for a LICENSE file

Then, before writing, articulate to yourself:
- **What is this?** (one sentence)
- **Who is it for?** (target user)
- **Why would someone use this over alternatives?** (the hook)
- **What does it look like in action?** (the visual proof)

### Step 1b: Detect the Design System

Look for the project's visual identity — colors, logo, and overall vibe. This will inform badges, Mermaid diagrams, and any generated SVGs so the README feels like it belongs to the project, not like a generic template.

**Where to find brand colors:**

| File | What to extract |
|------|----------------|
| `tailwind.config.js` / `tailwind.config.ts` | `theme.extend.colors` — look for `primary`, `secondary`, `accent`, or custom named colors |
| CSS files with `:root` variables | `--primary`, `--accent`, `--brand-*`, `--color-*` |
| `theme.ts` / `theme.js` / `tokens.json` | Design token definitions |
| `styles/variables.scss` / `_variables.scss` | SCSS color variables like `$primary`, `$brand-color` |
| `src/styles/globals.css` | CSS custom properties |
| `ios/**/Assets.xcassets` | AccentColor or brand color sets |
| `android/app/src/main/res/values/colors.xml` | Android color definitions |

**Where to find logos:**
- Root directory: `logo.svg`, `logo.png`, `icon.svg`, `icon.png`
- `public/` or `static/`: favicon, logo files
- `assets/` or `.github/`: branding assets
- `src/assets/`: app logo used in the UI

**If a design system is found**, extract:
1. **Primary color** (hex) — used for badges, Mermaid node fills, SVG accents
2. **Secondary/accent color** (hex) — used for secondary badges or diagram highlights
3. **Logo file** — used in the hero section if appropriate
4. **Visual tone** — is this a playful project (rounded, colorful) or a serious/enterprise tool (muted, clean)? Match the README's tone to the project's personality.

**If no design system exists**, that's fine — use tasteful defaults. Don't invent a brand identity that doesn't exist.

**Dark mode considerations for brand colors:**
- Very dark brand colors (near black) disappear on GitHub dark mode — use lighter tints for fills
- Very light brand colors (near white) disappear on light mode — use them only for dark-mode variants
- If the brand has a dark primary color, consider providing light/dark SVG banner variants via `<picture>`
- Mermaid diagrams auto-adapt their background, but custom `fill` colors don't — pick colors that have decent contrast against both `#0d1117` (dark) and `#ffffff` (light). Mid-range saturated colors (not too dark, not too light) generally work in both.

### Step 2: Source Visual Assets

Before writing, find out what images and media are available. Follow this priority order:

**1. Check for a dedicated assets folder.** Look for directories like `docs/assets/`, `docs/images/`, `.github/assets/`, `assets/`, `images/`, or `screenshots/`. If one exists, list its contents — these are pre-approved by the user and should be used first.

**2. Scan the repo for images.** If no dedicated folder exists, search the project for image files (`*.png`, `*.jpg`, `*.gif`, `*.svg`, `*.webp`, `*.mp4`). Check common locations:
- Root directory (logo files, banner images)
- `public/` or `static/` (web app assets that might include screenshots)
- `docs/` (documentation images)
- `.github/` (GitHub-specific assets)

**3. Present what you found.** If you find images, show the user what's available and ask which ones they want in the README and where (hero banner, demo screenshot, feature illustration, etc.). Don't assume — an app icon isn't necessarily a good hero image.

**4. If nothing is found**, don't stall. Proceed with writing the README and leave specific, actionable TODO comments at each spot where an image would strengthen the page. Tell the user:
- Exactly what type of image to capture (e.g., "a screenshot of the dashboard with sample data loaded")
- Recommended dimensions (e.g., "~1200px wide for hero, ~700px for inline screenshots")
- Where to save it (default to `docs/assets/`)
- Tools to create it (Kap/ScreenToGif for screen recordings, gifski for GIF optimization, asciinema/VHS for terminal recordings)

**5. For videos**, GitHub README doesn't support embedded video playback from files, but you can:
- Link to a YouTube/Vimeo demo
- Use a GIF for short demos (under 15 seconds)
- Use a screenshot with a "play button" overlay that links to the video
- Reference `.mp4` files in the repo (GitHub renders them on the file page, but not inline in README on all clients)

### Step 3: Write the README

Use the structure and patterns below. Not every section applies to every project — a tiny CLI utility doesn't need an architecture diagram, and a massive framework doesn't need to fit everything on one page. Use judgment.

## README Structure

### Hero Section

The first thing people see. It needs to work hard.

```markdown
<div align="center">

# Project Name

**A clear, compelling tagline that explains what this does in one line.**

[Live Demo](https://example.com) | [Documentation](https://docs.example.com) | [Report Bug](https://github.com/user/repo/issues)

</div>
```

If the project has a logo or banner image, include it. If not, the centered title + tagline is clean and effective on its own. Don't generate placeholder logos — a missing logo is better than a bad one.

**SVG hero banners:** If the project has brand colors but no banner image, you can create a simple SVG banner that uses the brand palette. SVGs render natively on GitHub and look crisp at any size. A banner can be as simple as the project name in a styled font on a colored background, or a minimal geometric pattern using brand colors. Save it to `docs/assets/banner.svg` and embed it:

```markdown
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
    <img alt="Project Name" src="docs/assets/banner-light.svg" width="800">
  </picture>
</div>
```

Keep SVG banners simple — text + background color + maybe a subtle shape. Don't try to recreate a Figma design in raw SVG. If the project needs a complex banner, suggest the user create one with a design tool.

### Badges

Place badges right after the hero. Choose badges that communicate useful information — don't add badges just to fill space.

**High-value badges** (include when applicable):
- Build/CI status — signals the project is maintained
- Version/release — tells users what's current
- License — answers a common question immediately
- Package downloads — social proof

```markdown
<div align="center">

[![CI](https://img.shields.io/github/actions/workflow/status/USER/REPO/ci.yml?branch=main&style=flat-square)](https://github.com/USER/REPO/actions)
[![npm version](https://img.shields.io/npm/v/PACKAGE?style=flat-square)](https://www.npmjs.com/package/PACKAGE)
[![License](https://img.shields.io/github/license/USER/REPO?style=flat-square)](LICENSE)

</div>
```

Pick one badge style and stick with it. `flat-square` is clean and modern. `for-the-badge` is bold and works well for hero sections. Don't mix styles.

Customize badge URLs by replacing `USER`, `REPO`, and `PACKAGE` with the actual GitHub username, repository name, and package name from the project.

**Brand-colored badges:** If you found brand colors in Step 1b, use them for custom badges via shields.io's `color` and `labelColor` parameters. This makes the badge row feel like part of the project rather than a generic add-on:

```markdown
![Custom](https://img.shields.io/badge/your_label-message-ff6b35?style=flat-square)
<!-- where ff6b35 is the project's primary color (no # prefix) -->

<!-- You can also set the label (left side) color: -->
![Custom](https://img.shields.io/badge/label-message-ff6b35?style=flat-square&labelColor=1a1a2e)
```

Use brand colors for project-specific badges (e.g., "checks-53", "works with X") while keeping standard badges (CI, license, npm version) in their default colors so they remain recognizable.

### Visual Proof

This is the most important section. Show, don't tell. Place it immediately after badges, before any prose explanation. Use the assets you found in Step 2.

**For GUI applications:** Screenshot or GIF of the app in action
**For CLI tools:** Terminal recording (GIF or SVG via tools like `asciinema` or `terminalizer`)
**For libraries/APIs:** A short, compelling code example with its output
**For infrastructure/systems:** An architecture diagram

**If you found images in Step 2**, use the ones the user approved:
```markdown
<div align="center">
  <img src="docs/assets/demo.gif" alt="Demo" width="700">
</div>
```

**If no images are available**, leave an actionable TODO that tells the user exactly what to capture. Tailor the guidance to the project type — don't use generic placeholder text:

```markdown
<!--
  README-ASSET-TODO: Hero visual needed

  What to capture: [specific to this project, e.g., "Screenshot of the
  dashboard showing the main chart view with sample data"]

  Recommended format: PNG for screenshots, GIF for short demos (<15s)
  Recommended size: ~1200px wide for hero images, ~700px for inline
  Tools: Kap (macOS), ScreenToGif (Windows), Peek (Linux)
  Save to: docs/assets/
-->
```

For dark/light mode compatibility on images:

```markdown
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/screenshot-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/screenshot-light.png">
  <img alt="Screenshot" src="docs/assets/screenshot-light.png" width="700">
</picture>
```

### Overview / What It Does

A short paragraph (2-4 sentences) expanding on the tagline. Answer: what problem does this solve, and why is this solution good? Write for someone who has never heard of this project.

Don't repeat the tagline. Don't start with "This project is..." — jump straight into the value.

### Features

Highlight 4-6 key features. Use a format that's scannable — not a wall of bullets.

**Option A: Feature table** (good for comparing capabilities)
```markdown
| Feature | Description |
|---------|-------------|
| **Hot Reload** | Changes reflect instantly without restarting |
| **Type Safe** | Full TypeScript support with inference |
| **Zero Config** | Works out of the box, configure only what you need |
| **Tiny Bundle** | Under 5kb gzipped, no dependencies |
```

**Option B: Feature cards with details** (good for richer descriptions)
```markdown
<details>
<summary><strong>Hot Reload</strong> — Changes reflect instantly</summary>

The dev server watches your files and applies changes without a full restart.
Supports HMR for components, styles, and configuration files.

</details>

<details>
<summary><strong>Type Safe</strong> — Full TypeScript support</summary>

Every API is fully typed. Generics, discriminated unions, and type inference
work as expected. No `any` types in the public API.

</details>
```

### Quick Start

The fastest path from zero to working. This section should be copy-pasteable.

```markdown
## Quick Start

### Install

\`\`\`bash
npm install package-name
\`\`\`

### Basic Usage

\`\`\`javascript
import { thing } from 'package-name';

const result = thing({ input: 'hello' });
console.log(result); // => "Hello, world!"
\`\`\`
```

If there are multiple installation methods (npm, yarn, pnpm, brew, cargo, etc.), use a compact format — not a separate section for each:

```markdown
\`\`\`bash
npm install package-name    # npm
yarn add package-name       # yarn
pnpm add package-name       # pnpm
\`\`\`
```

### Architecture / How It Works

**IMPORTANT: Always use Mermaid diagrams for architecture sections — never use ASCII/Unicode box-drawing characters.** Fenced code blocks with Unicode arrows (`│`, `▼`, `◄──►`, `├──`) look fine in a monospace editor but render poorly on GitHub where line spacing, font metrics, and mobile viewports break alignment. Mermaid diagrams render as actual SVGs on GitHub — they're responsive, theme-aware, and always correctly aligned.

```markdown
## How It Works

\`\`\`mermaid
graph LR
    A[Input] --> B[Parser]
    B --> C[Transform]
    C --> D[Output]

    style A fill:#e1f5fe
    style D fill:#e8f5e9
\`\`\`
```

**Brand-colored diagrams:** If you found brand colors in Step 1b, use them for Mermaid node fills instead of generic pastels. This creates visual continuity between the badges, diagrams, and any project screenshots:

```markdown
\`\`\`mermaid
graph LR
    A[Input] --> B[Process] --> C[Output]

    style A fill:#ff6b35,color:#fff
    style B fill:#1a1a2e,color:#fff
    style C fill:#ff6b35,color:#fff
\`\`\`
```

Use lighter tints of the brand color (add transparency or pick a pastel variant) for less important nodes, and the full brand color for key nodes. Always set `color:#fff` or `color:#000` for text contrast against the fill.

Choose the right Mermaid diagram type:
- `graph` / `flowchart` — Data flow, pipelines, system architecture
- `sequenceDiagram` — Request/response flows, API interactions
- `stateDiagram-v2` — State machines, lifecycle flows
- `erDiagram` — Data models, database schemas
- `classDiagram` — OOP structures, module relationships

Keep diagrams simple. If a Mermaid diagram needs more than ~15 nodes, break it into multiple diagrams or suggest the user create a proper diagram image with a tool like Excalidraw.

### API / Configuration Reference

For libraries and tools with APIs, show the most common use cases with code examples. Use collapsible sections to keep the README scannable:

```markdown
<details>
<summary><strong>Configuration Options</strong></summary>

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `port` | `number` | `3000` | Server port |
| `host` | `string` | `localhost` | Server host |
| `debug` | `boolean` | `false` | Enable debug logging |

</details>
```

For complex APIs, keep the README focused on the top 3-5 use cases and link to full documentation elsewhere.

### Contributing

Keep it short. Link to a CONTRIBUTING.md if there's a detailed guide.

```markdown
## Contributing

Contributions are welcome! Please read the [contributing guidelines](CONTRIBUTING.md) first.

\`\`\`bash
git clone https://github.com/USER/REPO.git
cd REPO
npm install
npm test
\`\`\`
```

### License

One line. Don't reproduce the full license text.

```markdown
## License

[MIT](LICENSE)
```

## GitHub Markdown Techniques

Use these to make the README visually rich without external dependencies.

### GitHub Alerts

Native callout boxes — use for important notes, warnings, and tips:

```markdown
> [!NOTE]
> This project requires Node.js 18 or later.

> [!TIP]
> Run with `--verbose` flag for detailed output during debugging.

> [!WARNING]
> This is a breaking change from v1.x. See the [migration guide](docs/migration.md).
```

### Centering Content

```markdown
<div align="center">
  Content here — images, text, badges
</div>
```

### Keyboard Shortcuts Display

```markdown
Press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> to open the command palette.
```

### Side-by-Side Comparison

Use HTML tables for before/after or comparison layouts:

```markdown
<table>
<tr>
<td><strong>Before</strong></td>
<td><strong>After</strong></td>
</tr>
<tr>
<td>

\`\`\`javascript
// Old verbose way
const result = await fetch(url);
const data = await result.json();
return data.items;
\`\`\`

</td>
<td>

\`\`\`javascript
// With this library
return fetchItems(url);
\`\`\`

</td>
</tr>
</table>
```

### Table of Contents

For longer READMEs (more than ~4 major sections), add a TOC after the hero section:

```markdown
## Table of Contents

- [Features](#features)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [API Reference](#api-reference)
- [Contributing](#contributing)
- [License](#license)
```

## Important Guidelines

### What Makes It Beautiful

- **White space matters.** Don't cram sections together. Let the page breathe.
- **Consistency.** Pick a heading style, badge style, and code style — then stick with them.
- **Visual hierarchy.** The eye should flow naturally: hero > proof > explanation > details.
- **Scannable.** Someone scrolling fast should get the gist from headings, images, and bold text alone.

### What to Avoid

- **Badge overload.** More than 5-6 badges creates clutter, not credibility.
- **Emoji spam.** A few well-placed emoji in section headers can help scanning. Twenty emoji in a paragraph is noise. Default to minimal emoji usage — lean on good typography and structure instead.
- **Giant GIFs.** Keep demos under 5MB and 15 seconds. Optimize with `gifski` or similar.
- **Placeholder content.** Never leave "Lorem ipsum" or "TODO" in a shipped README. If content isn't ready, leave the section out and add a comment telling the user what to add later.
- **Walls of text.** If a section runs longer than a screen height, break it up with visuals, code blocks, or collapsible sections.
- **Assuming knowledge.** Spell out acronyms on first use. Don't assume the reader knows your stack.

### Dark Mode Compatibility

GitHub users split roughly evenly between light and dark mode. Keep this in mind:
- Use the `<picture>` tag for images that need different versions per theme
- Avoid images with white backgrounds that look like floating rectangles in dark mode
- Mermaid diagrams adapt automatically — no action needed
- Test your README in both modes before considering it done

### When to Suggest Images vs Generate Them

- **Mermaid diagrams:** Generate these directly in the README — they're code and easy to maintain
- **Architecture diagrams with custom styling:** Suggest the user create them with Excalidraw or Figma, and tell them where to save the file
- **Screenshots/GIFs:** Always tell the user exactly what to capture, what tools to use, recommended dimensions, and where to save the file
- **Logos/banners:** Don't generate placeholder graphics. Either the project has a logo or it doesn't — a centered text title looks clean

### File Organization

When the README references images or assets, use a consistent structure:

```
project/
  README.md
  docs/
    assets/
      demo.gif
      screenshot.png
      architecture.svg
```

Create the `docs/assets/` directory if it doesn't exist and the README needs visual assets.

**Gitignore compatibility:** If the project's `.gitignore` contains broad patterns that would exclude README assets (e.g., `*.png`, `*.jpg`), add a negation rule so `docs/assets/` is tracked:

```gitignore
*.png
!docs/assets/*.png
```

Check the `.gitignore` before committing assets — if they're ignored, they won't appear on GitHub.

### Repo Root Hygiene

The GitHub repo page shows the file listing *above* the README. A cluttered root directory with stale files, loose screenshots, empty databases, or dev artifacts undercuts the README's polish. Before finalizing:

1. **Audit the repo root** — run `ls` and check what's visible. Loose screenshots, empty databases (`*.db`), and dev-only files (`*.jsonl`, scratch scripts) make the project look unfinished.
2. **Gitignore what shouldn't be tracked** — generated files, build artifacts, database files, and dev-only assets should be in `.gitignore`. If they're already committed, suggest the user remove them from tracking.
3. **Move loose assets** — screenshots or images in the root should move to `docs/assets/`. Dev tool configs that must live in root (`.eslintrc`, `vite.config.js`) are fine.
4. **Don't over-clean** — files that belong in root (`LICENSE`, `CONTRIBUTING.md`, `CHANGELOG.md`, config files) are expected. Only flag things that are clearly noise.

### Set the GitHub Repo Description

After the README is committed, set the repository's "About" description so the GitHub sidebar isn't empty. Use `gh` CLI:

```bash
gh repo edit --description "One-line project description here"
```

Pull the description from the README tagline — it should match. If the project has a homepage URL, add that too:

```bash
gh repo edit --description "description" --homepage "https://example.com"
```

This is easy to forget but visually important — the "About" sidebar is one of the first things visitors see.

## Final Check

Before presenting the README to the user, verify:

1. All relative links point to files that exist (or are clearly marked as TODOs)
2. Badge URLs use the correct username, repo name, and package name
3. Code examples use the project's actual API, not made-up functions
4. The first screen (above the fold) answers "what is this?" with no scrolling required
5. Mermaid diagrams render correctly (valid syntax)
6. The README works in both dark and light GitHub themes
7. No orphaned HTML tags or broken Markdown
8. **No ASCII/Unicode box-drawing architecture diagrams** — all architecture sections use Mermaid, not fenced code blocks with `│▼├──` characters
9. **Repo root is clean** — no loose screenshots, empty databases, or dev artifacts visible in the file listing above the README
10. **Repo description is set** — the GitHub "About" sidebar has a one-line description matching the README tagline (use `gh repo edit --description`)
