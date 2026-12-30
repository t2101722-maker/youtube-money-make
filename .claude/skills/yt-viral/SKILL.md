---
name: yt-viral
description: >-
  Find what is actually working in the user's niche on YouTube and rank it
  by how far each video beat its own channel, then name the formula. Use for
  "what's working right now", "find viral videos in my niche", "why did this
  blow up", competitor research, or a swipe file.
---

# yt-viral

Raw view counts rank channel size, not ideas. This ranks by **multiple over each channel's own
median**, which is the only version of the question that is about the video.

```bash
python3 swipe.py collected.json --min 2.0
```

## Collecting the input

You need at least **four videos per channel** or a median means nothing, and the tool will skip the
channel and tell you it did. Collect them however the user prefers - `yt-dlp --flat-playlist -J`
against a channel URL is the fastest, the public page works, a manual list works.

```json
[{"channel":"...","title":"...","views":412000,"url":"...","duration":613}]
```

**Read, do not scrape.** Public listings only, never a logged-in session, never the user's own
account credentials.

## Reading the output

The multiple is the signal. The formula line is a judgement about the TITLE, matched against
[the 21 formulas](../yt-script/hooks.json) - it is not a claim about why the video worked, and
you should say so when you present it.

What to hand back: the top five with their multiples, the formula each used, and the ONE structural
thing they share. Then the harder line - which of those the user could actually make this week, in
their voice, with what they have.

## vidIQ workflow

When an accessible vidIQ session or user-provided vidIQ export is available:
- Use Competitors to build and review the current geography competitor set.
- Inspect Top videos from competitors. Sort by views and Views per Hour (VPH); use the available time filters to distinguish fresh videos from all-time performers.
- Open Outliers for Shorts and long-form separately. Record the filters and collection date.
- Use Channel Audit for NeonRush when the owner has provided authorized access or exported analytics. Review content to double down on, top retention, average watch time, subscriber gains and competitor VPH where available.
- Save source URLs and exact displayed metrics. Mark unavailable fields instead of estimating.
- If vidIQ is unavailable, continue with public YouTube sources and explicitly disclose that vidIQ was not used.

## Visual analysis requirement

For NeonRush, read `docs/NEONRUSH_WINNER_LED_VISUAL_PRODUCTION.md`. Do not infer visual style from thumbnails, titles or channel descriptions alone. Watch successful reference videos and log timestamps, sampled frames, map type, zoom path, labels, borders, transitions, shot duration, sound cues and the narration-to-visual relationship. If you cannot inspect playback, mark the visual audit incomplete.

## Reading the output

The multiple is the signal, but it is not a causal explanation. Separate measured facts from editorial interpretation. Explain why a video qualifies as an outlier, then inspect the actual video to determine its story and visual structure.

## The gate

Nothing here publishes. This skill writes and you publish. Every output ends in a block the user copies, and the last line of every run is the question: **ship it, or change it?**

## NeonRush niche research

When this skill is used for NeonRush, read `docs/NEONRUSH_NICHE_RESEARCH.md` and `docs/NEONRUSH_WINNER_LED_VISUAL_PRODUCTION.md` first. Do not treat "viral" as a list of the largest raw view counts.

- Focus on English-language geography and map-storytelling channels that serve a similar audience.
- Separate Shorts and long-form. Compare similar durations and recent publication windows.
- Collect at least 4 comparable uploads per channel; aim for 10 recent uploads and 8–15 relevant channels where data is available.
- Calculate each video's views divided by that channel's median views for comparable uploads. Keep raw views, dates, duration and sample size visible.
- Cluster outliers by the viewer question or story mechanism. Prefer patterns repeated by multiple independent channels.
- Use vidIQ Competitors and Outliers when available. Do not claim access or data that was not observed.
- For every shortlisted outlier, inspect the actual video and record its opening, map progression, shot types, labels, animation, transitions, pacing, sound and payoff.
- Include at least five GeoGlobeTales Shorts in the visual reference sample, plus successful examples from other channels. Treat it as a reference, not an imitation template.
- Choose prior NeonRush references using verified performance metrics. Shorts 007 is never the default template simply because it exists.
- Cross-check recent examples with public search demand, comments and NeonRush's own analytics. Cite URLs and collection dates.
- Score ideas using channel fit, hook, repeatable demand, map explainability, originality, source quality and production feasibility, as defined in the NeonRush strategy document.
- Return evidence, caveats and original angles. Never copy scripts or distinctive packaging, and never promise views.
