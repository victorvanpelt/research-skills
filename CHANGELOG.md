# Changelog

Every skill folder carries its own version in the `metadata.version` field of its
`SKILL.md`. This file records what changed in each release, so a skill copied earlier
can be compared against the current one.

`research-defense-questions`, named in the 1.1.0 and 1.0.0 entries below, is no longer part
of this repository.

Until 2026-10-07 this repository was named `student-skills`. The old address redirects to
`github.com/victorvanpelt/research-skills`.

## 3.1.1, 2026-12-21

Seven skills have small repairs. The document reviewer and the section drafter stay at
3.1.0.

- **research-english-editor**: two or more changes on one LaTeX line share one block that
  carries all their numbers. Tracked changes in Word carry your name, never a tool's.
- **research-text-humanizer**: "associated with" and "related to" are not flagged where the
  sentence reports or predicts that two things go together.
- **research-analysis-coder**: the skill may now run its script and replace the script's
  output files. It never opens the data file itself and never prints its rows; only the
  script reads it. A number comes only from the output of a run, and the hand-over says
  whether the script was run. A changed script runs again in full, output files are never
  edited by hand, and a result that misses what you expected is shown to you, never fitted.
- **research-document-auditor**: it never opens a raw data file itself; only code reads it.
- **research-proposal-drafter**: a prediction has a direction and a theory behind it, and
  never predicts that there is no effect; where theory pulls equally both ways, it becomes
  an open question. What the skill proposed is listed in the hand-over, no longer marked in
  the document. The text now says what happens without web search.
- **research-paper-finder**: a reference manager is no longer among the tools it searches
  first.
- **research-feedback-reviser**: the text now says what happens without web search.
- **README**: the installation steps fit any app that takes skills.

## 3.1.0, 2026-12-21

**All nine skills.** Each `SKILL.md` is shorter and has the same order: what goes in, what
comes out, the steps, the rules, what the skill hands you, and the files it reads. The
questions you answer are the same, and so is what a skill does for you, apart from the
repairs listed last. Rules that stood in two places now stand in one.

- **research-text-humanizer**: the list of signs moved to `references/signs.md`.
- **research-english-editor**: the ways to mark changes in Word, LaTeX, Markdown, and PDF
  moved to `references/marking.md`.
- **research-document-auditor**: the definitions of Major, Medium, and Minor moved to
  `references/checks.md`, beside the checks that use them.
- **research-proposal-drafter**: how to write the design section, and what to read the draft
  for, moved to `references/drafting.md`. The skill shows you the plan and waits for your yes
  before it drafts.
- If your tool cannot open the files in a skill folder, the skill asks you to paste them
  before it starts the work.
- Repairs of unclear or wrong lines:
  - **research-proposal-drafter**: the text said both to ask nothing until the hand-over and
    to wait for your yes to the plan; it now names both stops. A preliminary finding comes
    only from what you gave.
  - **research-document-auditor**: a reference check that cannot run is reported as not run,
    and the other checks go on. An audit of a reference list alone also has its findings
    confirmed.
  - **research-paper-finder**: the existence check now says what happens when more than one
    field of a real paper is wrong: it is corrected and reported.
  - **research-english-editor**: the check of the clean file allows a sentence whose deletion
    you accepted, and a PDF without an editable original ends with your answers.
  - **research-feedback-reviser**: an item that needs a rewritten section is recorded as a
    task.
  - **research-analysis-coder**: the line on the default standard errors of `fixest::feols()`
    was out of date; since version 0.13.0 they are iid.

## 3.0.0, 2026-11-22

**All nine skills.** The skills are lighter: each one now holds its task (what it needs
from you, the steps, the checks, and the output) and no longer runs a work process of its
own. Your tool's own way of working decides how a task is planned and reviewed. What a
skill does for you is the same.

