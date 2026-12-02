# Burstiness and Perplexity: The Theory, With Worked Examples

Every AI detector on the market, whatever else it layers on top, starts from two measurements. Understand them and the rules in this skill stop being superstition.

## Perplexity: word-level surprise

Perplexity measures how predictable each next word is. A language model literally works by picking probable next words, so its output is smooth, expected, low-perplexity. Humans surprise: odd-but-apt verbs, specific nouns, personal details no model would predict. Published detector benchmarks put typical human writing around 80-100 perplexity units and raw GPT output around 20-30. Treat the numbers as directional, not gospel; the principle is what matters.

The crucial subtlety: perplexity rises through SPECIFICITY, not through exotic vocabulary. "Our sesquipedalian platform obviates lacunae" is high-perplexity and terrible; it reads as a thesaurus accident and trips classifiers on other signals. What actually reads human is concrete, lived detail.

**Low perplexity (every word is the expected next word):**
> "Our platform helps businesses streamline their workflow and boost productivity."

**High perplexity (the same claim, carried by specifics):**
> "Our software killed the Tuesday status meeting at a 40-person roofing company in Ohio. That's the pitch."

"Tuesday," "roofing," "Ohio," and "40-person" are all low-probability, high-truth word choices. No model predicts "roofing" there. A person who watched it happen does. This is why the rewrite pass demands real numbers and real stories from the user instead of invented ones: truth is the cheapest source of surprise.

## Burstiness: rhythm-level variance

Burstiness measures variation in sentence length and structure. Humans spike and dip. AI holds a tempo. Benchmarks: human writing roughly 0.6-1.2, raw AI output roughly 0.2-0.4.

You do not need the math. You need the sentence-length map.

## Worked example A: fixing burstiness

**BEFORE (AI draft). Sentence lengths: 13, 15, 17, 14, 14. Flat as a metronome.**

> "Email marketing remains one of the most effective channels for reaching customers today. Businesses that invest in email consistently see higher returns than social media efforts. The key to success is building a list of engaged subscribers who want your content. Sending regular newsletters keeps your brand at the front of subscribers' minds. Over time, this consistent communication builds trust that converts readers into buyers."

**AFTER (same content, human rhythm). Sentence lengths: 3, 26, 4, 3, 5, 31.**

> "Email still wins. Social gets the hype, but the money shows up in the inbox, and on every list I've built the returns beat our social spend without breaking a sweat. The catch? You need volunteers. Not a scraped list, a real one. Send those people something worth reading every single week and trust compounds quietly until the day a stranger replies, 'Okay, I'm in. Where do I pay?'"

What changed: a 3-word open beside a 26-word sprawl. A one-word question. A fragment. A quoted human moment. Same argument, five times the pulse.

## Worked example B: fixing perplexity

**BEFORE:**
> "AI tools can significantly enhance your content creation process and help you achieve better results."

**AFTER:**
> "Claude wrote my last 14 sales emails. I rewrote maybe a third of each one, and the campaign did $61,400 against a list of 9,200 people."

Unrounded numbers ($61,400, not "$60K+"), a named tool, an admission ("I rewrote maybe a third") that no hype machine would volunteer. Admissions against interest are one of the strongest human signals in existence, in copy and in courtrooms alike. Note: those specifics must come from the user's real life. Ask for them. Never invent them.

## Worked example C: the full treatment

**BEFORE (147 words of pure slop; count the tells):**

> "In today's fast-paced digital landscape, leveraging AI for your marketing can be a game-changer. It's important to note that businesses that fail to adapt risk being left behind. AI tools can streamline your workflow, boost your productivity, and elevate your content strategy. But here's the thing nobody talks about: not all AI content is created equal. Low-quality content can damage your brand. Generic content can erode trust. Robotic content can drive customers away. The key is finding the right balance. By combining AI efficiency with human creativity, you can unlock unprecedented results. Whether you're a seasoned marketer or just starting out, the possibilities are endless. In conclusion, AI isn't just a tool. It's a paradigm shift that will transform how we approach content creation. The future belongs to those who embrace it."

Tell inventory: fake-time opener, "leveraging," "game-changer," throat-clearer, "streamline/boost/elevate" triad, announcer move, a fragment drumroll ("Low-quality... Generic... Robotic..."), "unlock unprecedented," "whether you're X or Y," "possibilities are endless," "In conclusion," a "isn't just X, it's Y" pivot, "paradigm shift," "embrace." Nineteen-plus tells. Sentence lengths nearly uniform.

**AFTER (same argument, human):**

> "AI can write your marketing faster than any freelancer you've ever hired. It can also wreck your brand in about six weeks flat.
>
> I've watched both happen. A client shipped 40 unedited AI posts in March and organic traffic fell off a cliff (readers can smell a robot, and Google can too). Another client used the same tool, spent twenty minutes editing each piece into her own voice, and grew.
>
> The tool was never the variable. The editing was.
>
> So use AI. Seriously, use it, the speed is real. Just don't publish a single word you wouldn't say out loud to a customer standing in front of you."

What fired: real stakes replace hype, a specific micro-story replaces "businesses that fail to adapt," one clean two-sentence thesis replaces the pivot-and-paradigm closer, sentence lengths swing from 6 words to 30, one parenthetical aside, zero banned words. (In a live edit, the micro-story must be the user's true story; this one is illustrative.)

## The two traps

**Trap 1: thesaurus weirdness.** Swapping common words for rare ones raises perplexity the wrong way. Readers feel strain, and classifiers trained on "humanizer" output flag it. Surprise must come from meaning (specifics, opinions, admissions), never from vocabulary contortion.

**Trap 2: the alternating metronome.** Short-long-short-long is still a pattern. So is ending every paragraph with a fragment. Genuine burstiness is irregular: two long sentences might sit together, then three short ones, then one enormous one. When in doubt, read aloud; your breath finds the fake rhythm before your eyes do.

**A note on imperfection.** Casual grammar (starting with And, ending on a preposition, a sentence fragment) is human. Typos and factual sloppiness are not "humanizing," they are just errors, and in sales assets they cost money. Informal is the goal. Broken is not.
