---
name: fatigue-detector
description: Analyses your active creatives and identifies which are fatiguing, which are scaling, and which to retire or refresh — based on frequency, CTR decay, and spend curves.
---

Analyse my active creatives for fatigue and tell me exactly what to do with each one.

@data/[YOUR CSV FILE — include creative name, impressions, frequency, CTR, CPA, spend, date range]

For each creative, calculate:
1. CTR trend — is it rising, flat, or declining week-over-week?
2. Frequency — at what frequency did performance start to drop?
3. CPA trend — is cost per acquisition getting worse as frequency increases?
4. Spend efficiency — is this creative still spending efficiently or has the algorithm deprioritised it?

Then classify every creative into one of four buckets:
- SCALE: Strong performance, low frequency, room to grow — increase budget
- MAINTAIN: Stable performance, moderate frequency — keep running, monitor weekly
- REFRESH: Good concept but fatiguing — recut the hook or swap the opening 3 seconds
- RETIRE: Declining CTR + rising CPA + high frequency — pause now

For creatives flagged REFRESH, suggest:
- What specifically to change (hook, CTA, pacing, format)
- Whether to recut the existing asset or produce a new variant

Output as a table sorted by urgency (RETIRE first, then REFRESH, MAINTAIN, SCALE).

Final recommendation: Which 1–2 creatives should I prioritise producing this week to replace fatiguing assets?
