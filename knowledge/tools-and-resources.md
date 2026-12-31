# Tools and resources

The stack this system runs on, and what each piece is for. Checked 2026-12-31. Model names and limits move fast, so re-check before a production run.

## Presenter

- Google Flow, https://labs.google/fx/tools/flow — avatar presenter via Ingredients to Video. Clips run 4, 6 or 8 seconds with native dialogue audio and lip sync. Keep dialogue at 18 words or fewer per chunk, numbers spelled out, locked presenter block verbatim across prompts. Generate hooks plus the caveat chunk first to lock voice and look before batching.

## B-roll

- Frontier video models — hero scenes that need realism, emotion or camera moves. Two per reel is typical: a desire shot and a stakes shot. Generate silent, the avatar voice carries the line.
- Open video models — volume variants, analogy clips, backgrounds and transitions, anywhere a small artifact will not break trust.
- Real screen capture — mandatory for real products, spec sheets, listings and dashboards. Highlight only the number being spoken, at phone-readable size.
- Editor-built number cards — exact text, bold type, one accent color. Never generate text-critical graphics with a video model.

## Research and verification

- Primary sources first: model listings, spec sheets, filings, papers, the builder's own post. A viral claim needs a check beat and stays labeled unverified until a primary source settles it.
- Local AI hardware and model fit: Ollama library listings carry size and target hardware, https://ollama.com/library — and the Local AI catalogue tracks quantization sizes, https://local-ai.net
- Story bank: keep candidates with score, source links, startling number, demo asset and caveat in one place. Template in `templates/`.

## Editing and captions

- Vertical 1080 x 1920 master, clean and captioned exports.
- Burned captions in 3 to 7 word chunks, timed to the generated voice, clear of the bottom interface zone.
- Headline text over the top third for the first 3 seconds, cover at three to five words maximum.
- Music added in the editor, low under speech, never generated inside an avatar chunk.

## Distribution

- Trial reels for hook variants where the account supports them. Same body, one variable changed, throwaway captions, fixed judging window.
- Hero post with the roughly 500-character caption and one call to action: follow for the update, comment a keyword, or bio-link lead magnet.
- Listicle carousels for saves and keyword comments, personal milestones only when real.
- Disclose AI generation per platform rules. Sponsored work marked in speech, caption and platform settings.

## Reference study

- Format evidence and the reels studied: `skills/vaibhav-sisinty-reel-system/references/evidence.md`
- Worked example, end to end: `script-packs/01-the-16gb-trap/`
