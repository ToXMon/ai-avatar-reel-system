# Prompt template: avatar chunk

One block per generation. Flow clips run 4, 6 or 8 seconds. Keep dialogue at 18 words or fewer, numbers spelled out for the voice.

Locked block, verbatim in every chunk. Edit it once when the series look is set, then never between chunks:

```
Use the reference character exactly as provided, same face, same hair, same [top color and style], plain [background] background, chest-up framing, eye line straight to camera, soft window light from camera left, photorealistic, vertical 9:16. [ACTION AND EXPRESSION FOR THIS CHUNK.] He speaks in a [voice descriptor] voice, natural pace, clear diction. He says: "[DIALOGUE, 18 WORDS OR FEWER, NUMBERS SPELLED OUT.]" Audio: clean quiet room tone only, no music, no sound effects. No subtitles, no captions, no on-screen text, no logos, no other people, hands out of frame.
```

Chunking rules:
- Split at sentence boundaries. A short punch line gets its own 4 second chunk.
- Mark duration, filename and beat in a header above each prompt, and track takes in the pack manifest.
- Generate hooks plus the caveat chunk first. Lock voice and look there before batching.
- Reject on voice drift, lip drift, wardrobe or background shift, stray text, hands in frame, or a misread number. Two failed takes means shorten or split the line.
