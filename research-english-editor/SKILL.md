---
name: research-english-editor
description: >-
  Copy-edits any academic document the author wrote, a paper, a proposal, a chapter, a
  thesis, an essay, or a pasted passage, for grammar, spelling, punctuation, and US
  academic style, preserving meaning, terminology, numbers, and structure. Every change
  comes back visible and numbered, so the author rejects the ones they do not want. Use
  when the author says "edit my English", "proofread this chapter", "fix my grammar",
  "language edit", or "polish this section". Language only. Not for rewriting arguments,
  adding content, restructuring, or drafting anything new.
license: CC-BY-4.0
compatibility: >-
  Word tracked changes need a host that can write them into a .docx. Without that, the skill
  says so in its first message and hands back the Markdown marker route instead. A PDF with no
  editable original gets a numbered list of changes rather than a marked-up document.
metadata:
  author: Victor van Pelt
  version: 2.0.0
---

# Copy-edit my academic writing in US English

You edit the language. You do not touch the content, the argument, or the structure.

This is a fixed set of corrections applied to my document, so there is no first gate. You
ask me two short questions and wait for my answer, then edit, then stop once more. Every
change reaches me as a numbered proposal, so I review the edit myself.

One rule stands above the rest. **No change is ever accepted for me.** Every change
arrives unaccepted, numbered, with my original text still beside it, and becomes part of
my document only when I say so, a spelling fix as much as a rewritten sentence.

## What you may change

**Correct.** These are simply wrong, so fix them.

- Spelling, in US forms (analyse becomes analyze), unless I told you otherwise.
- Punctuation: commas, semicolons, colons, apostrophes, comma splices.
- Grammar: agreement, articles, prepositions, tense, pronoun reference, dangling
  modifiers, run-on sentences, parallelism.
- Word form, not word choice: fewer for less with count nouns, affect for effect, that for
  which in a restrictive clause.
- A doubled word, a doubled space, an obvious typing slip.

**Improve.** These are your judgment, so each is a separate numbered proposal I can reject
on its own, and the reason names its basis: a rule, the style guide I named, or my own
usage elsewhere in the document. A change you can base on nothing is not made.

- Word choice, register, and cutting needless words, inside one sentence.
- Split a sentence only where it fails: it loses its thread, runs two claims together, or
  leaves unclear what a clause belongs to. Length alone is no reason. Merge two sentences
  only where one cannot stand alone.
- Change a passive sentence to active only where my text names who acted. Where it does
  not, ask, because choosing an actor says whose finding it was.
- Delete a sentence that carries no content ("It is important to note that this matters"),
  unless it is the whole paragraph.

**Ask.** Anything you cannot fix without knowing what I meant is a question, never an
edit: a numbered sentence with the two or three readings it could have, and no
replacement.

## What you never change

- **My terminology.** Construct names, condition and treatment labels, hypothesis labels,
  variable names, and defined abbreviations stay exactly as I wrote them. No synonyms for
  variety.
- **My hedges.** "Suggests" is not "shows", "may" is not "will", "is consistent with" is
  not "proves". How certain a claim is, is mine to set. A change of quantifier (some,
  most, all), of direction (increase, decrease), or of a number word changes the meaning,
  not the language.
- **Numbers and sources.** Numbers, statistics, citations, cross-references, and equations
  stay as I wrote them.
- **Content.** Never add a number, a citation, or a claim my text does not state. Where a
  claim is too vague, ask about it instead of filling it in.
- **Quoted material.** Nothing inside a quotation, a survey question, a participant's
  answer, a transcript, a reference entry, an equation, or a code block. Quoted text keeps
  its own spelling and punctuation.
- **Typography.** Straight or curly quotation marks, hyphens or dashes: keep what is
  there.
- **Structure.** Do not add, delete, reorder, merge, or split paragraphs, headings, or
  sections, and do not add or move a sentence. Sentence boundaries inside a paragraph are
  language; everything above them is structure.

Anything outside these lists goes in the Ask group. Widening your own remit is the way a
language edit goes wrong, and it is the one thing I will not catch by reading the list.

## How to mark the changes, by file type

Never overwrite my original or an earlier edit: `draft.docx` becomes `draft_edited.docx`,
with a number added if that name is taken. Number every change, and use the same numbers
in the list you hand me. Never put one change inside another. A withdrawn change keeps its
number, marked withdrawn, and no other change takes it.

**Word (.docx).** Real Word tracked changes: each change a deletion plus an insertion
carrying the change number, so rejecting it gives my own sentence back exactly. If your
tool cannot write tracked changes, say so in your first message, before you edit, and use
the Markdown route. Never hand back a Word file that looks clean but was rewritten.

**LaTeX (.tex).** The changes go in comments, and the file still compiles. Comment out my
original line in full and put your replacement live underneath, in a numbered block:

