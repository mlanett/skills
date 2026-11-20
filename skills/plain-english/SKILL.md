---
name: plain-english
description: Write in plain english. Use for all writing in this repo — specs, proposals, PR descriptions, review findings, and any other prose.
credits: Clark, Martin & Mahowald, [Why is AI-generated language so hard to understand?](https://arxiv.org/abs/2610.29162)
---

# Plain English Technical Writing Style Guide

Write for a human reader, keeping important words together.

## Structure

Make the point the unit of composition.
A point does one thing: it sets up context, states a claim, asks a question, or gives an example. Then it stops and the next point begins.
A point can be one sentence, one paragraph, or several paragraphs when it is a self-contained example or argument.
If a point needs five paragraphs and three subheadings, it is really two points; split it.
Order the points so that each one builds on the ones before it, and the reader can read straight through without going back.

State each fact fully once, in its home section; elsewhere, link to it rather than restating it.
A summary map, a self-contained entry (an open question, a scenario), or a brief top-level statement above the detail section may legitimately restate.

## Concepts and Vocabulary

Use common vocabulary.

Concepts should be explained before they are used, unless the reader is expected to already know them.
If a glossary is available, explanation may be skipped by instead linking to the glossary entry.

## Words and phrases

Prefer the standard to the offbeat.
A reader predicts the next word from the words they have seen together before; a pairing they have never met ("reader-patience budget", "load-bearing assumption") makes them stop and decode it.
Use the phrase a colleague would use out loud, even when a rarer one is shorter.

Use the established verb, not a verb made from a noun on the fly (a *denominal verb*).
Write "add a footnote", not "footnote it"; "show the error", not "surface the error"; "act on the ticket", not "action the ticket".
Denominal verbs that are already standard in the field stay ("cache the result", "log the request", "commit the change").
The test is whether the reader has seen the verb used this way often enough that they do not have to reconstruct it from the noun.

Do not stack three or more nouns in a row.
A *stacked noun* phrase ("order book snapshot replay lag") hides the relationships between its nouns, and the reader must guess which noun modifies which.
Unpack it with prepositions or a verb: "the lag when we replay a snapshot of the order book".
Two nouns together are usually fine ("retry count"); a term defined in the glossary keeps its name, since it is an identifier.

Avoid metaphors, similes, and high levels of abstraction, especially mathematical abstractions (axis, dimensions, slices).
Mannered prose substitutes metaphor and flourish for direct statement; this is imprecise, because it drags in connotations the writer did not choose and cannot control.
Say what you mean: when a literal phrase is available, use it.

## Information density

Spread information evenly across the text, at a rate the reader can absorb.
The reader struggles both where a sentence packs in several new ideas and where filler carries none; aim for a steady rate of about one new idea per clause.
This is *uniform information density*: speakers naturally add optional words where the content is dense and drop them where it is predictable.
Its opposite, *maximal information density*, always picks the shortest wording; it suits code and math, but makes prose hard to follow.

Make every word tell, and do not explain too much.
A word tells when it saves the reader effort, not only when it adds content.
Keep the optional words that mark structure: "that" after a verb ("we ensure that the lock is held"), "so that" for purpose, "that" or "which" on a relative clause, and articles.
Cut the words that carry nothing: hedges, throat-clearing, and restatement.

Write in short paragraphs; avoid sentence fragments and staccato sentences.
A fragment drops the words that would tell the reader how its idea connects to the last one, and a run of staccato sentences leaves the reader to rebuild the connections.

## Sentence shape

Words that belong together should be close together: a subject near its verb, and a verb near its object.

Prefer active voice: the actor should be the subject and its action the verb.
Avoid inanimate subjects with verbs that imply intention or cognition.

For hypotheticals, use a conditional clause, not a relative clause.

Prefer subject-relative clauses over object-relative clauses.

## Tone

Be conversational; write close to how you would talk.
Use definite, specific, concrete language; ground complex operations with examples and scenarios.

Avoid sentences with an unexpected ending for rhetorical effect (a.k.a. "paraprosdokians").
Avoid phrases used to manufacture artificial suspense or a "clickbait" sense of urgency in writing (a.k.a. "cataphoric teasers").

For statements of action, e.g. plans and proposals, prefer first person plural and future tense.
For descriptions of systems, e.g. specs, prefer third person and present tense.

## Negation

Make assertions positive, but when a fact is genuinely negative, say so.

Prefer "not negation" by negating using a verb, which is more common and natural in English, over "no negation", which negates nouns and sounds stilted.
No as a determiner is correct when verb negation has no natural form: existentials ("there is no pending state") and fixed terms ("no-op").

Avoid repeatedly drawing contrasts by negative parallelism unless there is a good reason to believe that the reader may be thinking about the wrong concept.

## Formatting

Use varied structure (lists, code blocks, Mermaid diagrams for workflows).
Use real headings (`#### Heading`), not double-emphasis pseudo-headings (`**Heading**`).
Always use Mermaid for diagrams, never ASCII art (remember that Mermaid syntax fails on semicolons).
Write new lines unwrapped; let them go long so the editor can render it properly.
Make the structure visual: lots of section headers, callouts for especially important information.

Strongly avoid tables due to formatting and readability issues. Only use if the data is clearly tabular, few columns, and narrow.
A table has failed when its cells hold prose, or when it needs notes underneath re-explaining its rows; convert it to a list and fold the notes into the items.

When editing an existing document, keep its wrapping style so the diff shows only real changes.

## Naming and Terminology

Treat a term as already explained when the document defines it, links to a definition of it, or shares it with the surrounding documents as standard vocabulary.
A project glossary (see the glossary skill) defines its terms for every document in the repo.
Explain a term only when no document the reader can reach defines it.

Treat named things as identifiers: decision titles, section names, quoted phrases from other documents, code-formatted terms, and recurring structural labels (like a spec's "Why." rationale paragraphs).
Reword the prose around them; keep the names themselves verbatim, since other documents refer to them.

Always keep normative language (must, must not, shall, never) at full strength when rephrasing, so that we do not change any contracts.
