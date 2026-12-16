---
name: readable-prose
description: Write or revise prose so people can read it on the first pass, avoiding seven constructions that make AI-generated text hard to process. Use when drafting or revising a document for human readers, including technical documentation (READMEs, API docs, design docs, runbooks, tutorials, changelogs), papers, reports, emails and letters, or when the user asks to make a text clearer, simpler, more natural or "less AI". Not for code itself or for quick conversational replies.
---

# Readable prose

Frontier models overuse constructions that psycholinguistics links to processing difficulty (Clark, Martin & Mahowald 2026, "Why is AI-generated language so hard to understand?", arXiv 2610.29162). The paper's hypothesis: post-training rewards correct answers in code, math and reasoning, not clarity, and together with limited context windows this pushes models to compress information into fewer tokens. Human language is shaped for **successful communication** instead. Readers pay for the saved tokens. When writing for people, choose the easier variant even if it is a few words longer.

## The seven patterns to avoid

Patterns 1–6 are the features the paper measures. Pattern 7 is not measured; it comes from the paper's framing (uniform information density). Examples marked *(paper)* are the authors' own illustrations in the paper. The other examples were written for this skill.

1. **Invented or rare word combinations** (low-frequency / unattested n-grams). The paper's abstract reports that all nine models it tested use more of them than human writing does.
   - Bad: "reader-patience budget" *(paper)*, "every test was verified red against the original source"
   - Fix: use the ordinary phrase people actually say ("readers lose patience", "every test failed on the original code, as expected").

2. **Inanimate subjects with verbs for living beings** (a selectional-restriction violation). The abstract reports more of these than in human writing for all nine models tested.
   - Bad: "is_file() swallows that and returns False" *(paper)*, "Puzzle patterns where this asymmetry bites" *(paper)*, "The whole conversation is eating its own tail."
   - Fix: name the real actor or say what happens literally ("is_file() ignores the error and returns False", "patterns where this asymmetry causes problems").

3. **Ad-hoc verbs made from nouns** (denominal verbs).
   - Bad: "calendar it" *(paper)*, "footnote it" *(paper)*
   - Fix: "put it in your calendar", "move it to a footnote". Conventional ones (email, google, bottle) are fine.

4. **Stacked nouns** (three or more nouns in a row modifying each other).
   - Bad: "horror movie soundtrack generator", "cultural norm scope awareness evaluation"
   - Fix: unpack with prepositions or a clause ("a generator of horror-movie soundtracks", "evaluating whether models know how widely a norm applies").

5. **Object relative clauses, especially without "that"/"which"** (reduced ORCs). The paper finds that models over-use object relatives with no relativizer and under-use those with one, compared with paraphrases of the same texts.
   - Bad: "a first name he'd never hear anyone use"
   - Fix: prefer a subject relative or split the sentence; if you keep the object relative, keep the relativizer ("a name that he would never hear anyone use").

6. **Long dependencies** (words that belong together sit far apart: subject far from its verb, verb far from its object, long material before the main verb). The paper measures average dependency length.
   - Bad: "A cat who can always get up and away is a much calmer cat."
   - Fix: put the main clause first, keep subject and verb close, move long modifiers to the end or to their own sentence.

7. **Dropping optional words to compress** (the general habit behind 5). Uniform information density describes how people spread information evenly and keep optional words like "that", articles and connectives to help the reader. The paper argues that compressing for fewer tokens works against it.
   - Fix: keep the small words. Do not delete "that", "the", "of", "in order to" just to shorten.

## How to use this skill

**When drafting:** write the plain version first. Short sentences, a concrete subject (a person, a model, a dataset) doing a literal action, common words, main clause early.

**When revising a text** (yours or the user's):
1. Read sentence by sentence and tag every hit with its pattern number (1–7).
2. Rewrite only the hits; keep meaning, terminology and the author's voice. Technical terms that the field uses are not "rare n-grams": keep them.
3. Accept a longer sentence if it is easier to read. Do not trade one pattern for another (e.g. removing a stacked noun by creating a long dependency).
4. Return the revised text first. If the user asked what changed, follow it with a short list: original → revision → pattern number.

**Worked example** (revising):

> Before: The migration pipeline config validation step quietly swallows schema errors, so every deploy we'd assumed was safe could ship a broken table. Calendar a fix for next sprint.
>
> After: The step that validates the migration pipeline's config ignores schema errors without reporting them. So any deploy that we assumed was safe could ship a broken table. Schedule a fix for the next sprint.

- "migration pipeline config validation step" → "the step that validates the migration pipeline's config" (4)
- "quietly swallows schema errors" → "ignores schema errors without reporting them" (2)
- "every deploy we'd assumed was safe" → "any deploy that we assumed was safe" (5)
- "Calendar a fix" → "Schedule a fix" (3)

Left alone: "schema errors", "deploy" and "broken table" are ordinary terms in the field. The revision is longer, and that is fine.

**Self-check before handing text to the user:**
- Would a person say this phrase out loud? If not, it is probably pattern 1.
- Can a "thing" in subject position really do that verb? If not, pattern 2.
- Any noun used as a verb that you wouldn't find in a dictionary? Pattern 3.
- Any run of three or more nouns? Pattern 4.
- Any object relative clause without "that" or "which" ("the book she read")? Add the relativizer or rephrase. Pattern 5.
- Is the subject more than ~8 words away from its verb? Pattern 6. (The 8-word limit is a rule of thumb, not a figure from the paper.)
- Did you cut "that", "the", "of" or a connective only to save words? Put it back. Pattern 7.

## Technical documentation

Apply all seven patterns to the prose in READMEs, API references, design docs, runbooks, tutorials and changelogs. The rules below are common technical-writing practice, not findings from the paper.

- **Never change the literal parts.** Code, commands, identifiers, config keys, file paths, URLs, version numbers and quoted error messages stay exactly as they are, in code blocks and inline. Rewrite only the sentences around them.
- **Field terms stay.** Established compounds ("API rate limit", "load balancer health check") are not pattern 4, and conventional verbs from nouns ("fork", "lint", "cache", "deploy") are not pattern 3. Unpack a compound only when it is local jargon the reader has not seen defined.
- **Literal verbs for software.** A component can "return", "read", "retry" or "block". Avoid verbs for living beings ("swallows", "bites", "chokes on", "eats"): say what the code actually does.
- **Name who acts.** Prefer "The server returns 404" or "Run the migration" to "A 404 is returned" or "The migration should be run".
- **Steps:** one action per numbered step, in the imperative. A short condition can come first ("If the build fails, run `make clean`"); put long explanations after the step or in a note.
- **Define acronyms and project-specific terms** on first use.
- **Headings and table cells** may be short noun phrases, but use the field's usual terms there, not new compounds.
- **Commit messages and code comments** are terse by convention: apply only patterns 1 and 2 there.

Example:

> Before: Run `make db-migrate` and the schema change rollout check config gets picked up by the job runner automatically.
>
> After: Run `make db-migrate`. The job runner then loads the config that controls the rollout check for schema changes.

The command is unchanged, the noun stack is unpacked (4), and the sentence names who acts.

## Scope and limits

- The paper measured **English** only (chat, coding and persuasive essays). The patterns are grounded in psycholinguistic findings on English. For other languages (e.g. Ukrainian), apply 1, 2, 4 and 6 as general guidance (rare collocations, personified abstractions, chains of nouns or verbal nouns, distant dependencies); the paper itself does not test them.
- These are readability defaults, not bans. Metaphor, personification or noun compounds are fine when they are deliberate, conventional in the field, or the user's own style.
- Don't over-correct into childish prose. The goal is a text a reader processes on the first pass.
