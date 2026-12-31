# Script Pack 01: The 16GB Trap

Format: hero reel, 75 to 110 seconds, vertical 1080 x 1920
Lane: local AI hardware, told as your own buying decision
Status: claims checked 2026-12-31, personal lines approved by Tolulope on 2026-12-31. Generation prompts are in FLOW-GENERATION-PACK.md and prompts/ in this folder.

## Why this story won

Score 9 of 10 under the skill rubric.

- Felt problem, 2: anyone shopping for a local AI PC right now faces this exact choice.
- Named person, 2: you are the protagonist, with a real budget and a real hunt behind it.
- Startling number, 2: a roughly 19GB model against a 16GB card, inside a $2,500 budget.
- Demo on screen, 2: the Ollama listing, the two spec sheets and a VRAM bar animation prove it visually.
- Consequence this month, 1: it changes what a buyer should purchase first, but only for this model class.

Runner-up lanes parked for later packs: clinic AI receptionist economics, and an AI engineering agent build story. Both need a demo asset confirmed before scripting, so neither beats a story we can prove today.

## Verified claims and sources

- Muse Glimmer 1.5 is Meta's open 30B model for coding and agents, takes text and images, supports up to 1M tokens of context, and is built to run on a single 24GB GPU or a 32GB Mac with 4-bit weights. Ollama listing, checked 2026-12-31: https://ollama.com/library/muse-glimmer-1.5:30b
- The default Ollama build is about 19GB. Same listing, details line.
- Apache 2.0 license. Same listing.
- RTX 5080 carries 16GB of GDDR7. ASUS and MSI spec sheets: https://www.asus.com/ie/motherboards-components/graphics-cards/tuf-gaming/tuf-rtx5080-16g-gaming/techspec/
- RTX 3090 carries 24GB of GDDR6X. NVIDIA spec page: https://www.nvidia.com/en-ph/geforce/graphics-cards/30-series/rtx-3090-3090ti
- A more compressed community build near 14.1GB exists, with a quality and headroom tradeoff. Local AI catalogue, verified 2026-12-23: https://local-ai.net/models/muse-glimmer-1-5-30b/
- Release timing in December 2026 and the 512K practical context ceiling on a 24GB card without vision offload are secondary-source claims. The script avoids both, so neither needs your sign-off.

Personal lines needing your approval:

1. "I budgeted $2,500 for an AI PC" reflects your standing cap for a complete RTX 5080 desktop. Confirm you are comfortable saying the number publicly.
2. "Staff engineer in New Jersey" is your public framing. Confirm the title, or swap in "engineer in New Jersey".
3. "Months hunting" reflects the deal watches running since October. Confirm, or soften to "weeks hunting".

## Hook variants, test these three

Variant A, number first, recommended hero hook:
"I budgeted $2,500 for an AI PC that cannot hold the AI."

Variant B, person first:
"I'm an engineer in New Jersey building a local AI server, and Meta just broke my shopping list."

Variant C, consequence first:
"If you're buying a graphics card for local AI in 2027, memory now beats speed."

Keep the body identical across variants. Only the first line and the headline text change.

## Hero script with beat timings

Target pace is about 160 words per minute, so this reads near 95 seconds. Timings are guides for the edit, not a teleprompter contract.

Beat 1, hook, 0:00 to 0:04
"I budgeted $2,500 for an AI PC that cannot hold the AI."

Beat 2, protagonist, 0:04 to 0:14
"I'm Tolulope, a staff engineer in New Jersey. For months my top target was a desktop with an RTX 5080. Fast, new, and inside my budget."

Beat 3, the turn, 0:14 to 0:30
"Then Meta released Muse Glimmer 1.5. Thirty billion parameters, open weights, built for coding and agents. It reads text and screenshots, and it runs on your own machine. Your files never leave the building."

Beat 4, mechanism, 0:30 to 0:48
"Here is the trap. Even compressed to 4-bit, the model is about 19 gigabytes. Meta built it for a 24-gigabyte graphics card, or a Mac with 32 gigabytes of memory. The 5080 I wanted? Sixteen gigabytes. The suitcase is bigger than the trunk."

Beat 5, proof, 0:48 to 1:04
"Watch the numbers. Ollama lists the download at 19 gigabytes, target hardware 24. The 5080 spec sheet says 16. And the older RTX 3090, from 2020, carries 24. The older card fits the new model. The new card does not."

Beat 6, stakes, 1:04 to 1:18
"This is where local AI is going. Agents that see your screen, read your documents, and work offline. But none of that matters if the model cannot fit in memory first. Fit is the gate. Speed is second."

Beat 7, caveat, 1:18 to 1:34
"The honest part: the 5080 is still the faster card, and it runs smaller models beautifully. A tighter squeeze of Glimmer exists near 14 gigabytes, but you trade quality and breathing room. This is about one model class, not every workload."

Beat 8, close, 1:34 to 1:44
"So for 2027, which would you buy? The faster 16, or the older 24? Tell me below, because I still have to choose."

## On-screen text

Headline text, first 3 seconds, per variant:
- A: "$2,500 PC. AI doesn't fit."
- B: "Meta broke my shopping list"
- C: "Memory beats speed"

