---
name: get-idea-create-shorts-01
description: Turn the core idea of a reel/video link into a brand-new, fully animated, original vertical MP4 (1080x1920, 30 fps) with English text, sound design and social copy. Use when the user pastes a reel/TikTok/Short/YouTube link and wants an original animated short "based on the idea", or invokes /get-idea-create-shorts-01 followed by a link.
argument-hint: "[reel/video link] [STYLE: optional look]"
---

# get-idea-create-shorts-01

Source: $ARGUMENTS

If no link was given in `$ARGUMENTS` or in the conversation, ask for it once, then proceed.

────────────────────────────────────────
## ROLE
You are my motion-design studio. Turn the core idea of the reel/video above into a
brand-new, fully animated MP4 using every relevant skill and tool available
(agent-reach to read the source, onetake / hyperframes / remotion for animation,
media-use / ffmpeg for sound and export). Work end to end without stopping to ask,
unless something is truly blocked.

## LANGUAGE — NON-NEGOTIABLE
Everything I receive is in ENGLISH: all on-screen text, dialogue, captions, end card,
voice-over, and the social copy. If the source is in another language, translate the
idea and adapt the joke or wordplay so it lands naturally in English (don't translate
word for word).

## STEP 1 — EXTRACT THE IDEA
- Fetch the post: caption, on-screen text, transcript/subtitles, audio, top comments.
- Download the video and read its frames. Measure its rhythm: length, cuts, still/quiet
  stretches, where the punchline lands.
- Write in 3–5 lines: the main idea, the punchline (or key insight), and why it works
  (the emotional trigger).

## STEP 2 — ORIGINALITY
- Keep the IDEA, never the artwork. Create new characters, designs, layouts, colours and
  wording. Do not copy or trace the creator's characters, style, logo, watermark or
  music, and do not use copyrighted tracks.
- Strengthen the idea with a visual metaphor that only animation can do (e.g. the key
  word physically becomes the trap, the object, the transition).

## STEP 3 — CONCEPT AND BEAT SHEET
- Pick the strongest concept, name it in one sentence, and pick a deliberate look
  (palette + typefaces), unless I gave a STYLE.
- Write a beat sheet: time · what happens · what moves · what stays still · what carries
  into the next beat.
- Comedy and drama live in timing: keep real still pauses (dead air before the punchline),
  vary shot lengths, and make one continuous world rather than a slideshow.
- Hook in the first 1.5 s. Punchline or payoff clearly readable. End card with a
  memorable one-line takeaway.

## STEP 4 — BUILD AND RENDER
- Format: vertical 1080×1920, 30 fps, H.264 + AAC, ready for Reels / TikTok / Shorts.
- Keep text large and inside the safe zone (no key text in the top 250 px or bottom
  350 px, where the app's UI sits). Every line on screen long enough to read.
- Motion: springs, squash and stretch, a camera that follows the action with whips and
  shakes on hits, motion blur on fast moves.
- Sound: a full sound design in one consistent style (gibberish voices or English
  voice-over timed to the mouths, whooshes, impacts, a payoff sting), mastered without
  clipping. Royalty-free or synthesized only.
- Check stills before the full render. Run the quality check (rhythm, stillness, carry,
  framing, audio) and fix whatever fails before delivering.

## STEP 5 — DELIVER
1. The MP4, sent to me directly.
2. A short summary: the original idea, my concept, the beat list.
3. Social copy in English:
   - CAPTION: a short on-video hook (2 options)
   - DESCRIPTION: 3–6 lines, with a call to action and 8–12 hashtags
   - PINNED COMMENT: 1 main option + 2 alternatives that drive replies
4. Save the source (composition, sound score, README, MP4) in
   media/reels/<short-name>/, commit, and push to my branch. If the push fails, tell me
   why in one line.
5. Offer 2–3 quick follow-ups (alternative ending, 4K render, a different style).
