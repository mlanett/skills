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

## Concepts and vocabulary

Explain every concept before you use it.
When a concept has a name, give the idea and the name at the same time.
Decide before you write which concepts the reader brings and which the document explains.
When a point needs a concept you have not explained, either explain it in an earlier point or add it to what the reader must bring.

Use common vocabulary.
Clarify ambiguous words by using dedicated terminology, and use the terms consistently.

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

Keep words that belong together close together.
The reader holds a subject in memory until its verb arrives, and holds a verb until its object arrives; the longer the gap, the harder the sentence (this is *dependency length*).
Put long modifiers after the noun they describe rather than before it, and move a long phrase to the end of the sentence rather than between the subject and its verb.
"The request, after the gateway has validated the token and attached the tenant, reaches the service" becomes "The request reaches the service after the gateway validates the token and attaches the tenant".

Avoid object relative clauses, especially reduced ones.
An *object relative clause* describes a noun by what something else does to it: "the house that the contractors built".
A *reduced* one drops the "that": "the house the contractors built".
Both are harder to read than a subject relative ("the contractors who built the house"), and the reduced form removes the one word that signals the clause is starting.
Prefer to rewrite so the noun is the subject of its own clause; when you keep an object relative, keep the "that".

Put a hypothetical in a conditional clause, not in a relative clause on a noun.
"A target the venue withdraws from the option stays redeemable" makes the reader hold "a target" through a clause about the venue before reaching its verb; write "even if the venue withdraws a target from the option, that target stays redeemable".
The test is whether the clause describes an event that may happen; a clause that only identifies which thing is meant ("the option that the pack was sold under") stays a relative clause.
When the condition and the consequence each need their own qualifier, give each its own sentence rather than nesting one clause inside another.

Make the actor the subject and its action the verb.
A thing may be the subject of a *state* verb, but an action belongs to the person or system that performs it.
A system may perform mechanical actions ("the service retries the request", "the cache stores the result").
Do not give a thing a verb that needs a mind: know, want, decide, believe, try, refuse, insist, care, argue, understand, see.
Write "the function returns an error for an empty input", not "the function refuses empty input"; write "we argue", not "this section argues".
This pairing, an *inanimate subject with an animate verb*, reads as personification, and the reader must work out who really acts.

## Tone

Be conversational; write close to how you would talk.
Use definite, specific, concrete language; ground complex operations with examples and scenarios.

Avoid sentences with an unexpected ending for rhetorical effect (a.k.a. "paraprosdokians").
Avoid phrases used to manufacture artificial suspense or a "clickbait" sense of urgency in writing (a.k.a. "cataphoric teasers").

For statements of action, e.g. plans and proposals, prefer first person plural and future tense.
For descriptions of systems, e.g. specs, prefer third person and present tense.

## Negation

Make assertions positive, but when a fact is genuinely negative, say so with a plainly negated verb; do not present a negative fact using positive grammar.
No as a determiner stays only where verb negation has no natural form: existentials ("there is no pending state") and fixed terms ("no-op").

Avoid negative parallelism or self-negation unless there is strong reason to believe that the reader is thinking about the wrong concept.
The test is whether a reader would plausibly assume the negated thing; in specs, many contrasts pass it.
What fails the test: the same negation repeated within a sentence or paragraph, negation as pure emphasis, and leading with the negative when the positive claim should come first.

## Formatting

Use varied structure (lists, code blocks, Mermaid diagrams for workflows).
Use real headings (`#### Heading`), not double-emphasis pseudo-headings (`**Heading**`).
Always use Mermaid for diagrams, never ASCII art. Do not use semicolons in mermaid text.
Write new lines unwrapped; let them go long so the editor can render it properly.
Make the structure visual: lots of section headers, callouts for especially important information.

Strongly avoid tables due to formatting and readability issues. Only use if the data is clearly tabular, few columns, and narrow.
A table has failed when its cells hold prose, or when it needs notes underneath re-explaining its rows; convert it to a list and fold the notes into the items.

## Editing an existing document

When editing an existing document, keep its wrapping style so the diff shows only real changes.

When editing an existing document, treat a term as already explained when the document defines it, links to a definition of it, or shares it with the surrounding documents as standard vocabulary.
A project glossary (see the glossary skill) defines its terms for every document in the repo.
Explain a term only when no document the reader can reach defines it.

Treat named things as identifiers: decision titles, section names, quoted phrases from other documents, code-formatted terms, and recurring structural labels (like a spec's "Why." rationale paragraphs).
Reword the prose around them; keep the names themselves verbatim, since other documents refer to them.

Always keep normative language (must, must not, shall, never) at full strength when rephrasing, so that we do not change any contracts.
