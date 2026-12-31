# Flow Generation Pack: The 16GB Trap

Status: personal lines approved by Tolulope on 2026-12-31. Ready to generate.
Script source: SCRIPT-PACK.md in this folder. Prompts: prompts/avatar-chunks.txt and prompts/broll-prompts.txt. Tracking: manifest.csv.

## Why 21 chunks

Flow video clips run 4, 6 or 8 seconds per generation, so the 8-beat script is re-chunked into 19 avatar clips plus 2 extra hook variants. Every chunk carries 18 dialogue words or fewer, which fits its duration setting at a natural pace without the voice speeding up. Numbers are spelled out in dialogue so the voice reads them cleanly, while captions and number cards show digits.

Raw generated time is about two minutes. The edit trims heads, tails and pauses down to roughly 95 seconds.

## Generate in this order

1. Test batch first: chunks 01A, 01B, 01C and 16. These four lock the voice, face, wardrobe and background. If the voice drifts between them, fix the voice descriptor or voice preset now, before spending on the remaining 17.
2. Approve one hook take for look and voice. Keep the other two hooks for trial variants. All three are used, none is waste.
3. Batch chunks 02 to 15, then 17 to 19, in order. Save each file with the exact name in the prompt header and mark it in manifest.csv.
4. Generate B-roll B1 and B3 on a frontier model, B2 on an open model, all silent, from prompts/broll-prompts.txt.
5. Capture the four real screens S1 to S4. Never generate a spec sheet or a model listing.
6. Build number cards N1 to N3 and the cover in the editor with the exact text given.

## Settings, same for every avatar clip

- Ingredients to Video with your saved avatar as the character reference.
- Vertical 9:16, highest quality your plan allows, native audio on.
- Duration per chunk as marked in the prompt header. Do not stretch a short line to 8 seconds, dead air reads as a mistake.
- If your avatar has a locked voice or voice preset in Flow, select it on every clip and keep the voice descriptor in the prompt anyway as reinforcement.
- If your avatar wardrobe is already locked, keep it. Delete the crewneck phrase from every prompt before generating, and note the actual top color in manifest.csv so the next pack matches.

## Assembly map

- Chunk 01, winning hook: avatar full frame, headline text over the top third for the first 3 seconds.
- Chunks 02 to 03: avatar lower half, B1 desktop B-roll upper half.
- Chunks 04 to 06: avatar lower half, S1 then S2 listing captures upper half.
- Chunks 07 to 08: avatar full frame. Numbers land on the face, no insert yet.
- Chunk 09: avatar full frame, cut to B2 suitcase for the last sentence.
- Chunks 10 to 12: evidence full frame, avatar small in a corner. N1, N2, N3 cards cut against S2, S3, S4 captures, each number highlighted as spoken.
- Chunks 13 to 14: avatar lower half, B3 agent desk upper half.
- Chunk 15: avatar full frame, punch line, brief hold.
- Chunks 16 to 17: avatar full frame, hold still. Caveat beat, no B-roll.
- Chunks 18 to 19: avatar full frame, end card text "Faster 16 or older 24?" over the final hold.

Captions: burn the 3 to 7 word chunks from SCRIPT-PACK.md, timed to the generated voice, clear of the bottom interface zone. Music low under speech, added in the editor only, never generated inside a chunk.

## Reject and regenerate if

- The voice changes age, accent or energy between chunks.
- Lip movement drifts from the words, or the mouth keeps moving through a pause.
- Face, hair, wardrobe color or background shifts against chunk 01A.
- Any text, caption, logo or extra person appears in frame.
- Hands enter the frame. The prompts keep hands out on purpose.
- A number is misread. Check nineteen, twenty-four, sixteen and fourteen by ear on every take.

Two failed takes on the same chunk means shorten the line or split it, not a third identical roll.

## Credit-saver route, if needed

Generate avatar only for chunks 01, 02, 06, 09, 15, 16, 18 and 19, the hook, identity, trap, analogy, punch line, caveat and close. Cover the remaining lines with B-roll, captures and number cards under the same voice if your tooling allows voiceover from the avatar voice. The full-avatar route is the reference format, so treat this as a budget fallback, not the default.

## Posting checklist

- Trial the three hooks first where trial reels are available, same body, throwaway captions, no call to action.
- Promote the winning hook with the hero caption from SCRIPT-PACK.md.
- Re-check the 19GB, 16GB and 24GB figures against the sources on posting day.
- Disclose AI generation per platform rules. Presenter is your avatar, B1 to B3 are generated, screens are real.
- Record plays, likes, comments, hook used and duration in manifest.csv after the fixed judging window.
