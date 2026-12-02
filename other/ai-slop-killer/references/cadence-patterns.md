# Cadence Patterns: The Structural Tells and Their Fixes

Word lists catch amateurs. Cadence catches everyone else. These are the sentence-level and paragraph-level patterns that AI produces reflexively because they are statistically rewarded structures. Human readers feel them as "off" even when they cannot name them, and detector classifiers are trained on exactly these shapes.

Master rule: parallel structure is a spice, not a base. Budget at most 1-2 deliberate parallel constructions per piece, and only where they earn their punch. Everything else gets rewritten using the five universal fixes: collapse to commas, drop repeated subjects, convert one item to a question, merge with conjunctions, or replace with a parenthetical aside.

---

## 1. The Fragment Drumroll

AI stacks 3-4 punchy fragments in parallel, building to a kicker. Metronomic and instantly recognizable.

BAD: "Generating real revenue. Serving real customers. Shipping real products."
BAD: "One person. Zero employees. $10M in revenue. Three months."
BAD: "Not projected. Not 'on track to.' Actually running at $10M."

Why AI does it: short parallel fragments score as "punchy" in training data, so the model deploys them everywhere.

Fix: collapse to a single sentence with commas, or keep ONE fragment and absorb the rest.
GOOD: "Real revenue, real customers, real products shipping every week."
GOOD: "One person, zero employees, three months. $10M."

## 2. The Announcer Move

AI announces its insight before delivering it. The herald before the punch.

BAD: "Here's what no one is talking about."
BAD: "But here's the part that changes everything."
BAD: "Let me say it differently so it lands."

Why AI does it: engagement-bait framing is heavily represented in its training data.

Fix: delete the announcer line entirely. Start with the actual point. If the insight is strong it needs no herald; if it needs a herald it is not strong.
GOOD: [the insight itself, stated plainly, first]

## 3. The Negation Drumroll

BAD: "Not someday. Not eventually. This year."

Fix: collapse to commas and let emphasis (per the Voice Profile) do the work.
GOOD: "Not someday, not eventually. This year."

## 4. The "That's Not X. That's Y." Pivot

BAD: "That's not marketing. That's manipulation."
BAD: "This isn't a tool. It's a teammate."

Why AI does it: the binary pivot is the single most overused rhetorical shape in LLM output, including the inflation variant "X isn't just a tool, it's a philosophy."

Fix: use it at most once per piece as THE thesis, or rewrite as one sentence.
GOOD: "Call it marketing if you want; it works like manipulation."

## 5. The Triple Negation Thesis

BAD: "This is not about cost. This is not about speed. This is about trust."

Fix: collapse the first two negations.
GOOD: "The real story isn't cost or speed. It's trust."

## 6. The Metronomic "You" List

Six or more consecutive sentences starting with "You" + verb.

BAD: "You keep bad clients. You stay in bad markets. You work weekends. You skip vacations."

Fix: vary with questions, dropped subjects, and merges.
GOOD: "Bad clients? You keep them. Bad markets? You stay. Weekends get worked, vacations get skipped."

## 7. The "Without X... Without Y... Without Z..." Setup

BAD: "Without a plan, you drift. Without data, you guess. Without tools, you stall."

Fix: break the third item with a question or fold all three into one sentence.
GOOD: "Without a plan you drift, without data you guess. And without tools? All talk, no action."

## 8. The "More X. More Y. More Z." Escalation

BAD: "More leads. More sales. More freedom."

Fix: embed in a sentence.
GOOD: "...which means more management, more complexity, and more overhead."

## 9. The "Some Are X. Some Are Y." Enumeration

BAD: "Some are e-commerce brands. Some are agencies. Some are SaaS companies."

Fix: collapse to a comma list.
GOOD: "E-commerce, agencies, content businesses, SaaS."

## 10. The "I'm Not X. I'm Not Y." Reversal

BAD: "I'm not a guru. I'm not a coach. I'm a practitioner."

Fix: collapse the negations into one clause before the positive flip.
GOOD: "I'm no guru or coach, just a practitioner who ships."

## 11. The "Verb People" Drumroll

BAD: "Hire people. Manage people. Pay people. Train people."

Fix: pronouns after first mention.
GOOD: "Hire people. Manage them, pay them, fire them, train the new ones."

## 12. The Binary Thesis Closer

BAD: "The old model rewarded volume. The new model rewards trust."

Fix: fine ONCE as the piece's thesis statement. Kill every other instance.

## 13. The Rule-of-Three Reflex

AI groups everything in threes: "clarity, confidence, and control," "faster, cheaper, and easier."

Why AI does it: triads are the most rewarded list shape in rhetoric, so the model defaults to them for every enumeration.

Fix: break the count. Use two items, or four, or one strong one. Save a triad for the single place it earns its rhythm.
GOOD: "clarity and control" / "faster and much, much cheaper"

## 14. The Balanced Hedge

BAD: "While AI tools offer significant benefits, it's important to consider potential drawbacks."
BAD: "There are pros and cons to every approach."

Why AI does it: models are trained to be evenhanded. But readers hire writers for judgment, not surveys.

Fix: commit to the position the user actually holds (ask if unclear), then acknowledge the exception in one clause, not one paragraph.
GOOD: "Buy the tool. Yes, the learning curve is real, and it's still worth it by week two."

## 15. The Summary Sandwich

Intro announces what the piece will say, body says it, closing restates what it said. A school-essay skeleton that AI applies to everything.

Fix: open in the middle of the action or with the sharpest claim. Close with an implication, a challenge, or a next step. Never a recap.

## 16. The Sycophancy Opener

BAD: "Great question!" "Absolutely!" "I'd be happy to help with that!"

Fix: delete. Start with substance. (Mostly appears in email and reply drafts.)

## 17. The Uniform Paragraph Metronome

Every paragraph 3-4 sentences, every sentence 14-17 words, headers at perfectly regular intervals. The piece looks like a picket fence.

Fix: this is a burstiness problem; see `burstiness-perplexity.md`. Vary paragraph length from 1 sentence to 5. Let one idea sprawl and cut the next one short.

## 18. The Question-Header Cascade

Every H2 phrased as a question ("What Is X? Why Does X Matter? How Do You Start With X?"). A content-farm template AI learned thoroughly.

Fix: one question header maximum. Make the rest declarative, specific, or provocative, and cut headers the piece does not need.

---

## The anti-metronome warning

Applying these fixes mechanically creates a NEW metronome: every drumroll becomes a comma list, every third sentence becomes a question, every paragraph ends on a punchline. That pattern is detectable too. The fixes above are options, not formulas. Rotate them. The goal is irregularity that mirrors how the user actually thinks and talks, which is why the Voice Profile governs every choice here.
