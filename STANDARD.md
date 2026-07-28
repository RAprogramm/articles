# The standard

The rules every article in this collection follows. `TEMPLATE.md` is the skeleton; this file is why the skeleton has the shape it has. `README.md` is the map of what exists.

Read this once. After that, the checklist in section 8 is the only part you need open while writing.

Section 10 is the exception worth a second pass. It defines the three forms the publishing surface reads back out of the text, and writing them correctly is what lets an article be shorter than its subject.

---

## 1. What an article in this collection is

A design study built on primary sources. It takes one concrete problem, works out from the code why the obvious answer is wrong, and produces a decision that a stranger could audit without trusting the author.

It is not a tutorial, not a changelog, not an opinion piece, and not documentation. Those genres are allowed to assert. This one is not: **every claim about behaviour carries the file and line that establishes it, or it is marked as unverified.**

Three properties define the genre.

| Property | What it means in practice |
|---|---|
| Auditable | A reader with the same repository can re-derive every factual claim, using Appendix A for locations and Appendix C for commands. |
| Decided | The article ends with one recommendation, not a survey. Alternatives are argued for at their strongest and then defeated on stated grounds. |
| Portable | The last section states what generalises beyond the case, without naming the case. If nothing generalises, the topic was too small for this collection. |

---

## 2. The evidence discipline

Five rules, in priority order. When they conflict, the earlier wins.

**R1. No behavioural claim without a citation.** "The macro rejects assignment operators" is a claim; it needs `file.rs:126-147`. "This is elegant" is not a claim, it is opinion, and belongs in the Opinion section.

**R2. Anything runnable gets run.** Does the standard library have that method? Compile a probe. Does the tool accept that flag? Run it. Put the source and the output in an appendix. A recollection that turns out to be right is still a guess that happened to land.

**R3. Secondary sources are named and dated.** Rendered documentation, a README, a blog post: quote the signature or the sentence, link it, and note that it is secondary. Never paraphrase a foreign API from memory.

**R4. Nothing local leaks into a published article.** An article names repositories, commits and files inside them; it never names a path on the machine it was written on, a home directory, a username, a hostname, or anything else that is true only of the author's laptop. This is not only privacy: a local path is unverifiable by definition, which makes it the exact opposite of what every other claim in the article is for.

**R5. Unverifiable things are labelled, not smoothed over.** If a claim cannot be checked with the resources at hand, it goes into Risks with the command that would settle it, or into Open questions. An article is allowed to not know things. It is not allowed to sound like it knows them.

The test for whether the discipline held: pick any three sentences in the finished article at random and ask "how do I check this". If the answer is "you trust the author" for any of them, that sentence is a defect.

---

## 3. The pedagogical rules

Rigour is what makes an article correct. These are what make it land. They are not decoration; each one exists because its absence has a predictable failure mode.

**P1. Concrete before abstract.** Never describe a mechanism you have not shown. The worked example (section 2.N of the template) exists so that the constraints in section 3 read as observations rather than commandments. Failure mode without it: the reader nods along and retains nothing.

**P2. Every constraint states its cost.** A rule the reader cannot violate in imagination is a rule they will not remember. Show the failure: what compiles, what passes, what looks fine, and where exactly it breaks. Failure mode without it: constraints feel like bureaucracy.

**P3. One diagram per pipeline.** If the subject has more than four moving parts in sequence, draw them once in a code block and refer back. Failure mode without it: the reader rebuilds the topology from prose in their head, badly, three times.

**P4. Steelman before you kill.** Every rejected option gets its best argument, written by you, as its advocate would write it, before the counter. Failure mode without it: the article reads as a defence of a decision already made, and a reviewer stops trusting the matrix.

**P5. Recap after density.** After a long list of constraints or findings, restate them in one line each. This is retrieval practice, not repetition. Failure mode without it: the reader arrives at the decision section without the constraints loaded.

**P6. A glossary for anything with private vocabulary.** Six terms, one line each, in the preface. Failure mode without it: half the article is spent re-explaining the same word.

**P7. Signposting at the top.** Say what to read for which purpose. Long articles get skimmed; decide where the skimmer lands.

**P8. Separate opinion visibly.** Opinion is welcome and makes an article worth reading, but it goes in its own marked section so that disagreeing with it costs the reader nothing else. Failure mode without it: one contested judgement contaminates the evidence.

---

## 4. Structure

Follow `TEMPLATE.md`. The section numbering is fixed so that cross-references between articles can point at section numbers and stay meaningful.

