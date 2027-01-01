# TIRAGE Commercial: Audit and Agent Brief

Prepared 2027-01-01 from the first cut (24.5s, 720 x 1280). Part 1 is the audit. Part 2 is the brief to hand your agent verbatim. The brief is written so the agent cannot guess: every shot, line, prompt, rule and reject gate is specified.

---

# PART 1: AUDIT OF THE FIRST CUT

## What already works, keep it

- The presenter. Same woman, same cream knit, same warm living room across every live shot. Face, hair and wardrobe hold. This continuity is the asset, do not regenerate her from scratch.
- The hook idea. "$2,000 couch" is a real felt problem with a startling number. That is the right opening claim.
- Native vertical, clean generation, no warped hands in the reaction shot, warm consistent grade in the live footage.

## The imperfections, timestamped

1. **0.0 to 5.6s, hook text duplicated and frozen.** The same claim sits at the top and the bottom for the full first shot. The viewer reads it in one second, then waits. Captions must move in 3 to 7 word chunks synced to speech. Headline text lives for the first 3 seconds only, in one place.
2. **0.0 to 2.1s, no eye contact.** She looks down at the phone for two seconds before addressing camera. The hook claim must land face-to-camera in the first second. Scrolling is B-roll, not the open.
3. **Story logic breaks.** The fear is buying a couch that does not fit, but her room already has a couch in it, and the product shown restyles the room rather than testing a couch in it. Pick one promise and prove that one. This brief picks: see your actual room restyled before you spend.
4. **5.6 to 9.1s, the phone never shows the product.** Generic camera UI while she pans. The mechanism, one photo in, pick a style, is never seen happening. No tap, no upload, no style selection.
5. **9.1s, the proof room is not her room.** The app card shows a different space entirely: different windows, gray sectional, different art. At 18.2s she says "thats your room" over a room that visibly is not hers. This is the single biggest quality killer. In the reference format, the proof insert is literal evidence. Here the evidence contradicts the claim.
6. **9.1 to 11.9s, caption covers the call to action.** "one photo in." sits on top of the "see it in your room" button. Text layers were never checked against each other.
7. **43 percent of the runtime is static cards.** App card 2.8s, restyle card 2.8s, end card 4.9s. The end card alone holds nearly 5 seconds with nothing moving or spoken. Reference-format reels never stop: presenter, proof and captions keep moving, end card is 2 seconds maximum.
8. **11.9 to 15.4s, reaction overacted and overheld.** Wide eyes and hand to mouth for 3.5 seconds with no new information. Reaction is a 1 second beat, then proof continues.
9. **18.2s, phone screen shows a generic profile page**, not her restyled room, and the caption "thats your room." is missing its apostrophe.
10. **Brand arrives at 9.1s.** TIRAGE is invisible for the first third. Brand or product name belongs in the first 5 seconds, spoken or on screen.
11. **End card copy does not close.** "your room, printed true" is unclear, "3D room walk" is never explained or shown, and a song credit sits on the closing frame. One call to action, plain words, nothing else.
12. **720p master.** Acceptable for a test, not for the hero. Generate and export at the highest resolution the plan allows, 1080 x 1920 target.

Root cause: the agent was given a vibe, not a job. No single promise, no continuity rule for the room, no caption system, no timing budget, no reject gates. Part 2 fixes that.

---

# PART 2: THE BRIEF, HAND THIS TO YOUR AGENT

## The job

Produce a 32 to 38 second vertical commercial for TIRAGE, a tool that restyles a photo of your actual room in a chosen style. [VERIFY 2027-01-01: Google sign-in was required in a live session, so do not claim no signup unless the owner confirms a guest path.] The viewer must believe one thing by the end: that is her real room, restyled, in seconds. Every decision serves that belief. If a shot does not build it, cut the shot.

Audience: renters and new homeowners about to spend real money on furniture. Tone: a friend showing you something that just worked, not an announcer.

## Non-negotiable rules

1. **One room.** The room she photographs, the room in the app, and the restyled room are the same room: same windows, same sofa position, same bookshelf, same plants. Generate the restyle from her room frame, never from a stock room. If the restyled room does not match, the take is rejected, no exceptions.
2. **One promise.** See your actual room restyled before you spend. The $2,000 couch is the stakes, not a second product claim.
3. **Proof is shown, not described.** Photo taken, style tapped, room transforms in place with a before/after slider or match cut from the identical camera angle.
4. **Captions move.** 3 to 7 words per chunk, synced to speech, lower third, clear of the bottom interface zone. Headline text once, top third, first 3 seconds. No caption ever overlaps a button or another text layer.
5. **Nothing static over 2 seconds.** No frozen app cards. The app is shown in her hand or as a split-screen insert while she keeps talking.
6. **Brand by second 5.** TIRAGE spoken or on screen inside the first 5 seconds.
7. **One call to action.** Join the list, first 100 get a free 3D room walk, link in bio. End card 2 seconds, then out.
8. **Continuity bible, locked across every generation:** same woman, voluminous dark curls, gold hoops, cream chunky knit sweater; same warm living room, window left, monstera, wooden bookshelf right; same black smartphone; warm afternoon light. Paste this block verbatim into every Flow prompt, change only action and dialogue.

## Script and shot list

Dialogue chunks are sized for 4, 6 or 8 second Flow generations, 18 words or fewer each, numbers spelled out for the voice.

**Shot 1, 0:00 to 0:04, hook, presenter full frame, eye contact from frame one.**
She says: "Before you spend two thousand dollars on a couch, see your room first."
Headline text, top third, gone by 0:03: "Before you spend $2,000 on a couch"
Flow prompt: continuity block + "She looks straight into camera, slight head shake on the word before, holding a smartphone low in one hand. She says the line. No on-screen text, no captions, no logos generated in frame."

