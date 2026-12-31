# AI Avatar Reel System

A reference repo for producing AI-avatar news and indie-builder story reels, distilled from a close study of the @vaibhavsisinty Instagram format and rebuilt around my own tooling: a Google Flow avatar, frontier video models for hero B-roll, and open video models for volume.

The format in one line: one scored story, one cold hook, one mechanism, one on-screen proof, one honest caveat, one close. Tested with trial variants, promoted as a hero.

## What's in here

- `skills/vaibhav-sisinty-reel-system/` — the distilled production skill. Story scoring, beat-timed scripts, visual grammar, caption funnel, trial-variant testing, carousel lane. Start here.
- `skills/vaibhav-sisinty-reel-system/references/evidence.md` — the evidence base: 86 sampled posts, hero vs low-tier metrics, script beats, caption template, topic lanes, with links to the reels studied.
- `knowledge/tools-and-resources.md` — the tool stack and what each tool is for, with links.
- `prompts/` — reusable prompt templates: story scoring, avatar chunks, B-roll.
- `templates/` — blank script-pack and manifest templates for the next story.
- `workflows/production-pipeline.md` — the end-to-end runbook from story bank to posted hero.
- `script-packs/01-the-16gb-trap/` — the first worked example, end to end: research brief, verified claims, hero script with three hook variants, Flow generation pack with 21 copy-paste avatar prompts, B-roll prompts, and a generation manifest.
- `SOURCES.md` — provenance and confidence notes for everything distilled here.

## How to use it

1. Score candidate stories with `prompts/story-scoring.md`. Heroes need 7 of 10 or better.
2. Copy `templates/script-pack-template.md` into a new `script-packs/NN-slug/` folder and fill it in. Verify every number against a primary source before scripting.
3. Chunk the script with `prompts/avatar-chunk-template.md`. Flow clips run 4, 6 or 8 seconds, so keep dialogue at 18 words or fewer per chunk.
4. Generate a test batch first (hooks plus the caveat chunk) to lock voice and look, then batch the rest.
5. Trial the hook variants, promote the winner with the full caption, record results in the manifest.

## Ground rules

- Original stories only. The reference creator's structure is studied, never his identity, voice, face or scripts.
- Every claim in a script traces to a named source. Viral claims get a check beat and an unverified label until proven.
- Sponsored results are never averaged with organic results.
- Generated footage is disclosed per platform rules. Real products get real screen captures, never generated screens.
