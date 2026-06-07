# claude-code-for-content-creators

Claude Code skills for solo content creators making gameplay clips, Reels, Shorts, and multi-niche IG content.

Built by a creator running [thenoobstack](https://instagram.com/thenoobstack) — a multi-niche page covering BGMI/FIFA gameplay, tech, AI, and earning. The skills here are what I actually use to keep output high while running solo.

## Skills

| Skill | What it does |
|---|---|
| [gameplay-clip-extractor](skills/gameplay-clip-extractor) | Auto-find highlight moments in long gameplay footage (kill spikes, audio peaks, scoreboard changes). |
| [reels-pipeline](skills/reels-pipeline) | Raw clip → 9:16 Reel with BGM, captions, hook frame. Wraps an FFmpeg-based pipeline. |
| [ig-caption-writer](skills/ig-caption-writer) | Niche-aware captions tuned per page voice (gameplay / tech / AI / earning). |
| [thumbnail-ab-tester](skills/thumbnail-ab-tester) | Generate thumbnail variants and rank them by hook strength. |

## Install

```bash
git clone https://github.com/rahulcommercial/claude-code-for-content-creators.git
cp -r claude-code-for-content-creators/skills/* ~/.claude/skills/
```

Restart Claude Code. Skills auto-load by description match.

## Stack assumptions

- macOS or Linux
- `ffmpeg` installed (`brew install ffmpeg`)
- Python 3.11+ for any helper scripts
- Optional: a Meta/IG Graph API token if you want auto-posting (not bundled)

## Philosophy

- **Solo creator pace.** Skills assume one person doing capture, edit, write, post. No team handoff steps.
- **Raw footage in, post-ready out.** Each skill collapses a step that normally takes 20+ minutes.
- **Honest about IG algo.** No "guaranteed viral" claims. Hooks and pacing are what's testable.

## License

MIT — see [LICENSE](LICENSE).
