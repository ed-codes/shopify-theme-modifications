# Shopify Theme Modifications Audit

A Claude Code skill that compares a modified Shopify theme against its stock version and produces a detailed HTML report of every code modification — grouped by feature, written for store owners, with complete code included for copy-and-paste migration.

## What it does

Point Claude at two folders — your live theme and the clean/stock version of the same theme — and it will:

- Diff every file and classify changes as code modifications vs. theme editor settings
- Identify third-party app integrations (Judge.me, Klaviyo, Pandectes, etc.)
- Find custom sections, AI-generated blocks, and Section Store sections
- Extract custom code embedded in theme editor settings (custom Liquid, custom HTML, custom CSS)
- Group all changes by feature, not by file
- Rate the overall complexity from 1-5 and recommend hiring a developer for complex themes
- Output a single, self-contained `modifications.html` file

The report is written for store owners and ecommerce managers — not developers. Descriptions explain what each modification does for the shop and its customers, not how the code works internally.

## Example output

See the `examples/` folder for sample reports:

- [High complexity (4/5)](examples/example-high-complexity.html) — multiple apps, custom sections, AI-generated blocks, and code modifications across many files
- [Low complexity (2/5)](examples/example-low-complexity.html) — one app, a couple of AI sections, and some CSS tweaks

Download and open them in your browser to see the format.

## Install

Skills are a folder containing a `SKILL.md` file. This repo *is* that folder, so however you install it, keep the whole folder together — don't copy just the `.md` file out on its own.

### Claude Desktop / claude.ai

1. Download this repo as a ZIP: Code → Download ZIP
2. In Claude Desktop, go to **Settings → Capabilities → Skills** and upload the ZIP directly (no need to unzip first)

### Claude Code (CLI)

1. Download this repo as a ZIP (Code → Download ZIP) and extract it, or `git clone` it
2. Copy the whole folder into your skills directory, renamed to just the skill name:

```bash
# Global install — available in all projects
mkdir -p ~/.claude/skills
cp -r shopify-theme-modifications ~/.claude/skills/

# OR project install — available only in this project
mkdir -p .claude/skills
cp -r shopify-theme-modifications .claude/skills/
```

Either way you should end up with `~/.claude/skills/shopify-theme-modifications/SKILL.md` (or the `.claude/skills/...` project equivalent) — a folder, not a loose file.

## Usage

### 1. Get your theme files ready

You need two folders:

- **Modified theme** — download your live theme from Shopify (Online Store → Themes → Actions → Download theme file), then extract the ZIP
- **Clean theme** — download the same theme and version from the Shopify Theme Store (or from wherever you originally purchased it), then extract the ZIP

Put both folders in the same directory.

### 2. Run the skill

Open Claude Code in the directory containing both theme folders and type:

```
/shopify-theme-modifications
```

Or just describe what you want:

```
Compare my-theme-modified against my-theme-clean and document all the modifications
```

Claude will analyze both folders and produce a `modifications.html` file next to them.

### 3. Open the report

Open `modifications.html` in your browser. The report is a single self-contained file — no internet connection needed, no dependencies.

## How it works

The skill embeds Shopify theme knowledge so it works without any Shopify plugins. It knows:

- Which files are code (`.liquid`, `.js`, `.css`) vs. settings (`.json` templates, `settings_data.json`)
- How to find custom code embedded inside JSON settings files (custom Liquid blocks, custom CSS)
- How to identify app-injected files by their naming patterns
- How Shopify sections and snippets are reused across templates
- How to group changes by feature rather than by file

## Cost

Each run analyzes ~200-250K tokens depending on theme size. Approximate cost per run:

| Model | Cost per run |
|---|---|
| Claude Sonnet | ~$2-3 |
| Claude Opus | ~$7-8 |

The skill works best with Sonnet or above. It may not complete successfully on the free plan due to token limits.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI, desktop app, or web app)
- `git` installed on your machine (Claude will prompt you to install it if missing — it's needed for the file comparison)

## License

MIT