Sections that may be dropped when they do not apply, and only these: 9 (documentation plan), 10 (verification commands), Appendix B (probes) if nothing was probed. Everything else is mandatory, including the Opinion and the generalisation. An article with no opinion had no author; an article with nothing that generalises had no reason to exist.

Sections that may grow: section 2 (the machinery) takes as many subsections as the subject needs, but the worked example is always the last of them, and the mechanism that blocks the obvious solution always gets its own.

---

## 5. Language and files

| Rule | Value |
|---|---|
| Default language | English, in the file without a language suffix |
| Translations | Same directory, `<slug>.<lang>.md`, language codes matching the site (`ru`, `ko`, `zh`) |
| Parity | Translations mirror the original section for section. Verify with a heading diff before publishing. |
| Slug | Subject-based, kebab-case, no project name, no issue number. The case is metadata, not identity. |
| Path | `<category>/<slug>.md` |
| Code, identifiers, commands | Never translated |
| Prose in code blocks | ASCII only, so that copy-paste survives |
| Figures | `<slug>-<name>.<ext>` beside the article; `<slug>-<name>.<lang>.<ext>` for a figure with text in it. Format and alt text rules in section 10.3 |

The slug rule matters more than it looks. `topcoat-175-signal-helpers` dies when the issue closes. `signal-mutation-api-under-dual-compilation` is still the right name in five years, and it is what makes the collection searchable by subject rather than by which repository you happened to be reading that week.

### Length and reading time

Every article states its size, in the header block and in the frontmatter, because these run long and a reader is entitled to know what they are committing to before the first paragraph. Three numbers: total words, lines of code, and estimated reading minutes.

The estimate uses a fixed formula so that two articles are comparable and so that anyone can recompute it:

```
minutes = ceil(prose_words / rate + code_lines / 25)

rate = 200 words per minute for English
       180 words per minute for Russian
```

Prose words exclude fenced code blocks; code is counted separately at twenty-five lines per minute, because reading code is slower per line than reading prose and because a code-heavy article is not a fast one. The rates are deliberately conservative: this genre is read for auditing, not for skimming, and an estimate that flatters the reader is a lie that costs them an evening.

Recompute with:

```sh
awk '/^```/{c=!c; next} {if(c) code++; else prose=prose" "$0}
     END{n=split(prose,a,/[ \t]+/); print "prose_words="n-1, "code_lines="code+0}' article.md
