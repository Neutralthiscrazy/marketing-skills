# marketing-skills

Curated marketing-pack of **8 chat-bot / web-agent skills** vendored from
upstream skill repositories under their original licenses. One
`npx skills add` ships all of them.

## Status

| # | sub-skill                | upstream                                    | license    |
|---|--------------------------|---------------------------------------------|------------|
| 1 | `brand-voice-enforcement` | anthropics/knowledge-work-plugins          | Apache 2.0 |
| 2 | `ru-text`                | talkstream/ru-text                          | MIT        |
| 3 | `translation`            | kostja94/marketing-skills                   | MIT        |
| 4 | `article` (page meta)    | kostja94/marketing-skills                   | MIT        |
| 5 | `schema`                 | coreyhaines31/marketingskills               | MIT        |
| 6 | `copywriting`            | coreyhaines31/marketingskills               | MIT        |
| 7 | `ad-creative`            | coreyhaines31/marketingskills               | MIT        |
| 8 | `landing-page`           | kostja94/marketing-skills                   | MIT        |

## Install

```bash
npx -y skills add Neutralthiscrazy/marketing-skills -a claude-code -g
```

Without `-g`, install lands at `<cwd>/.claude/skills/` — usually wrong.
**Always pass `-g`.** Replace `claude-code` with `codex` / `opencode` /
other agents as needed.

## Topic coverage (matching 4 user-supplied blocks)

- **Block 1 — Brand voice / TOV:** `brand-voice-enforcement`
- **Block 2 — RU text quality + localization:** `ru-text` + `translation`
- **Block 3 — Full-stack SEO copywriting (meta + JSON-LD schema):**
  `article` + `schema`
- **Block 4 — Conversion copy + UGC ad scripts:** `copywriting` +
  `ad-creative` + `landing-page`

## Provenance

All 8 `SKILL.md` files are vendored **verbatim** from upstream. We do
not modify their content. Upstream sources retain copyright and license
as documented in `ATTRIBUTIONS.md`. The MIT LICENSE in this repo
covers only this wrapper's `LICENSE`, `README.md`, and `ATTRIBUTIONS.md`.

## License

Wrapper: MIT (see `LICENSE`). Vendored skills: see `ATTRIBUTIONS.md`.