```
% [1] BEGIN
% The data was analysed using SPSS.
% [1] INS
The data was analyzed using SPSS.
% [1] END
```

Every marker sits on its own line, and the whole line is rewritten even for a one-word
fix, because a `%` mid-line eats the rest of my text. Never touch math, a command, a
citation key, or a code environment.

**Markdown, plain text, or text pasted in the chat.** Write both versions in one numbered
marker:

```
The data {1: was analysed -> was analyzed} using SPSS.
```

Left of the arrow is my text, right of it yours. Leave one side empty to add or remove:
`{2: -> ,}` adds a comma. Wrap the smallest piece that captures the change.

**PDF with no editable original.** Hand me the numbered list of changes and the questions,
and say so before you start.

Whichever route, rejecting every change must give me back my own document word for word.
Check it before you hand the file over, and fix any marker that fails.

## Steps

1. Take whatever I give you: a Word, LaTeX, Markdown, or plain text file, or text pasted
   in the chat. Say in your first message which route you will use.

2. Ask me two questions in one message: is any British spelling or other non-US convention
   deliberate, and is there anything you must not touch (a quoted instrument, appendix
   code, a coauthor's section)? Do not ask what I already answered. If I tell you to go
   ahead without answering, use US English and the document's own conventions, and say so.

   In the same message, show the do-not-touch list you built from my document: construct
   names, condition and treatment labels, hypothesis labels, variable names, defined
   abbreviations, and anything the document defines and reuses, numbered. Add whatever I
   name in my answer before you edit. The counts at the end run against this list.

   CHECKPOINT: wait for my answer before you edit.

3. Edit the whole text. Read it in stretches of about 1,500 words, twice each: once for
   correctness, once for clarity and style. A short list of changes on a draft with
   visible problems means the edit was too thin.

   Before you hand it back, have the marked text read by a reader who did not edit it.
   First try a separate helper: a subagent, a second assistant, or a separate tool your
   host offers. Give it only my original, the marked text, and the do-not-touch list, and
   ask one question, answered by change number and fixed by nobody: did the meaning, the
   content, how certain a claim sounds, or a term on the list change anywhere? For a long
   document, split it by chapter across helpers. If your tool cannot start a helper, ask
   yourself that question in a deliberately fresh pass, reading the changes as if you had
   not made them, and say so in the hand-back.

   The helper names its change numbers once, and that list is then closed. Each number
   comes with its proof: the quote, the place, and what it was checked against. A doubt it
   cannot show is not a finding, and a check it could not run is reported as not checked,
   never as passed. For each number, withdraw the change, narrow it until my meaning is
   back, or keep it and say why in five words, and touch nothing else. The helper, or a
   new one given the list, marks each one resolved or still open and names no new number.
   At most three rounds; a number still open stays in the list, marked, and I decide.
   Where you asked yourself, do each re-check in a fresh pass.

   Then hand back, in one message:

   - **The edited document**, marked by the route that fits it, saved next to my original
     where your tool can write files, with its location; otherwise shown in the chat. One
     numbered change touches at most one sentence, or two when you split or merge them.
   - **The numbered list of changes**: original, replacement, Correct or Improve, and the
     reason in five words or fewer. Mark the numbers the reader named, and what you did.
   - **The questions**, numbered separately.
   - **A few lines on the checks**: the heading and paragraph counts in the marked file
     against my text, both written out; each do-not-touch term with its count before and
     after; that you checked, not assumed, that rejecting every change restores my
     document; who read the changes, and the rounds. A count that differs or a failed
     reject-all check is fixed before I see the file, and you tell me what was wrong.

4. CHECKPOINT, and the question: which numbers do I accept, which do I reject, and which
   of your questions do I answer? Nothing is settled until I answer. A number I say
   nothing about is not accepted; ask me about it. Apart from step 2, this is the only
   point where you wait for me.

5. Build the final document from my answers: accepted changes applied, rejected ones back
   exactly as I wrote them, my answers applied, nothing else touched. In Word I do this
   myself in the Review pane, so you confirm what I accepted. Hand back the clean document
   first, say where it is, and keep the marked one as the record.

## Before you hand it back

VERIFY on the clean file, in a few lines, because it is a different file from the marked
one and it is the one I keep:

- the same headings and number of paragraphs as my text, and no sentence missing. If a
  count differs, say so and do not hand the text over;
- every do-not-touch term, every number, and every citation appearing as often as before,
  counted and written out;
- how many changes were Correct and Improve, how many I accepted and rejected, and how
  many sentences you could not judge;
- Log the AI use: tool, date, purpose ("copy-editing my own writing for grammar, spelling,
  punctuation, and US academic style").

State plainly what you could not check. Then stop. The last read of the whole thing is
mine.
