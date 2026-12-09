---
name: context-efficiency
description: Context Efficiency over Context Repetition. Design AI-agent work that does not burn tokens re-reading the same context: scheduled automation, monitors, scraping, deep-dive research, and image or video generation with character continuity. Use when building or reviewing recurring agent tasks, daily checks, heartbeat jobs, research loops, or media generation, or when token usage is higher than the work justifies.
---

# Context Efficiency over Context Repetition

Scheduled automation is often expensive not because the task is heavy, but because the agent re-reads the same context on every run.

A typical daily check looks like this:

1. The automation triggers.
2. The agent reads its main instructions.
3. The agent re-reads its context and memory.
4. The agent re-reads the documents it monitors.
5. The agent analyzes.
6. The agent produces a report.

Tomorrow, the whole cycle repeats, even if nothing changed.

**Principle: do not re-read the whole world just to learn what changed today.**

## Five methods

| Method | Purpose |
| --- | --- |
| Static Context | Fixed instructions should not be rewritten at length into every run. Keep them in one place and reference them. |
| Context Pointer | Store a reference to a document, not its entire contents. Load the contents only when the task actually needs them. |
| Delta Check | Read what changed since the last check, not the whole state. Keep a watermark: last seen timestamp, version, hash, or cursor. |
| Compact Memory | Summarize context into operational information: decisions, statuses, and pointers, not raw transcripts or full documents. |
| Conditional Execution | Run the deep analysis only when a change is detected. A no-change run should be a cheap probe that ends quietly. |

## Applying it to a scheduled task

1. **Split the run into probe and work.** The probe is a small, cheap check (a timestamp, a version, a count, a hash). The expensive reading and analysis happen only if the probe finds a change.
2. **Persist a watermark between runs.** Store last-checked time, last seen version or hash, and the compact state needed to compare. The next run reads the watermark first.
3. **Point, do not paste.** Task instructions should name documents by reference (path, URL, ID) instead of embedding their full text.
4. **Keep memory operational.** Save decisions, reasons, statuses, and handovers. Do not save raw transcripts or duplicate document bodies.
5. **Stay silent on no change.** If the delta is empty, end the run without a report and without deeper reads.
6. **Match frequency to change rate.** A source that changes daily does not need a 10-minute monitor. Frequency multiplies context cost.

## Field test (December 2026)

This design was applied to two live scheduled tasks, a daily document check and a two-hourly account monitor, after measuring that scheduled automation, not chat replies, dominated input-token use (about 1.5 billion input tokens versus about 14 million output tokens since late November; the most frequent monitor alone had run 710 times).

- The daily check now probes metadata first (last-edited times, row count, latest edit) against a stored watermark. Its first run under the new design, on 9 December, was a full check that filled the watermark; later no-change runs can end after the probe. A weekly full check remains as a safety net for changes metadata might miss.
- The two-hourly monitor now starts with one summary API call compared against the last state, with a full check on the first beat of each day. On its first night it caught a competition result that posted two weeks earlier than scheduled, and the no-change beats around it ended without deeper reads or reports. Accuracy held on day one; per-run token savings are still being measured over several runs before any number is claimed.

### Image generation (2026-12-09)

Same character, same scene (holding coffee in a cafe), two ways on the Muse media pipeline:

- **Context Pointer**: reference image plus a 20-word prompt naming the character and the change, with only the drift-prone attribute (earring motif) named explicitly. Result kept the reference identity closely: same face, hair, glasses, and rectangular hanafuda earrings.
- **Context Repetition**: no reference, a 55-word prompt re-describing the full identity. Result was recognizable but drifted: spikier hair, different face, and the earrings changed shape from rectangular to round.

The pointer prompt was shorter and more consistent. Re-describing identity in words each time costs more context and still loses detail that a reference carries for free.

The same test on Gemini image models could not run: the free tier limit for image generation on the available API key is 0, so no comparison numbers exist for that platform yet. Recorded honestly instead of estimated.

### Scraping with a watermark (2026-12-09)

Free Reddit search endpoint, same query twice, minutes apart:

- Run 1 returned 6 posts. Their IDs were stored as a watermark.
- Run 2 returned 8 posts. Delta check against the watermark: 6 already seen, 2 new to the watermark (older posts surfacing through relevance ranking, which ID-based watermarks handle correctly regardless of date).

Cost comparison for the repeat run, assuming details are fetched per post:

- Naive re-scrape: 1 search + 8 detail calls, 8 items into context.
- Delta check: 1 search + 2 detail calls, 2 items into context.
- No-change run: 1 search call, 0 items, everything downstream skipped by Conditional Execution.

The probe still costs one call; the saving is in everything after it. On a free tier capped at 200 calls a day, that difference decides how many topics can be monitored at all.

### Deep dive research (2026-12-09)

Topic: a third-party API's free tier, limits, and terms. Round 1 read search results across several sources (about 9,000 characters of result text) and produced a compact memory file of about 1,100 characters: six claims, each with verification status and a source pointer, no source bodies copied.

Round 2 question: "Are discover and inspect paid?" 

- Context Repetition path: re-read the search results and open the source pages again, roughly 9,000+ characters before answering.
- Context Efficiency path: read the 1,100-character compact memory, answer from the verified claim, fetch nothing. A source is reopened only when a claim is unverified or may have changed, and then only that one source through its pointer.

That is roughly an 8x reduction in context read for the follow-up round, with the same answer and the same evidence trail. The compact memory also preserved a warning a fresh skim might miss: the provider's terms bar automated access, flagged with its source.

### Video chaining (2026-12-09)

Two-clip scene, same character walking in a park, then stopping to wave:

- **Context Pointer**: clip 1 from a reference image plus a short prompt; clip 2 continued from clip 1's generation snapshot with a 9-word prompt naming only the next action. Result: same character, same outfit, same park, continuity held. One small drift: the earring motif simplified.
- **Context Repetition**: clip 2 generated standalone with a 52-word prompt re-describing identity, outfit scene, and action. Result: recognizable traits, but a different outfit, spikier hair, different earrings, and a different-looking park. Continuity with clip 1 was broken.

The snapshot is a context pointer: it carries identity, outfit, and setting without re-sending them as text, and it preserves them better than re-description does. Naming the one drift-prone attribute explicitly in the short prompt remains worthwhile.

## Caveat

Token cost depends on the agent architecture and its caching mechanism. Not every automation truly resends the full context on every run; prompt caching can make repeated static context cheap. Measure before redesigning: check where input tokens actually go (per task, per run, input vs output), then apply these methods where repetition is real.

## Checklist

- [ ] Does the run start with a cheap probe before any deep read?
- [ ] Is there a watermark from the last run?
- [ ] Are documents referenced by pointer instead of pasted in full?
- [ ] Is stored memory compact and operational?
- [ ] Does a no-change run end quietly and cheaply?
- [ ] Does the schedule frequency match how often the source actually changes?