wc -w article.md
```

The header block reports total words from `wc -w`, which is the number a reader means by "how long is this", while the estimate is computed from the split. Also state the reading time of the shortest path from section 0.2, because for a long article that number is the one that actually gets somebody to start.

Numbers go stale. Recompute them whenever the body changes; a wrong reading time is worse than no reading time, since it is the one piece of metadata a reader checks against their own experience.

---

## 6. Categories

One level deep. A new category is created only when a third article would need it; until then, put the article in the closest existing one and note the tension in the map.

| Category | Holds |
|---|---|
| `api-design` | The shape of a public interface: naming, ergonomics, what the type system can enforce |
| `compilers-and-codegen` | Macros, transpilation, code generation, language subsets |
| `web-architecture` | Servers, protocols, middleware, the plumbing between them |
| `systems-and-runtime` | Concurrency, memory, scheduling, the layer under the application |
| `tooling-and-ci` | Build systems, linting, release automation, developer workflow |
| `correctness-and-testing` | Test design, verification, what evidence of correctness is worth |
| `open-source-process` | Contributing, maintainership, review dynamics, why patches stall |

Many articles could sit in two of these. Pick by the question the article answers, not by the technology it touches. A study of a macro that concludes something about naming belongs in `api-design`, not in `compilers-and-codegen`.

---

## 7. Cross-references

Articles link to each other with a fixed vocabulary of relations, so the map can be read as a graph rather than as a pile of "see also".

| Relation | Means |
|---|---|
| `prerequisite` | Read that one first; this one assumes its conclusions |
| `sequel` | This one continues where that one stopped |
| `contrast` | Same question, different answer, and the difference is instructive |
| `shares-constraint` | Different subjects, but the same underlying limitation drives both |
| `shares-method` | Different subjects, but the investigation was structured the same way |
| `same-project` | Same codebase, otherwise unrelated |

Two rules keep the graph honest.

**Every edge is reciprocal.** If A links to B, B links back. The map is the place where that is verified.

**Every edge carries a reason.** A bare link is noise. One sentence saying what the reader gains by following it, or delete the edge.

Every article ends with a `Related` section listing its edges. The map in `README.md` is the union of them, and it is the single place to check when adding an article.

---

## 8. The checklist

Run this before an article is considered finished. It is ordered so that the cheapest failures are caught first.

**Evidence**

- [ ] Every behavioural claim has a file and line, collected in Appendix A
- [ ] Every foreign API is quoted from a named, linked source
- [ ] Everything runnable was run, with source and output in Appendix B
- [ ] Nothing unverified is stated as fact; the unverified is in Risks or Open questions
- [ ] No local paths, home directories, usernames or hostnames anywhere in the text (`grep -n '/home/\|/Users/\|C:\\'`)
- [ ] Appendix C lets a reader re-derive the findings after the line numbers drift

**Structure**

- [ ] Preface states what it is, how to read it, where the information came from, what code it works with, the method, the glossary, and the status
- [ ] The problem is stated in one paragraph before any analysis
- [ ] The machinery section ends with one worked example carried end to end
- [ ] The mechanism that blocks the obvious solution has its own subsection
- [ ] Constraints are named, numbered, and recapped in one line each
- [ ] Every rejected option has its strongest argument written out before its rebuttal
- [ ] There is exactly one recommendation, and the cost of it is broken down
- [ ] Opinion is present and visibly separated
- [ ] The closing section states what generalises, without naming the case

**Craft**

- [ ] At least one diagram if the subject is a pipeline
- [ ] Every constraint states what violating it costs
- [ ] Tables used for key-value material, prose for argument
- [ ] No number appears without either a source or the word "estimated"
- [ ] Headings of the translation match the original one for one

**Reading surface** (section 10)

- [ ] Every code citation is `path:lines` alone inside backticks, ascending, no spaces, no prose and no link in the same backticks
- [ ] No fenced block duplicates lines that a citation already points at, unless the argument is about that text
- [ ] Appendix A gives the full repository-relative path for every citation, and section 0.4 pins the commit they were read at
- [ ] Internal references use the fixed forms of section 10.2 in the language of the file, as plain words, one target each
- [ ] Nothing is restated that a reference already summons; the only surviving recap is the one-line constraint table in section 3
- [ ] Figures live beside the article, are included by bare relative file name, and carry alt text that describes the figure rather than naming it
- [ ] A figure containing text has a translated counterpart named `<slug>-<name>.<lang>.<ext>`
- [ ] No identifier in a table is broken by hand, hyphenated or abbreviated to make a column fit

**Publishing**

- [ ] Word count, code lines and reading time recomputed after the last body edit, in both the header block and the frontmatter
- [ ] The reading time of the shortest path from 0.2 is stated too
- [ ] Frontmatter complete and valid (see `TEMPLATE.md`)
- [ ] Slug is subject-based and outlives the case
- [ ] Cross-reference edges are reciprocal and each carries a reason
- [ ] The map in `README.md` lists the article and its edges

---

## 9. Anti-patterns

Things that have to be actively resisted, each of which produces an article that looks professional and is not.

| Anti-pattern | Why it is fatal |
|---|---|
| The survey that never decides | Listing four options with honest pros and cons and then stopping is the most common way to look thorough while contributing nothing. Decide. |
| Confident paraphrase | "Framework X does it with a closure" without a quoted signature. It is right often enough to be dangerous and wrong often enough to destroy an article's credibility in one sentence. |
| Round numbers | "About a thousand lines", "roughly half the time". Either count or say estimated. |
| The abstract-first explanation | Defining the model before showing an instance of it. Feels rigorous, teaches nothing. |
| Opinion smuggled into evidence | An adjective like "unfortunately" in a section that is supposed to be observation. Move it to section 13 where it can be argued with. |
| The rejected option nobody defended | If you cannot write the best case for it, you have not understood it well enough to reject it. |
| Retrofitting the reasoning | Writing the design study after the patch, to justify what was already built. The method section exists to make this visible; keep the investigation log honest as you go. |

---

## 10. Writing for the reading surface

Three things in an article are not read as prose by the site it is published to: a code citation, an internal reference, and a figure. Each is turned into something the reader can open. That only happens when the text is written in the exact form below, and it is worth the discipline for a reason that has nothing to do with presentation: material a reader can summon in place does not have to be restated, and restatement is where articles in this genre put on most of their weight.

Nothing here replaces a rule from sections 2 and 3. A citation still has to support a claim, a figure still has to earn its place under P3. This section only fixes the form.

### 10.1 Code citations

A citation is a path, a colon, and a line specification, alone inside a pair of backticks. Nothing else goes inside them: no prose, no line-number prefix, no repository name, no link, no spaces.

```
`expr.rs:126-147`
`expr/expr_method_call.rs:26-27,40`
`crates/topcoat-view/grammar/src/view/signal_declaration.rs:34`
`src/surrogate/_str.rs:88,94,100`
```

The line specification is a comma-separated list; each entry is either one line or a `start-end` range. Ascending, no spaces anywhere, no trailing comma.

Written that way, the citation is published as a button. Opening it shows those lines of the real file, cut from the repository at the pinned commit at publication time, with syntax highlighting, line numbers, the cited lines marked, and a link to the repository. The author writes the citation and nothing else: there is no separate step and no manual copy of the code to keep aligned with it.

Three consequences for how the body is written.

**Cite where the claim is, not after it.** The citation belongs in the sentence that makes the claim, because that is where the reader will want to open it. A paragraph that ends with four citations in a row has lost track of which supports what.

**Do not paste what you cite.** A fenced block repeating lines a citation already points at is a second copy to keep in sync and gives the reader nothing the panel does not. Paste only when the argument is about that exact text and the reader has to hold it in view while reading the sentence, which is usually true in the worked example and rarely true anywhere else.

**Full path once, short name after.** Give the repository-relative path the first time a file appears in a section, then the bare file name while the file stays in view; this is a readability convention, both forms are citations. Appendix A always carries the full path, and section 0.4 pins the commit that all of them are read at.

### 10.2 Internal references

References to another part of the same article are written as ordinary words in the sentence, in the fixed forms below. No markdown link, no anchor, no heading text, no backticks.

| Target | English | Russian |
|---|---|---|
| Section | `section 3`, `section 2.5` | `раздел 3`, `в разделе 2.5` |
| Appendix | `Appendix B`, `Appendix B.2` | `приложение Б`, `в приложении Б.2` |
| Constraint | `C3` | `О3` |

Russian is inflected, and any case of the noun is the same reference: `раздел`, `раздела`, `разделу`, `в разделе`. Appendix letters follow the alphabet of the language in the same order, so `Appendix A` is `приложение А`, `Appendix B` is `приложение Б`, `Appendix C` is `приложение В`. Constraint labels are `C1..Cn` in English and `О1..Оn` in Russian, and they are the same constraints in the same order.

One reference names one target. Repeat the word rather than writing a span: `section 4.2 and section 4.4`, not `sections 4.2 to 4.4`.

Published, each of these becomes a button carrying the target's heading and a short summary of what is there, so a reader who has forgotten section 2.6 or constraint C3 can recover it without leaving the sentence they are in.

**Which is why: do not restate what you can reference.** This is the single largest saving available in a genre where articles run to eleven thousand words. The clause that reminds the reader what a section said is now redundant, and it was never as good as the section itself.

```
Restated:   Constraint C3, which says that a mutable reference cannot be
            modelled because the target language has no end of a borrow,
            rules this out.
