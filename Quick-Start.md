# Quick Start

One command to go from zero to a working wiki with demo content.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- `git` available on your PATH

## Install

```bash
git clone https://github.com/6eanut/llm-wiki
cd llm-wiki
./quickstart.sh
```

This does four things:

1. Installs the `llm-wiki` skill globally (`~/.claude/skills/llm-wiki/`)
2. Initializes the wiki directory (`./wiki/`) with `.llm-wiki/` metadata
3. Creates the `.raw/` directory with two demo source files (Greek mythology)
4. Creates `CLAUDE.md` with wiki-check instructions

## Options

| Flag | Effect |
|------|--------|
| `--with-hooks` | Enable SessionStart/SessionStop hooks for stats at startup and hot-cache |
| `--no-demo` | Skip creating demo source files (for an empty wiki) |
| `--help` | Show usage |

## Try It

After `quickstart.sh` finishes:

```
1. Start Claude Code in the project directory
2. Run: /wiki-ingest .raw/greek-olympians.md
3. Ask: "What is the relationship between Zeus and Athena?"
4. Run: /wiki-ingest .raw/perseus-medusa.md
5. Ask: "Why was Medusa cursed?"
6. Run: /wiki-graph
```

The first ingest creates 15 interlinked pages from a single ~800-word source. The second ingest adds new pages that automatically link back to the existing ones — that's the compounding.

## Manual Setup

If you prefer manual control:

```bash
# 1. Install the skill globally
./llm-wiki/install.sh --force

# 2. Set up wiki in your project (with hooks for best experience)
~/.claude/skills/llm-wiki/scripts/setup-project.sh ./wiki --with-hooks

# 3. Drop source files in ./.raw/ and start Claude Code
```

## How It Works

After setup, Claude Code automatically checks the wiki before answering any factual question. You don't need to type special commands for routine questions — just ask naturally.

```bash
You: "Who are Zeus's children?"

Claude: [reads index.md → finds zeus.md, athena.md, apollo.md...]
        [synthesizes answer with wikilinks as citations]

        Zeus fathered: Athena (born from his head), Apollo and Artemis
        (twins by Leto), Hermes (by Maia), Dionysus (by Semele),
        Perseus, and Heracles.
```

## Adding Your Own Knowledge

1. Write or paste content into `.raw/your-topic.md`
2. Run `/wiki-ingest .raw/your-topic.md`
3. The LLM extracts concepts, creates pages, and links everything together

## Troubleshooting

**"llm-wiki skill not found"**
The skill wasn't installed globally. Run `./quickstart.sh` again.

**"No wiki found at ./wiki/"**
The project wasn't initialized. Run `./quickstart.sh` or the manual setup steps.

**ANSI color codes showing as raw text**
Your terminal doesn't support ANSI escape codes. Try a different terminal emulator or use `--no-color` if available.

**Permission errors on install**
Run `./quickstart.sh` from the project root directory (not from a subdirectory).