Caption chunks, 3 to 7 words, timed to speech:
"I budgeted $2,500" / "for an AI PC" / "that cannot hold the AI" / "I'm Tolulope" / "staff engineer in New Jersey" / "my top target was" / "an RTX 5080 desktop" / "then Meta released" / "Muse Glimmer 1.5" / "30 billion parameters" / "open weights" / "built for coding and agents" / "reads text and screenshots" / "runs on your own machine" / "here is the trap" / "compressed to 4-bit" / "still about 19 gigabytes" / "built for a 24GB card" / "or a 32GB Mac" / "the 5080 I wanted" / "16 gigabytes" / "suitcase bigger than the trunk" / "watch the numbers" / "19GB download" / "24GB target" / "5080 spec sheet: 16" / "RTX 3090 from 2020: 24" / "older card fits" / "new card does not" / "agents that see your screen" / "work offline" / "fit is the gate" / "speed is second" / "the honest part" / "5080 is still faster" / "smaller models, beautifully" / "a 14GB squeeze exists" / "trade quality and headroom" / "faster 16 or older 24" / "I still have to choose"

Evidence inserts, highlight the spoken number on each:
- Ollama listing header showing 24GB GPU target, then the 19GB details line.
- RTX 5080 spec line showing 16GB GDDR7.
- NVIDIA RTX 3090 memory line showing 24GB.

## Shot list and generation prompts

Locked presenter look for every avatar chunk: your Google Flow avatar, solid deep green crewneck, plain warm gray background, chest-up framing, eye line straight to camera, soft window light from camera left, no logos, no text in frame. Generate each beat as its own chunk. Regenerate any chunk with lip drift or eye-line breaks.

Shot 1, beat 1, avatar full frame. Headline text over the top third. Slight push-in.
Flow prompt: presenter delivers the hook line to camera, small head shake on "cannot", confident, no hand gestures.

Shot 2, beat 2, avatar lower half, B-roll upper half.
Frontier B-roll prompt: cinematic close-up of a modern gaming desktop with a glowing graphics card on a desk at night, shallow depth of field, slow dolly in, photorealistic, vertical 9:16, no readable brand logos, no text.
Fallback still: a clean product-style image of a desktop tower.

Shot 3, beat 3, avatar lower half, real screen upper half.
Capture: Ollama Glimmer listing, header and highlights. Scroll slowly. Do not generate this screen.

Shot 4, beat 4, avatar full frame, then split for the analogy.
Open model B-roll prompt: simple 3D animation of an oversized suitcase failing to fit into a small car trunk, clean studio lighting, plain background, vertical 9:16, no text.
Keep this clip short. It is the one laugh in the piece.

Shot 5, beat 5, proof beat, presenter small in corner, evidence full frame.
Build three number cards in the editor instead of generating them: "19GB model", "16GB RTX 5080", "24GB RTX 3090". Animate a VRAM bar filling past the 16GB line, then fitting inside the 24GB line. Cut to the real spec lines between cards.

Shot 6, beat 6, avatar lower half, B-roll upper half.
Frontier B-roll prompt: over-the-shoulder shot of a person at a home desk, screen showing a code editor and a document side by side, evening light, photorealistic, vertical 9:16, screen content blurred enough that no text is readable.
Label generated footage in the caption if any viewer could read this as your real desk.

Shot 7, beat 7, avatar full frame, hold still. No B-roll. This is the trust beat, so let it breathe.

Shot 8, beat 8, avatar full frame. End card text: "Faster 16 or older 24?" Hold the last frame for one second so the question is readable with sound off.

Cover: your avatar, deep green top, three words maximum. "16GB TRAP" with a small "19GB model" tag. No collage.

## Caption, hero version

The 16GB Trap

I budgeted $2,500 for a local AI desktop built around an RTX 5080. Then Meta released Muse Glimmer 1.5, a 30B open model for coding and agents that needs about 19GB even compressed, built for a 24GB card or a 32GB Mac. The 5080 has 16GB. The older RTX 3090 has 24GB, so the older card fits the new model and the new card does not. The 5080 is still faster for smaller models. Fit is the gate, speed is second.

Faster 16 or older 24? Tell me below.

Alternate caption ending, only after a DM delivery flow exists:
Comment VRAM and I will send my one-page fit checklist.

## Lead magnet, ready to deliver

VRAM Fit Checklist, one page:
- Name the model class first, then the card. Never shop by speed alone.
- Check the compressed download size, then add headroom for context and the vision encoder.
- 16GB cards suit smaller models and fast iteration. Expect squeezes at 30B.
- 24GB cards are the current sweet spot for 30B-class local agents.
- 32GB or more unified memory suits long context, at lower token speed.
- Verify every number on the model listing and the card spec sheet before paying.

## Trial variant plan

- Post the three hook variants as trial reels where available, same body, same cover style, throwaway captions with no call to action.
- Change nothing else between variants. Judge after a fixed window you set, on plays and likes per play.
- Promote the winning hook to the hero cut with the full caption above. Record the losing hooks in this folder.

## Assembly and quality check

- Edit at 1080 x 1920. Voice first, presenter second, proof inserts third, captions fourth, headline text fifth, music low under speech.
- Export a clean master and a captioned master into this folder.
- Watch muted. The story must read from captions, number cards and inserts alone.
- Watch at phone size. Every spec line must be legible.
- Re-check the three numbers against the sources above on posting day. Model builds change.
- Disclose AI generation per platform rules, since the presenter is your avatar and two B-roll shots are generated.
