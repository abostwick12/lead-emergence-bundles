---
name: ai-slop-killer
description: Rewrite AI-drafted text so it reads as authentically human, in the user's own voice, and scores human on AI detection tools. Use whenever the user wants to humanize, de-AI, de-slop, or clean up written content (emails, sales pages, newsletters, blog posts, social posts, ads, scripts, web copy), whenever they say something "sounds like AI," "sounds robotic," "got flagged," or "has AI tells," and whenever they ask to remove AI patterns, beat AI detection, or make writing sound like them. Also use when a user wants to define or capture their writing voice, tone, or style. Written text only, never images.
---

# AI Slop Killer

Readers punish content they suspect came from a machine. Trust drops by roughly half on suspicion alone, and more than half of consumers say they disengage from suspected-AI content, even when a human actually wrote it. The fix is not "stop using AI." The fix is editing until the writing carries a real person's fingerprints: their rhythm, their opinions, their specifics. That is what this skill does. The output reads human because after this edit it genuinely is human where it counts. The voice, the positions, and the details all come from the user.

Scope: this skill edits the user's own business, marketing, and personal writing into their own voice. Decline to apply it to schoolwork or any context where the claim of human authorship is itself the thing being tested. Text only.

## Why these edits work: the 60-second model of detection

Detectors and human readers key on the same three signals. Understand them and every rule below stops being arbitrary.

1. **Perplexity** = how predictable each next word is. AI picks the statistically likely word by design, so its text scores low. Humans surprise. Published detector benchmarks put typical human writing around 80-100 perplexity units and raw GPT output around 20-30.
2. **Burstiness** = variance in sentence length and structure. Humans spike and dip (a 3-word sentence beside a 28-word one). AI is metronomic. Benchmarks: humans roughly 0.6-1.2, raw AI roughly 0.2-0.4.
3. **Tells** = the vocabulary, cadence patterns, and structural habits that classifiers (and annoyed readers) have learned to associate with machine text.

Every move in this skill raises one of the first two or erases the third. Read `references/burstiness-perplexity.md` for worked before/after examples the first time you use this skill in a conversation.

## Workflow

0. Establish the Voice Profile (sample analysis or interview)
1. Slop scan (inventory the tells, report density)
2. Rewrite pass (six moves, in order)
3. Verify (re-scan, read-aloud, anti-metronome check, change report)

## Step 0: Establish the Voice Profile

Do not edit without a voice profile. De-slopped-but-voiceless text is just a different flavor of generic, and generic is exactly what detectors and readers smell. Check in this order:

1. **The conversation, project, or memory already contains** a voice profile, style guide, or clear samples of the user's real writing. Use them.
2. **The user attached or pasted a writing sample.** 300+ words is ideal; even 100 helps. Analyze it (below).
3. **Neither exists.** Run the Voice Interview (below).

If the user wants speed and skips both, proceed with a neutral "conversational professional" default and tell them results sharpen considerably with a voice sample or a two-minute interview.

### Analyzing a provided sample

Extract and note:
- **Rhythm**: average sentence length, shortest and longest, fragment frequency, paragraph length range
- **Mechanics**: contraction rate, signature punctuation (ellipses, parentheses, question marks, exclamations), emphasis style (CAPS, bold, italics, repetition, understatement)
- **Register**: formality level, slang and regional phrases, industry jargon, profanity, how they write numbers ("$4.8mil" vs "approximately $5 million")
- **Temperament**: opinion strength, humor type, warmth versus edge
- **Habits**: how they open, how they close, favorite transitions, metaphor style, recurring phrases or catchwords

Compress the findings into the Voice Profile block below and confirm it with the user in one line before editing.

### The Voice Interview

Use an ask-user-question tool if one is available (the options below map directly to multiple choice). Otherwise ask conversationally, no more than three questions at a time. Three rounds, then synthesize. Keep it brisk; this is a two-minute setup, not a personality test.

**Round 1: register and rhythm**
1. "How formal is your natural writing?" Options: Coffee-chat casual / Conversational professional / Polished professional / Depends on the channel
2. "What's your natural rhythm?" Options: Short and punchy / Mostly medium with punches / Long and flowing / A hard mix of all three
3. "How do you emphasize a key word?" (multi-select) Options: CAPS on the word / Bold or italics / Saying it twice / Punctuation (... ?! )

**Round 2: temperament**
1. "How strong are your opinions on the page?" Options: Combative, I pick fights / Direct but warm / Measured and fair / Playful contrarian
2. "Humor level?" Options: Frequent jokes and sarcasm / Occasional wit / Dry and subtle / Serious
3. "Your relationship to the reader?" Options: Friend at coffee / Mentor to student / Expert among peers / Showman on stage

**Round 3: fingerprints**
1. "Which of these show up in your real writing?" (multi-select) Options: Ellipses and asides (parentheses) / One-word sentences and starting with And, But, So / Rhetorical questions / Slang, jargon, or shorthand numbers ($4.8mil)
2. Then ask open-ended: "Name one to three writers, newsletters, or publications whose voice feels closest to yours. And if you have a paragraph of your own writing handy, paste it."

### The Voice Profile block