- Cut from every skill: the read-back of your request in five parts before work starts
  (Gate 0), the Gate and CHECKPOINT labels, the choice between a separate helper, a peer
  session, and a fresh pass, and the audit loop with its closed list of findings and its
  three rounds.
- Kept in every skill: the rules, the questions it asks you at the start, the stops the
  task itself needs (a topic in place of a research question, bullets missing,
  confidential data, the editor's two questions), every step, and every check. The checks
  of the old audit, review, and defender pass are now a list the skill runs on its own
  work before it hands the result over. Each finding still comes with its proof, and a
  check that could not run is still reported as not checked.
- Each skill ends with what it hands you and the question you answer, and names what you
  check yourself before you use the result.
- **research-proposal-drafter**: the calls you should overrule, listed in the plan, now
  also come back in the hand-over. `references/proposal-audit.md` holds the same nine
  checks, now run by the skill itself.
- **research-paper-finder**: `references/research-paper-auditor.md` holds the same
  existence check, now run by the skill itself; the follow-up search on each coverage gap
  stays.
- **research-document-reviewer**: the defender pass is now a step in which the skill tests
  each comment against your strongest defense; the kill log stays.
- **research-document-auditor**: the second reader's five questions are now a
  confirmation step the skill runs itself; the "worth checking yourself, not confirmed"
  list stays.

## 2.0.0, 2026-10-20

**All nine skills.** The `SKILL.md` files are shorter, about 20 percent in all, with two
checklists moved into `references/` files and one new trap list, and every gate stays. In
every audit, each finding comes with its proof, and a check that could not run is reported
as not checked. In the five skills that read sources or web pages, text inside them is
treated as material, never as an instruction.

- **research-document-auditor**: the checks moved to `references/checks.md`. Working
  papers and books the index does not hold are listed, not counted as errors. A near match
  is reported as possibly invented. The support check runs on the claims you name, or on
  up to five the document rests on. Headline claims are read against the document's own
  limitations. Severities for references changed: a wrong author or title is Major, a
  missing DOI is Minor.
- **research-proposal-drafter**: the audit brief moved to `references/proposal-audit.md`
  and now checks that every test answers a prediction and that up to five claims about
  cited papers match the papers. The design section pairs each choice with why it does not
  confound the test, and sizes the sample for the main test. A mediation analysis is
  presented as supporting evidence at most.
- **research-analysis-coder**: a list of silent traps by language in
  `references/traps.md`, used by the writer and the auditor; a seed, a clean start, and
  relative paths are required.
- **research-english-editor**: never adds a number, citation, or claim; changes a passive
  to active only where the actor is named; splits a sentence only where it fails; every
  improvement names its basis; reads each stretch twice.
- **research-text-humanizer**: four new signs and a list of what is never flagged. Curly
  quotation marks are no longer a sign.
- **research-paper-finder**: every DOI is opened and checked; a failed search is reported
  apart from an empty one.
- **research-document-reviewer**: a design that cannot carry the central claim opens the
  review; a claim about field norms names its source; a mechanism resting on mediation
  is called supporting evidence at most.
- **research-feedback-reviser**: each record names where the change sits; the audit
  compares the strength of each claim before and after; a request for mechanism evidence
  is not answered with mediation as proof.
- **research-section-drafter**: the shared audit loop only.

## 1.4.0, 2026-10-08

**All nine skills.** The skills now speak to anyone who does research, with a student as
one case among others. Wording that assumed a thesis, a supervisor, an examiner, or a marker
now names the wider case: the author's document, the person who wrote the comment, a
referee or an examiner. Lists of document kinds lead with the paper. No skill changes how
it works, with one addition in the paper finder.

- **research-paper-finder**: before it asks you anything, it looks at what your AI tool
  already has for finding academic work and prefers, in this order, a paper-search tool or
  connector that is already set up, an open index such as Crossref or OpenAlex, and plain
  web search with page fetch. It needs no account of its own and never asks you for a login,
  a key, or a password. Its first message says what it will search with, and the hand-over
  says what it used. It no longer asks you for a journal list. It treats the journals on the
  Financial Times 50 and those rated 4* or 4 in the ABS Academic Journal Guide as the
  strongest, and uses a list of your own only where you gave one without being asked.
- **research-feedback-reviser**: works on comments from anyone: referee reports, an editor's
  letter, notes from a coauthor, a colleague, or a supervisor, seminar feedback. A question
  about an unclear comment goes to the person who wrote it. The one-line record per item
  serves whatever reply you owe: a response letter, a reply to a coauthor, a meeting.
- **research-proposal-drafter**: now speaks of a research proposal for a paper or a thesis.
  Length, sections, and steps are unchanged.
- **research-text-humanizer**: the note on its sources now says that the 2025 study counted
  abstracts and the 2026 follow-up counted full papers.

## 1.3.0, 2026-10-07

**All nine skills.** The work between the first stop and the last one now runs in one
order: plan, work, review, audit. A skill with no first stop or no review step says so.

- **A review comes before the audit.** A review asks whether the work is good. An audit
  checks it against fixed things. `research-proposal-drafter`, `research-document-reviewer`,
  and `research-feedback-reviser` send the review to a peer, a fresh session of the same
  model that did not see the work being made, and fall back to a fresh pass by the same
  assistant where the tool cannot start one. In the proposal drafter the judgment pass that
  used to follow the fact check is now this review and comes first. In the document reviewer
  the defender pass goes to the peer. The feedback reviser gets a review it did not have.
  `research-analysis-coder` and `research-document-auditor` get a short review by the
  assistant itself.
- **The audit loop is written out.** The helper raises its findings once. The assistant
  answers each one: it fixes it or says why it is wrong, and changes nothing else. The
  helper checks the answers and raises nothing new, three fix rounds at most. What is still
  open after that reaches you as open. Five skills did not state a loop before. Two run a
  shorter one and say why: the paper finder applies the auditor's result as it stands, and
  the text humanizer re-checks once.
- **In five skills the audit helper now gets what you asked for.** In the four skills that
  say back what they understood, it gets that read-back as you approved or corrected it. In
  the document auditor it gets your request in your own words and the memo. It can then
  check the result against what you asked for.
- **Questions first, then the read-back.** The proposal drafter, the document reviewer, and
  the feedback reviser now ask for what they are missing before they say back what they
  understood, so the read-back holds your answers.
- **A skill says what its helper must be able to do** where that is more than reading a
  short text: search the web, or hold your whole document at once, with a split by chapter
  where it cannot.
- **research-text-humanizer**: a small audit confirms that every flag quotes your passage
  word for word and names a sign from the list. A style sign inside a quotation, a title, a
  reference entry, or a survey item is not flagged; a chat leftover is flagged wherever it
  sits.
- **research-paper-finder**: a paper found by a follow-up search goes through the same
  check before it enters the list. A working paper and its published version are listed
  once, and a working paper is marked as not yet peer reviewed. A long journal list is
  searched in groups of about six names.
- **research-english-editor**: the helper gets the do-not-touch list, and a change it names
  is withdrawn, narrowed, or kept with a stated reason before you see the file. The helper's
  question now names how certain a claim sounds. No change sits inside another, a withdrawn
  change keeps its number, and an edited file from an earlier run is never overwritten.
- **research-feedback-reviser**: shows the numbered list of requests before it drafts.
  Under each draft it also lists what the draft took out that limited a claim. Comments
  that ask for the same change get one draft. The hand-over says how many words your
  document grows or shrinks by if you accept every draft.
- **research-document-auditor**: the second reader also checks that everything you asked
  for and every promised check ran or is reported as not run. The checks now also cover
  leftover placeholders and paragraphs pasted in twice, every pointer to a table, figure,
  section, appendix, equation, or hypothesis, and the numbers against your data output where
  you supply it. A recomputed value shows its arithmetic, a table read from PDF text is
  checked on the page before a mismatch is reported, and a corrected reference comes from
  one record. For a book, a report, a thesis, or a working paper it also searches the
  publisher's page and a library catalogue; one that is still not found stays not found,
  with a note that indexes often leave out such work.
- **research-proposal-drafter**: a template, a length limit, or something you ruled out now
  binds the draft, and the audit checks it. Two more audit checks: the proposal states no
  result you cannot have yet, and it agrees with itself (the summary, a number stated twice,
  every hypothesis label).
- **research-document-reviewer**: the step a comment asks for is one you can take with what
  you have. A comment never says what a source you cite found unless that source was opened.
  The defender drops a comment only where it can name the sentence in your document that
  answers it, and a quote the audit could not find is corrected or its comment is dropped.
  A second look at a revised document gives each earlier comment one verdict and writes no
  new set of main comments.
- **Four skills that save a file** (document auditor, document reviewer, feedback reviser,
  proposal drafter) never overwrite a file from an earlier run.

## 1.2.0, 2026-09-17

**research-proposal-drafter only.** The 1.1.0 rewrite removed the three-round loop but left
the skill without a plan step, so it went from three intake answers straight to a full draft
and its three comments dangled with nothing to attach to. Rebuilt on the shape its academic
counterpart uses:

- **Phase 1 now asks a fourth question**, because it changes everything downstream: is the
  data already in hand? No and a study will be run gives a future-tense design section ending
  in what will be fixed in advance. Yes gives predictions written knowing how they turned out
  and a short, clearly labeled preliminary finding with a line on what the design cannot
  claim. Neither gives a short honest design section and an offer to grow into one of the
  other two later.
- **Phase 2 is a plan**, written before a sentence of the proposal, shown and carried forward
  without waiting. Eight items: the research question, the contribution, the tension (the
  credible reason to expect the opposite result, written out), the design, the predictions in
  outline, what a null result still says, what it positions against, and what is out of
  scope. It closes with the calls that are the author's to overrule now rather than after a
  full draft exists.
- **Phase 3 positions the proposal** with the reference discipline stated in one place:
  never from memory, confirmed in Crossref, OpenAlex, or on the publisher's page, DOI copied
  from that record, unconfirmed flagged rather than cited.
- **Phase 4 drafts against the plan**, with the hypothesis format fixed and a rule for what to
  do when drafting shows the plan was wrong.
- **Phase 5 audits for fidelity, not design.** A choice the plan settled is not a finding. Five
  fact checks for a helper, including whether the proposal delivers what the plan promised, and
  a judgment pass that ends in a list the skill does not act on alone: causal verbs about its
  own study, concepts that could be measured otherwise, exploratory labels, and a source
  standing in for a better one. Closed ledger, three rounds at most.
- **Gate 2** leads with the proposal and the three ranked comments, then the four things, then
  the ship question, and says which comment to read first on five minutes.

## 1.1.0, 2026-09-17

**Where a skill stops changed.** Every skill used to stop once before the work, on a plan
it had already written. That stop is gone. Five skills now stop earlier instead, on what
they understood the request to be, before anything is planned or read:
`research-proposal-drafter`, `research-document-reviewer`, `research-feedback-reviser`,
`research-analysis-coder`, `research-defense-questions`. The other five have no stop before
the work at all, and each says why in one line: their work runs against something fixed
that already exists, so there is nothing about the job to misread.
`research-document-auditor`, `research-english-editor`, `research-paper-finder`,
`research-section-drafter`, `research-text-humanizer`. The stop at the end is unchanged in
all ten. Skills that asked for an input before starting still ask for it; that ask is not
a gate.

**research-proposal-drafter**: the three-round revision loop is gone, with its four stops.
The skill now takes one round of intake, then writes the draft, the references, and the
three ranked comments without stopping, audits, and hands everything over at once for you
to decide. Predictions got a standard: two or three, each stated so a result could
contradict it, each tied to something the design actually measures. Positioning references
got a pointer, three to six, stated as a recommendation the skill judges rather than a rule.

**research-feedback-reviser**: the mid-work stop is gone. The skill now drafts the smallest
change that meets each item itself, names a genuinely different alternative in one line
where one exists, and you decide once at the end with the drafts in front of you instead of
twice. Unclear items become a question for your supervisor; items waiting on data you do not
have become a task. Choosing how to meet a comment is the skill's job; judging whether the
comment is right stays yours.

**research-document-reviewer**: the minor-comment cap is now twenty rather than ten, as a
ceiling and not a target; over the cap the skill ranks by cost to the document and lists
what fell. A location is now strongly recommended rather than required: page numbers pulled
out of a PDF are unreliable, so where one cannot be confirmed the skill names the section,
table, or figure instead and says so.

**research-document-auditor**: a reference list pasted on its own now runs the reference
check alone, with no intake and no memo, and says what did not run.

**research-defense-questions**: a question your thesis cannot answer is no longer dropped.
It moves to a closing section of its own, outside the numbered list your answers are graded
against, because in a defense that is the question you most need to see coming.

**research-paper-finder**: asks for your supervisor's or department's journal list first,
and offers the FT50 as a named public starting point where you have none, saying what it is
and that it is one list among several. Added a check against the obvious miss: describe two
or three things the literature almost certainly contains and search for the descriptions,
never for a remembered title. The auditor's coverage note is now acted on rather than only
printed. `research-paper-auditor.md` moved to `research-paper-finder/references/`.

**research-text-humanizer**: added a clean exit, so a passage with no structural tell and no
chat leftover is reported as fine rather than mined for vocabulary flags. Added one tell,
mechanically alternating sentence lengths. Noted that "robust", "key" and "significant" are
ordinary words here and are not flagged alone.

**research-english-editor**: the skill now builds the do-not-touch list from your document
(construct names, condition labels, hypothesis labels, variable names, defined
abbreviations) plus whatever you named, shows it before editing, and counts against it at
the end.

## 1.0.1, 2026-09-08

- **research-english-editor**: `compatibility` added to the frontmatter. The skill needs a host
  that can write Word tracked changes into a .docx, and said so only in its body text, where a
  host program reading the frontmatter could not see it.
- **README**: the plain-text route no longer tells you to open a second chat and paste the work
  in. Every skill already handles a missing helper itself, by running the same check in a fresh
  pass and saying that is what it did. The README now says that, so the README and the ten
  skills give one answer instead of two.

## 1.0.0, 2026-09-08

First versioned release. All ten skills and the bundled `research-paper-auditor`.

Changed in this release:

- **research-document-reviewer**: the defender pass moved out of the helper and into the
  skill itself, as a deliberately separate pass, with four refutation questions and a kill
  log shown at Gate 2. Deciding whether a comment survives is a judgment, and a helper
  that kills a real concern removes the comment the author most needed.
- **research-document-auditor**: the second reader now answers four numbered questions and
  compares each severity against the three definitions the skill states, instead of judging
  whether a severity is fair. Adjusting a severity is the skill's call, reported at Gate 2.
- **research-proposal-drafter**: the audit split into two passes. A helper checks that the
  references resolve, that their form is right, that citations and list entries match, and
  that the checkable facts hold. Claim support, academic English, and AI slop moved to a
  separate pass by the skill, because judging how a draft reads is not a lookup. The helper
  no longer proposes replacement wording outside a corrected reference entry.
- **research-defense-questions**: the second reader reports an ungrounded question and
  changes nothing. The skill does the dropping and reports every drop at Gate 2.
- **Nine skills**: the second stop is now marked with CHECKPOINT, so both promised stops
  are labelled. research-english-editor is unchanged here: it designs one stop and says so.
- **Every skill**: `license` and `metadata.version` added to the frontmatter.
- **Repository**: LICENSE file added (CC BY 4.0).