**Shot 2, 0:04 to 0:08, problem, split screen: presenter lower half, couch listing on her phone upper half.**
She says: "I almost bought this sectional. Then I photographed my actual living room."
Insert: real product listing style capture or editor-built listing card with a $2,000 price. Never a generated fake storefront with readable fake text.

**Shot 3, 0:08 to 0:14, mechanism, over her shoulder, phone in hand, her real room behind it.**
She says: "One photo into Tirage. Pick a style. Watch this."
Action: she raises the phone, taps once, the style chips boho, midcentury, traditional, memphis are visible on the phone screen at readable size, her thumb taps boho. The phone screen is an editor-composited insert, not model-generated UI.

**Shot 4, 0:14 to 0:20, proof, full-frame room, identical camera angle to the photo she took.**
No dialogue for the first second. Before/after slider wipes across her actual room: same windows, same sofa, boho restyle lands in place, cushions, throw, wall hanging, coffee table change, architecture does not.
She says, voiceover: "Same room. Same windows. That is my sofa, restyled."
Reaction insert, 1 second maximum, small smile, not wide eyes.

**Shot 5, 0:20 to 0:26, range, split screen: presenter lower half, room upper half.**
She says: "Midcentury. Traditional. Memphis. Four rooms, one photo. [Do not add a no-signup claim; sign-in gate unverified.]"
Action: room restyle swaps on each word, same angle every time. Each swap is a hard cut on the word, no morphing furniture.

**Shot 6, 0:26 to 0:31, honest beat, presenter full frame.**
She says: "It will not measure your doorway. But it kills the guessing."
Note to agent: verify this limit claim with the product owner before generation. If unconfirmed, replace with: "The couch can wait until the room says yes."

**Shot 7, 0:31 to 0:36, close, presenter full frame, phone showing her restyled room held beside her face.**
She says: "First hundred on the list get a free 3D room walk. Link in bio."
End card, final 2 seconds only: TIRAGE, "See your room before you spend.", "Join the list, link in bio". Nothing else on the card. No song credit.

## Audio

- Her voice carries every line, continuous, conversational, no announcer read. Same voice descriptor in every prompt.
- Music low under speech, added in the edit, never generated inside a chunk. Duck it under the proof beat so the slider moment breathes.
- One soft tap sound on the style selection, one soft whoosh on the slider. No other effects.

## Text system

- Headline: bold white, top third, first 3 seconds only.
- Captions: bold white on a dark bar, 3 to 7 words, synced, lower third above the interface zone. Correct punctuation, apostrophes included.
- Style chips and app UI: editor-built or real captures at phone-readable size. Never model-generated text.
- Brand wordmark appears at shot 3 on the phone, and on the end card. Nowhere else needed.

## Reject gates, regenerate if any fail

- Restyled room architecture differs from her room in windows, sofa position or shelving.
- Face, hair, sweater, phone or lighting shifts between shots.
- Any generated text, fake UI, logo or extra person appears in frame.
- Caption overlaps a button, chip or headline. Caption chunk over 7 words or out of sync.
- Any static hold over 2 seconds. Reaction over 1 second. End card over 2 seconds.
- Brand not present by second 5. More than one call to action.
- A number is misread, or the doorway line ships unverified.

## Deliverables

1. Hero cut, 32 to 38 seconds, 1080 x 1920, captioned and clean versions.
2. Three hook variants for trial testing, body identical: number first as scripted; person first, "I almost returned a two thousand dollar couch. Then I tried this."; consequence first, "Your room already knows if that couch works. Ask it first."
3. Cover frame: her face, phone showing the restyled room, text "SEE YOUR ROOM FIRST".
4. A manifest of every generation: shot, prompt used, take kept, reject reason for the rest.

## Iteration protocol

Generate shots 1, 4 and 7 first. Shot 4 is the whole commercial: if the same-room proof does not convince, fix that before generating anything else. Change one variable per revision, hook or proof or close, never all three. Judge trial variants on completion rate and profile taps, not likes.

---

# ADDENDUM 2027-01-01: WHY CUT 2 STILL FAILED, AND THE PRODUCTION ARCHITECTURE

Cut 2 fixed the same-room proof, brand timing and caption chunking. It still failed the end phone screen (blurred blank screen held for about 7 seconds), kept a static app card with a caption over the button and a "no signup" line that a live Google sign-in contradicts, and held a silent smiling presenter for roughly 4 seconds mid-close.

Root cause: the agent is being asked to make the video model do three different jobs. Split them.

1. **Flow generates people and rooms only.** Presenter, dialogue, room restyles from the same room frame. Phone screens in generated footage are blank, dark or turned away. Never prompt Flow for legible UI, app screens or text. It will blur or invent them every time, no matter how the prompt is worded.
2. **The editor composites every screen.** Real app captures, or the restyled room still, are tracked into the phone in the edit (ffmpeg, AdaL, CapCut). Generate the presenter holding the phone steady, screen facing camera, slight movement only, then composite. Proof of method: tirage-cut2-phone-fixed.mp4, boho room composited into the end phone screen with a tracked overlay.
3. **The agent QCs frames against the reject gates before delivering.** Extract frames at every cut, check same-room match, caption overlaps, static holds, claim accuracy. A cut that fails a gate is not delivered as finished.

Context rule: the tirage-ios repo is product code. Its branches and PRs describe app features, not commercial assets, claims or screens. The agent needs this brief plus real screen captures in hand. Paraphrasing the brief through chat messages loses the gates, and the model fills the gaps with invention.