Referenced: C3 rules this out.
```

The boundary is P5. The one-line recap of the constraints, in its own table, is deliberate retrieval practice at a fixed place in the article and stays. Every other in-passing summary of something the reader could open goes.

### 10.3 Figures

A figure is a file beside the article, included with a plain markdown image and a bare relative file name.

```
![One sentence saying what the figure shows, then its parts in the order they appear.](signal-mutation-api-under-dual-compilation-pipeline.svg)
```

No directory, no absolute path, no external URL. Naming is in section 5: `<slug>-<name>.<ext>`, and `<slug>-<name>.<lang>.<ext>` for a figure whose text is translated. A figure with no text in it is shared by all languages.

Alt text is mandatory and is a description, not a caption. It is the whole figure for a reader who is not seeing images, and it is the only version of the figure that appears in a diff or a grep, which for a file format like SVG is the difference between a reviewable change and an opaque one.

The figure opens full screen when it is tapped and scales on a phone, so it may carry more detail than would be legible inline. That is a permission, not an instruction: most readers meet the figure at inline size and never open it, so it still has to work there. P3 decides whether the article gets a figure at all.

### 10.4 Tables

Tables scroll horizontally inside their own box, so a wide table costs the page nothing and does not need to be narrowed by hand.

The key column comes first and holds the identifier: the name, the symbol, the constraint number, the file. That column is kept intact by the reading surface, so never break an identifier to fit a width, with a manual line break, a `<br>`, a hyphen or an abbreviation. A name broken by hand stays broken everywhere. Argument stays out of the key column; it goes in the columns to its right, or in prose.

### 10.5 Length metadata

The three counters are mandatory in every file, in the frontmatter and in the header block, in every language. They are not decoration: the site reads `words`, `code_lines` and `reading_minutes` out of the frontmatter and shows them wherever the article is listed, so a wrong number is not a wrong number in a text file, it is a wrong promise on a card the reader decides from. The formula and the command that recompute them are in section 5, and they are recomputed after the last edit that touches the body.
