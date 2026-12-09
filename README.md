# Context Efficiency over Context Repetition

An AI-agent skill for designing work that does not burn tokens re-reading the same context.

Scheduled automation is often expensive not because the task is heavy, but because the agent re-reads the same context on every run. The same repetition shows up in scraping loops, deep-dive research, and image or video generation with character continuity.

**Principle: do not re-read the whole world just to learn what changed today.**

## Five methods

| Method | Purpose |
| --- | --- |
| Static Context | Fixed instructions should not be rewritten at length into every run. Keep them in one place and reference them. |
| Context Pointer | Store a reference to a document, not its entire contents. Load the contents only when the task actually needs them. |
| Delta Check | Read what changed since the last check, not the whole state. Keep a watermark: last seen timestamp, version, hash, or cursor. |
| Compact Memory | Summarize context into operational information: decisions, statuses, and pointers, not raw transcripts or full documents. |
| Conditional Execution | Run the deep analysis only when a change is detected. A no-change run should be a cheap probe that ends quietly. |

## Field-tested

`SKILL.md` contains the full procedure and dated field tests from December 2026:

- **Scheduled automation**: probe-first redesign of a daily document check and a two-hourly account monitor; the monitor caught a result that posted two weeks early while no-change beats ended without deeper reads.
- **Image generation**: a reference image plus a 20-word pointer prompt kept character identity better than a 55-word re-description, which drifted.
- **Scraping**: a watermark delta check cut a repeat scrape from 9 calls and 8 items to 3 calls and 2 items; a no-change run costs one probe call.
- **Deep dive research**: a 1,100-character compact memory answered a follow-up question that re-reading sources would have cost about 9,000 characters for, roughly 8x less context with the same evidence trail.
- **Video chaining**: continuing from a generation snapshot with a 9-word prompt held character, outfit, and setting; a 52-word standalone re-description broke continuity.

## Install

Copy `SKILL.md` into your agent's skills directory, or point your agent at this repository and let it read the skill before designing recurring work.

## Caveat

Token cost depends on the agent architecture and its caching mechanism. Not every automation truly resends the full context on every run; prompt caching can make repeated static context cheap. Measure before redesigning.

## License

MIT
