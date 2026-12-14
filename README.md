# nature-news-and-views-style — Claude Code skill (lab copy)

A Claude Code adaptation of an editorial figure-style skill: 600 DPI charts (Python + R), slide decks, 1-page literature briefings, outreach carousels and Canva-ready layered PDFs in a restrained crimson / blue / grey palette.

**Internal to the lab — please do not redistribute.** See *Credit & licence* below.

## Install

Requires [Claude Code](https://claude.com/claude-code) (desktop app Code tab or the `claude` CLI).

```bash
git clone https://github.com/jpazz97/figure_generation.git ~/.claude/skills/nature-news-and-views-style
```

Update later with:

```bash
git -C ~/.claude/skills/nature-news-and-views-style pull
```

Start a new Claude Code session after installing.

## Use

- Type `/nature-news-and-views-style`, optionally with codes, e.g. `/nature-news-and-views-style W3 + C2 + E1 + S1, data: ~/path/table.tsv`
- Or just ask: "make a Nature-style chart from this table" — Claude loads the skill when the request matches.

| Code | Workflow | Works in Claude Code? |
|---|---|---|
| W3 | Statistical charts, Python + R code with data embedded | Yes |
| W6 | Editorial slide deck (.pptx + PDF) | Yes |
| W7 | 1-page literature briefing / poster | Yes (artwork: see below) |
| W2 | Canva-ready layered PDF from a PNG you supply | Yes |
| W1 / W4 | Organic illustrations, carousels | Claude can't generate images — it writes a prompt for Gemini/ChatGPT, or draws vector art |
| W5 | Animated explainer video | Needs Node 22+, `ffmpeg`, `hyperframes` |

Useful local tools: Python with `matplotlib`, `pandas`, `Pillow`; R with `ggplot2`, `ggrepel`, `ragg`; Google Chrome (headless rendering).

## Credit & licence

Adapted from [wapsyed/nature-news-and-views-style](https://github.com/wapsyed/nature-news-and-views-style), which was written for Google Gemini. That repository declares no licence, so all rights remain with its author; this copy is for internal lab use only. Changes here: Claude Code tool mapping, honest handling of image generation, Arial-first chart theme, italics/R rendering notes. Original files are kept in `references/`.

Not affiliated with or endorsed by *Nature* or Springer Nature.