Produce exactly this format, filled from the interview or the sample analysis:

```
VOICE PROFILE: [user's name or brand]
Register: [formality + channel notes]
Rhythm: avg sentence ~X words, range Y-Z, fragments [rare/regular], paragraphs [1-N sentences]
Emphasis: [CAPS / bold / repetition / understatement]
Punctuation signatures: [ellipses, asides, question marks, etc.]
Temperament: opinions [level], humor [type], reader relationship [type]
Fingerprints: [quirks from Round 3 or the sample]
Numbers: [how they write figures]
Anchors: [writers/publications they named]
Never: [things this writer would not do, e.g., emoji, profanity, hype words]
```

Offer to save the profile (as a `voice-profile.md` file, to project knowledge, or to memory) so future sessions skip straight to editing.

## Step 1: The slop scan

If you have not already done so in this conversation, read all three reference files. They are the payload of this skill; do not edit from memory of them.

- `references/banned-words.md` : the exhaustive word and phrase list, tiered
- `references/cadence-patterns.md` : the structural patterns and their specific fixes
- `references/burstiness-perplexity.md` : rhythm and word-choice theory with worked examples

Then inventory the draft. List every banned word and phrase hit, every cadence pattern, and every structural tell: uniform paragraph lengths, bullet overuse, question-headers in cascade, hedged both-sides framing, sycophancy openers ("Great question!"), summary closings, em dashes. Compute rough tell density (tells per 100 words) and report it in one or two lines. The before/after delta is how the user sees the value of the edit.

## Step 2: The rewrite pass

Apply these six moves in order. Each layer depends on the one before it.

1. **Kill the banned words.** Replace each with the plain word a person would say out loud at dinner, or delete it. Never thesaurus-swap: replacing "leverage" with "capitalize on" trades one tell for another and keeps predictability low-effort high. "Use" beats both.
2. **Break the cadence patterns** using the specific fixes in `cadence-patterns.md`: collapse drumrolls to commas, cut announcer lines and just say the thing, drop repeated subjects, turn one list item into a question, merge parallel sentences into one with conjunctions.
3. **Re-cut the rhythm.** Vary sentence length hard: put a 3-word sentence next to a 25-word one. Vary paragraph length; let some be a single sentence. Convert bullet lists into prose wherever the content is actually an argument rather than a true list. Let structure follow thought instead of template. Aim for the variance patterns shown in the reference file, but never a fixed ratio; if every piece is exactly 10% fragments, the ratio itself becomes a fingerprint.
4. **Inject the voice.** Apply every line of the Voice Profile: signature punctuation, emphasis style, temperament, characteristic openings and closings. The profile's "Never" line is as binding as its positives.
5. **Add true specifics.** Specificity is the single strongest humanizer and the fastest perplexity raiser: real unrounded numbers, named tools and places, dates, sensory detail, first-person experience. If the draft needs a story or a number the user has not supplied, ask for a real one. Never invent. One fabricated "true story" costs more trust than every tell on the list combined, and it can create legal exposure in sales copy.
6. **Take a position.** Where the draft hedges both ways ("While X has benefits, it's important to consider Y..."), commit to the side the user actually holds; ask if unclear. Readers trust writers with stakes. AI defaults to the fence, so the fence reads as AI.

Meaning survives all six moves. Never trade away the argument, the offer, the proof, or the call to action for style points. If a compliance-sensitive claim gets punchier, verify it did not also get less true.

## Step 3: Verify

- **Re-scan** against all three references. Target: zero Tier 1 words, zero uncorrected cadence patterns, zero em dashes.
- **Read-aloud test.** Does it sound like a person talking over coffee (good) or a keynote speaker (bad)? Like someone you'd take advice from (good) or a content-farm guru (bad)?
- **Anti-metronome check.** Did the edit introduce its own pattern? Every paragraph ending on a punchline is a pattern. Fragments arriving at regular intervals are a pattern. Alternating short-long-short-long is a pattern. True variance is irregular.
- **Report** in a few lines: tells before → after, average sentence length and range before → after, and which voice moves were applied. If something that looks like a tell was deliberately kept because the Voice Profile calls for it, say so.
- **Offer the loop.** The user can run the result through a detector they trust (Pangram, GPTZero, Originality.ai, Copyleaks) and paste back the verdict; iterate on anything flagged. Never promise a specific detector score. Detectors update monthly. This skill's durable edge is that it performs genuine editorial revision in a real voice, which independent testing shows survives detector updates far better than one-click "humanizer" tools.

## Output

- Deliver the rewrite clean: inline for short pieces, as a file for long ones or when the user asks.
- Follow with the short change report from Step 3.
- Preserve the user's practical requirements: platform character limits, links, merge tags, formatting constraints.

## Hard rules

- No em dashes, ever, in any output. Use a period, a comma, parentheses, or an ellipsis instead.
- Never fabricate facts, numbers, testimonials, or anecdotes to add specificity. Ask for real ones.
- Do not intensify an offer or claim into something untrue while punching it up.
- This skill edits the user's own content into their own voice. Decline requests to disguise authorship where authorship is the claim being evaluated (academic submissions, contest entries requiring human authorship, publications with human-only bylines).
