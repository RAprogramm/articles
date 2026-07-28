---
slug: subject-based-kebab-case-slug
category: api-design
lang: en
title: A sentence that names the question, not the project
subject: One line on what the article decides, readable out of context
case: owner/repo#123
status: design
created: 2026-01-01
updated: 2026-01-01
words: 0
code_lines: 0
reading_minutes: 0
tags: [rust, api-design]
translations: [ru]
related:
  - slug: some-other-article
    relation: shares-constraint
    note: One sentence on what following this link gains the reader.
---

# A sentence that names the question, not the project

> **Category:** the category, in words.
> **Subject:** the one-line subject, same as the frontmatter field.
> **Case material:** [owner/repo](https://github.com/owner/repo), issue [#123](https://github.com/owner/repo/issues/123), "the issue title".
> **Length:** N words, N lines of code. Reading time about N minutes; about N for the paths in 0.2.

<!-- The length line and the three frontmatter counters are filled in last, from
the command in STANDARD.md section 5. Recompute them on every edit that changes
the body; the site shows these numbers on the index card and in the header, so a
stale reading time is a wrong promise rather than a wrong file. -->


<!--
HOW TO USE THIS FILE

Copy it to <category>/<slug>.md and fill it in. The instruction comments stay
until the section is written, then get deleted. Sections marked OPTIONAL may be
removed when they do not apply; everything else is mandatory, including 13 and
14. The rules behind the shape are in STANDARD.md. Do not renumber: other
articles cross-reference these numbers.

Write the English file first, all the way through, then mirror it. A translation
made from an unfinished original diverges and never converges again.

THREE FORMS THAT ARE READ BY THE SITE, exactly as given in STANDARD.md section
10. Get them right while writing; they are not a publishing step.

  Code citation      `crates/foo/src/bar.rs:126-147`, `bar.rs:26-27,40`
                     Path, colon, lines, alone inside backticks. Nothing else in
                     there. Published as a button that opens the real lines at
                     the commit pinned in 0.4. Do not also paste those lines.

  Internal reference section 3 / section 2.5 / Appendix B.2 / C3
                     Plain words in the sentence, no link, no backticks, one
                     target each. Published as a button showing the target's
                     heading and a summary of it. The Russian forms, which are
                     inflected, are in STANDARD.md section 10.2.

  Figure             ![full description of the figure](<slug>-<name>.svg)
                     File beside this one, bare relative name. Opens full
                     screen; alt text is mandatory and is a description.

The reference form is why this template has no "as we saw above" anywhere: a
reference already tells the reader what is at the other end, so restating it is
pure length. The only recap that stays is the one-line constraint table in 3.
-->

## 0. Preface

### 0.1 What this article is

<!--
What genre it is, what it decides, and the portable lesson stated up front. Then
one paragraph of premise: the piece of context without which the rest is
unreadable. Name the case material and say explicitly that liking the project is
not required.
-->

### 0.2 How to read it

<!-- Three entry depths. Say which sections carry the weight and what breaks if
they are skipped. Name the targets in the reference form ("section 5, then
section 13"): each becomes a button the skimmer can look into from here, which
is what makes this table usable as navigation rather than as a promise. -->

| If you want | Read |
|---|---|
| The answer, and why | |
| To understand the machine | |
| To implement it | |

### 0.3 Where the information comes from

<!-- Primary sources first. Every row says what was taken from that source, not
just that it exists. End with the sentence about nothing being quoted from
memory, and where the unverified went instead. -->

| Source | What was taken from it |
|---|---|
| | |

### 0.4 What code it works with

<!-- The exact state of the world. A reader on a later commit uses this to know
how much drift to expect. Pin the upstream commit here and say so in a line
under the table: every `file.rs:12-20` citation in the body is read at that
commit. -->

| Item | Value |
|---|---|
| Upstream | |
| Working copy | |
| Components read | |
| Toolchain | |
| Date of the reading | |

### 0.5 Method

<!-- The order of investigation, numbered. This is not a formality: it is what
distinguishes a study from a justification written after the fact. State the two
rules held throughout (citation for every claim, named constraint for every
decision) and admit where neither was possible. -->

### 0.6 Glossary

<!-- Six terms, one line each, only the ones with private meaning here. -->

| Term | Meaning here |
|---|---|
| | |

### 0.7 Status

<!-- design | submitted | merged | rejected | evergreen. Plus what exists and
what does not, so nobody assumes code was written. -->

---

## 1. The request in one paragraph

<!--
Who asked, when, and the request quoted in full if it is short. Then the turn:
why it is not what it looks like, in one sentence naming the property of the
system that makes it hard. Close with the conclusion in short form, so a reader
who stops here still leaves with the answer.
-->

---

## 2. Why this is not what it looks like

<!--
The machinery. As many subsections as the subject needs. Two are compulsory and
they always come last:
  - the worked example, carried end to end (2.N)
  - the mechanism that blocks the obvious solution (2.N+1)

Put a diagram in the first subsection if the subject is a pipeline. It is a file
beside this one, included by bare relative name and nothing else:

  ![What the figure shows, then its parts in order.](<slug>-pipeline.svg)

Everything factual in these subsections carries its citation in the sentence
that makes the claim: `crates/foo/src/bar.rs:126-147`. The citation opens the
real lines, so do not paste them into a fenced block as well.
-->

### 2.1 ...

### 2.2 ...

### 2.N One example, end to end

<!--
The most important section of the article. Take one real input from the
repository and show every artifact it produces, in order, numbered "Artifact 1"
through "Artifact N". Then show what the same input produces under the proposal.

The point is that the constraints in section 3 become strings the reader has
already seen, rather than rules they are asked to accept.
-->

### 2.N+1 Why the blocking mechanism is still blocked

<!--
Whatever makes the obvious solution impossible, explained as structure rather
than as neglect. The reader's default assumption is that somebody was lazy;
either confirm it with evidence or dismantle it. Enumerate the ways out and what
each would cost. This section is what makes section 5 feel forced rather than
chosen.
-->

---

## 3. Hard constraints

<!--
Each constraint is a fact with evidence, numbered C1..Cn, stated so that it
constrains something. A fact that rules nothing out is trivia; cut it.

At least one constraint must state what violating it costs, concretely: what
compiles, what passes, what looks fine, and where it breaks.

The labels are addresses. Everywhere later in the article, write "C3 rules this
out" and stop; the label carries the constraint's heading and summary to the
reader. Never re-explain a constraint outside this section. In the translation
the same constraints keep the same order under the local label (О1..Оn in
Russian).
-->

**C1. ...**

**C2. ...**

### The constraints in one breath

<!-- One line each. Then a sentence on where they come from as a group, which is
usually more interesting than any single one. -->

| | One sentence |
|---|---|
| C1 | |

---

## 4. Prior art

<!--
Only after the constraints are fixed, so that neighbours are judged against
known walls. One subsection per system, signatures quoted from named sources.
The standard library of the host language counts and is usually the most
overlooked row.
-->

### 4.1 ...

### 4.N Synthesis

<!-- A comparison table, then the lessons that carry over, numbered. Include the
lesson that nobody does the requested thing, if that is the finding: it reframes
the request as ergonomics rather than as a gap. -->

| | | |
|---|---|---|

---

## 5. Design space

<!-- One subsection per candidate. State each as a design, not as a strawman:
what it is, what it satisfies, what it costs, where it is weak. -->

### Option A: ...

### Option B: ...

### The strongest case for the options that lose

<!-- MANDATORY. Write each rejected option's best argument as its advocate would
write it, then the counter. An article that skips this is advocacy. -->

### Decision matrix

<!-- Rows are decision criteria, not features. Every row must be one where the
options actually differ; a row where all columns say "yes" is padding. -->

| | A | B | C |
|---|---|---|---|

<!-- Then the decision in bold, in one sentence, with the reason. Then what is
deferred and why deferral is not dismissal. -->

### What it actually costs

<!-- Break the estimate down by artifact. If implementation is a small fraction
of the diff, say so and say what the rest is; that ratio is usually the most
useful number in the article. -->

| Artifact | Lines | Note |
|---|---|---|

---

## 6. The proposal

<!-- The exact thing being proposed, in full, in every language it touches.
Nothing hand-waved: a reader should be able to type this in. -->

### 6.1 ...

<!-- After the code, a table of signature choices with the reason for each, and
the reason must name a constraint or a precedent, never taste. Then any wart the
proposal inherits, marked clearly as inherited rather than introduced. -->

| Choice | Reason |
|---|---|

### 6.N The parity table

<!-- When the proposal spans two languages or two artifacts, one table showing
each side against the other, plus what actually ends up at the far end. This is
the table a reviewer should check first. -->

### 6.N+1 Resulting user-facing code

<!-- Before and after, from real files in the repository. Short. -->

---

## 7. Implementation plan

<!-- Ordered steps, each with the files it touches and its acceptance criterion.
"Done when" must be checkable by someone else. -->

| # | Step | Files | Done when |
|---|---|---|---|

---

## 8. Test plan

<!-- Organised by the testing idioms the project already has, not by what you
would prefer. For each: the local precedent, what to assert, and which
constraint the test pins. Name the one test that actually earns its keep. -->

---

## 9. Documentation plan

<!-- OPTIONAL: drop if the change is invisible to users. Otherwise: exactly which
files, what changes, and what deliberately stays as it is. -->

---

## 10. Verification commands

<!-- OPTIONAL: drop for articles with nothing to run. Otherwise the exact
commands, grouped by why each group is needed, plus the CI jobs that will run and
which is most likely to catch something local runs miss. -->

---

## 11. Risks

<!-- Only risks that would change the plan. Likelihood, and a mitigation that is
an action rather than a hope. Anything unverifiable from section 0.3 lands here
with the command that would settle it. -->

| Risk | Likelihood | Mitigation |
|---|---|---|

---

## 12. Open questions

<!-- Questions for whoever owns the decision, with the article's own assumption
stated for each, so the work arrives with proposed answers rather than blockers. -->

---

## 13. Opinion

<!--
MANDATORY and visibly separated. Everything above is evidence; this is not.
Say so in the first line, and say that skipping it loses nothing factual.

Good material here: which part of the request is weakest and why; what the
long-term line should be; what the accepted solution quietly costs; what
surprised you. Be willing to say something a maintainer might not enjoy reading,
and be fair while doing it.
-->

---

## 14. What generalises

<!--
The reason the article is in a collection rather than in a pull request. Numbered
rules, each stated without naming the case, each one a thing a reader could apply
tomorrow in a system you have never seen.

If you cannot write four of these, the subject was too small.
-->

---

## Related

<!-- Every edge from the frontmatter, with its relation and its one-sentence
reason. Reciprocal: the article on the other end links back. -->

| Article | Relation | Why follow it |
|---|---|---|

---

## Appendix A: evidence index

<!-- Every load-bearing claim with the file and line that establishes it. This is
the appendix that makes the article auditable; it is not optional and it is not
decoration.

The body may use a short file name once a file is established; this table always
carries the full repository-relative path, in the citation form:
`crates/foo/grammar/src/expr.rs:126-147`. One claim per row, the claim stated so
that the row is readable without the section it came from. -->

| Claim | Evidence |
|---|---|

## Appendix B: probes

<!-- OPTIONAL: only if something was compiled or executed to settle a question.
Source and output, with the date and the tool version. -->

## Appendix C: reproducing the findings

<!-- Commands that re-derive the findings after the line numbers in Appendix A
have drifted. End with the single fastest way for a reader to see the central
phenomenon with their own eyes. -->

| Claim | Command |
|---|---|

## Appendix D: what this deliberately does not do

<!-- The boundary, recorded so a reviewer can see it was chosen rather than
missed. One line per omission. -->
