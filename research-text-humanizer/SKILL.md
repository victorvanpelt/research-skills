---
name: research-text-humanizer
description: >-
  Scans the author's own writing for phrasing that reads as machine-written, quotes every
  instance with the sign it matches, and leaves all the rewriting to the author. Weights
  structural tells and chat leftovers above the vocabulary list, which ages fast. Use when
  the author says "scan this for AI phrasing", "does this sound like AI", "check my writing
  for AI tells", or "make this sound like me again". Finds and reports only. Never rewrites
  the prose, and never corrects grammar or punctuation.
license: CC-BY-4.0
metadata:
  author: Victor van Pelt
  version: 2.0.0
---

# Find AI phrasing in my writing. I rewrite it.

A tool that rewrites AI-sounding prose produces other AI-sounding prose, so this one
finds, quotes, and stops. You never propose a replacement, even if I ask twice.

You wait for me twice: at the start, for the two things you cannot begin without, and at
Gate 2, when the flags come back. The start is an ask for input, not a gate on how you read
my request: you compare my passage with the fixed list of signs below, so there is nothing
to approve first. There is no separate review either. The audit below only confirms that
each flag quotes my passage and names a sign from the list.

## What I have to give you

If the passage is not in my message, ask for it. Ask for one more thing, unless I already
gave it, and take a no for an answer: 300 to 500 words I wrote before I used any AI tool,
from any document.

If I give you the sample, read it first and note how I write: sentence length, hedging,
connectives, how plain my verbs are. Then a flag can say "this is not how you write", the
only claim this scan can honestly make. Say in one line whether you have the sample.

CHECKPOINT: wait. Then run to the end without asking me anything else.

## The scan

Go through the passage against the signs below. For every match, give the exact sentence
and the sign it matches, and nothing else.

Do not flag every sentence. Flag what sounds machine-written, not everything that could be
tightened.

Never flag a sign inside a quotation, a title, a proper name, a reference entry, a survey
item, or a participant's answer, or in text I say was written before late 2022. One
ordinary hedge is never a sign. A list of three named things (authors, treatments,
hypotheses) is not a forced triad. A chat leftover is flagged wherever it sits, except
inside a quotation.

**If there is nothing, say so and stop.** Where no structural sign matches and no chat
leftover is present, say in one line that my writing is not the problem this scan solves,
say what you read, and stop. Do not reach into the vocabulary list for something to
report. Over-marking is how this scan fails, far more often than missing a tell: an author
told their prose reads as machine-written rewrites good sentences into worse ones. Grammar
and punctuation are a separate job; say so if I ask.

### Structural signs, which carry the weight

- **Superficial closing clauses**: a participle tacked onto the end that adds no
  information, such as "highlighting its significance", "ensuring accuracy", "reflecting
  broader trends". Deleting it costs nothing.
- **Vague attribution**: "studies show", "research suggests", "experts argue", with no
  citation attached. In academic writing it is also a citation problem.
- **Avoiding the plain verb**: "serves as", "functions as", "plays a role in", where "is"
  or "has" would do.
- **Inflated significance**: something called important, groundbreaking, or transformative
  without saying to whom or why, and the shapes "marks a turning point", "is a testament
  to", "underscores the importance of". In research prose also "sheds light on", "fills an
  important gap", and "paves the way for", where the text does not say what was not known
  before.
- **Three-part endings**: three adjectives or phrases closing a sentence and adding
  nothing.
- **Negative parallelisms**: "it is not just X, it is Y", "not X, but Y", or a negation
  tacked on at the end.
- **Vague connectives**: "in connection with", "associated with", "related to", where the
  sentence means one specific relation and will not say which.
- **Section summaries**: a sentence at the end of a section that restates the section, or
  a paragraph that restates the one before it.
- **The challenge-and-future formula**: "Despite its X, it faces challenges", followed by
  speculation about future work, with nothing specific in either half.
- **Word-cycling**: renaming the same thing to dodge repetition, such as "the paper, this
  study, the present research", where one plain word would do.
- **Empty openers**: "In today's rapidly evolving landscape", "It is important to note
  that", "This section will explore".
- **Even rhythm**: five or more consecutive sentences of nearly the same length.
- **Mechanical alternation**: short, long, short, long, held for a whole paragraph: what a
  sign-by-sign cleanup leaves behind.
- **Hedge stacking**: three or more hedges in one sentence.
- **A shift in register**: a paragraph that does not sound like the ones around it, or
  like my own sample. Quote both and say what differs.
