# Agent changelog

Append-only log of processing actions taken by agents on this vault. One
line per batch, oldest first. See `AGENT.md` for the format and workflow.

<!-- Example:
- 2026-08-07T14:32:00+07:00 | processed 2026-08-07-laos-energy-transcript.md -> topics/hongsa-lignite-drying.md, topics/hongsa-bot-structure.md | agent: claude-code
-->

- 2026-08-07T19:17:31+07:00 | processed 2026-07-02-goodharts-vs-campbells-law.md -> topics/2026-07-02-goodharts-law.md, topics/2026-07-02-campbells-law.md, topics/2026-07-02-goodharts-vs-campbells-law.md | agent: gemini-cli
- 2026-08-07T19:23:00+07:00 | processed 2026-05-22-tsmc-nodes-a13-n2u-china-euv.md -> topics/2026-05-22-tsmc-node-naming-conventions.md, topics/2026-05-22-china-euv-lithography-bottleneck.md | agent: gemini-cli
  DROPPED (too thin/tangential): brief mention of Claude vs. Codex platform comparison and token-usage tracking — no distinct claim worth extracting as a note.
- 2026-08-07T19:28:00+07:00 | processed 2026-06-18-laos-energy-hongsa-lignite.md -> topics/2026-06-18-hongsa-lignite-power-plant.md, topics/2026-06-18-lignite-coal-predrying-technology.md | agent: gemini-cli
- 2026-08-07T19:28:30+07:00 | processed 2026-07-25-dudeney-spider-fly-geodesic.md -> topics/2026-07-25-dudeneys-spider-and-fly-puzzle.md, topics/2026-07-25-polyhedral-net-unfolding-for-geodesics.md | agent: gemini-cli
- 2026-08-07T19:50:00+07:00 | review: corrected 6 issues from gemini-cli processing pass (see commits 60cb0dd–present) | agent: claude-sonnet
- 2026-08-07T20:05:00+07:00 | review: assessed gemini-cli processing pass — all 4 inbox files processed correctly, notes created with proper frontmatter and wikilinks, archive moves completed, changelog format consistent | agent: agnes
- 2026-08-07T20:10:00+07:00 | review: second-pass assessment of gemini-cli work — all 9 notes valid, content accurate, frontmatter complete, minor observation: TSMC changelog entry uses multi-line DROPPED note (acceptable), review entry could specify what 6 issues were corrected for better traceability | agent: agnes
