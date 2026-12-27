# Optional reading log

Only read or write the learner's chosen authorized notes or accessible learning history. If it is unavailable, use session context and say so. No path or app is required to use the skill.

Recommended dated Markdown file: `YYYY-MM-DD Topic.md`, using the learner's local date. A single complete note per day is the default only for a daily reading workflow; do not overwrite prior answers or duplicates.

```yaml
---
type: cognitive-expansion
date: YYYY-MM-DD
topic: Core concept
domain: Field
status: awaiting-response
source:
  - https://verified-source.example
---
```

Replace illustrative placeholders with actual values and verified links (never retain the example URL as a citation). Store the exact article, including questions and references, and read it back to check the title, date, content, references, and uniqueness. If a real response arrives, append a dated learning-feedback section to that same note: question, initial response, feedback and observed understanding. Do not mark it as learned solely because it was delivered.

If the platform supports scheduling, configure the learner's chosen frequency and time zone only on request. Verify both the schedule and a real run rather than assuming a skill runs on its own. If storage or delivery is unavailable, provide the reading in the current conversation, report the limitation, and preserve the draft only in an authorized location. Do not invent synchronization or claim a note was saved without readback.