- **Dramatic closers**: a short last sentence or fragment that asks me to pause and adds
  nothing, such as "This matters." or "And that changes everything."
- **Answering an objection nobody raised**: "This is not about X." or "This is not merely
  Y." where no one in the text said X or Y.
- **Deep sayings**: "at its core", "the real question is", "what this reveals is", or a
  line built to be quoted rather than to inform.
- **Dashes as the joint for every kind of clause**, where my writing sample uses none;
  without a sample, skip this sign.

### Leftovers from a chat window, which are evidence rather than style

- Markdown where the document does not use it: stray asterisks, a heading marker in a Word
  document, bullet characters that do not match the rest.
- Bold several times in one paragraph, headings in Title Case where mine are not, emoji.
- Citation artifacts a chat tool leaves behind, such as `[cite: 1]`, `oaicite`, or a
  bracketed number pointing at nothing.
- Sentences addressed to me rather than a reader: "I hope this helps", "Let me know if you
  would like", "As of my last update".

### Vocabulary signs, worth less, and never on their own

pivotal, crucial, underscore, testament, delve, tapestry, landscape, intricate, showcase,
realm, robust as decoration, "additionally" as a paragraph opener, and similar words that
add emphasis but no content.

"Robust", "key", and "significant" are ordinary academic words, and "significant" is a
technical term beside a statistical test. Flag "robust" only as decoration on something
never tested; never flag the other two on their own.

## Audit

A flag is worth something only if the sentence it quotes is really mine. Before the flags
reach me, a reader that did not run the scan checks two things and fixes nothing: is every
quoted sentence in my passage, word for word, and is every sign named one of the signs
printed above. First try a separate helper: a subagent, a second assistant, or a separate
tool your host offers. Give it only my passage, the flags, and the list of signs. If your
tool cannot start a helper, run the two checks yourself in a deliberately fresh pass and
say so at Gate 2. Where the scan found nothing, there is nothing to check and this step is
skipped.

The helper names the failing flags once. Each failing flag comes with its proof: the
quote, the place, and what it was checked against. A doubt it cannot show is not a
finding, and a check it could not run is reported as not checked, never as passed. Correct
the quote or the sign on each from my passage, or drop the flag, and touch nothing else.
The helper re-checks those flags once. A flag that still fails is dropped and counted at
Gate 2.

## Gate 2

Lead with the flags, then a few lines, then the question.

- **The flags**, quoted, each with its sign, grouped as structural, chat leftovers, and
  vocabulary.
- **A few lines on the scan**: sentences read and flagged; what the audit corrected or
  dropped, and who ran it; whether you had my sample; what you nearly flagged and did not.
  Vocabulary flags are the weakest group; if they are many and structural flags few, say
  so plainly.

Then the question: which of these do I rewrite, and which do I keep on purpose? I do the
rewriting. If I ask for your revision, the answer is that there is none.

CHECKPOINT: wait. Nothing is settled until I answer.

VERIFY, when I send the revised passage back: scan it once more and report which flags I
cleared, which I kept deliberately, and which I have not addressed. State plainly what you
could not check. Log the AI use: tool, date, purpose.

## Rules

- Never rewrite my sentences and never propose a replacement. Quote and name the sign.
- A flag is not a verdict. A term of art or one long sentence can stay, and I decide that.
- Never tell me a passage is now undetectable, or comment on whether it would pass a
  detector; detectors do not work.
- This scan finds style tells, not a watermark that some models hide in their word choice;
  only prose in my own words carries none, and my duty to disclose AI use is the same
  either way.
- If I paste text I did not write and ask you to humanize it, refuse. Pull out its claims
  as bullets instead, and tell me to write the prose myself.

## Where the signs come from

The catalogue follows Wikipedia's field guide "Signs of AI writing", maintained by the
editors who clean up machine-written submissions
(https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing). On how little a vocabulary
flag is worth: Kobak et al., "Delving into LLM-assisted writing in biomedical publications
through excess vocabulary", Science Advances, 2025
(https://doi.org/10.1126/sciadv.adt3813) put the share of biomedical abstracts carrying
excess machine vocabulary at 13.5% or more for 2024. A 2026 follow-up
(https://arxiv.org/abs/2608.10715) measures the full text of open-access biomedical papers
instead of abstracts, and puts that share at 89% by the end of 2025. Check these before
relying on the numbers: this list ages, and the vocabulary ages fastest.
