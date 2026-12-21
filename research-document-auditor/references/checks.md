# Audit checks

The checks for research-document-auditor. Run every check that applies to the document,
and name a check that does not apply instead of skipping it.

Contents: severity; Check 1, references and citations; Check 2, claims and facts; Check 3,
numbers and statistics; Check 4, consistency; Check 5, overclaiming; Check 6, the format
rules I named.

**Severity.** Every finding gets one.

- **Major**: a referee or an examiner would count it against me, such as a reference that
  does not exist, a wrong author or title in a reference, a pointer to a table, figure, or
  section that does not exist, a number that contradicts its table, or a claim the design
  cannot support.
- **Medium**: wrong, and fixed in a minute once seen, or a claim a source supports only in
  part or whose support was not found, such as a year off by more than one, wrong page
  digits, an entry cited as a journal article whose only record is a working paper, or a
  table the text still calls by its old number.
- **Minor**: form only, such as a missing DOI, an abbreviated journal name, or
  inconsistent decimals.

**Check 1: references and citations.** Count the entries in the reference list and state
the count. For every entry, search the exact title plus the first author's surname and
compare title, authors, venue, and year against the record you retrieve, never against the
document. Use a scholarly index such as Crossref or OpenAlex where you can reach one. Do
not answer from memory: if you cannot run a search, report this check as not
run and go on to the next.

Check the form of every entry and in-text citation against APA 7, or the style I named
(APA: surname and initials, sentence-case title, italic journal and volume, "et al." from
three authors, the DOI as a full https://doi.org/ link). Re-resolve every DOI and confirm
the title and first author match; a DOI that resolves to another paper is worse than a
missing one. Never take a DOI from a pattern or from my document unchecked.

Report each entry as confirmed, corrected (the wrong field named and the corrected entry
written out), or not found (the searches named, never softened to "possibly correct"). For
a book, chapter, report, thesis, or working paper, also search the publisher's or issuing
body's page and a library catalogue. A working paper, book, chapter, or dissertation that
the scholarly index does not hold is not a finding. List it as not in the index, so I can
check it myself. It becomes a finding only where the entry claims a journal, volume, and
pages that no record supports.

A record with the right title and other authors, or the right authors and a clearly
different title, is never matched to the entry. Report it as possibly invented or
miscited, Major. A working paper, forthcoming, or in-press citation may have been
published since. Search for the published version; where you find it, give the new
reference. Minor.

Take a corrected entry's details from one record, and never merge two results that look
like the same paper. Name every citation without an entry and every entry never cited. Do
not flag a year off by one (online-first against print), a missing issue number, or a
surname in capitals; flag a year off by two or more, or an author or title mismatch. Flag
a work listed twice, such as a working paper and its published version, by both names.

**Check 2: claims and facts.** Three passes over the same text.

First, every claim that needs support and stands without a reference, such as what prior
research found or why the question matters. Quote it and say what kind of source would
support it. Suggest a source, with its DOI, only one you confirmed exists and read enough
of to see that it supports the claim; never from memory.

Second, every factual claim that can be checked: a statistic, a date, a regulation, a
finding attributed to a paper. Give the result and quote the source you checked it
against. What you could not check, say so.

Third, checking that a citation is real is not checking that it says what the sentence
claims. Do that for the claims I name, or, where I name none, for at most five claims the
document rests on. Quote the source passage with its page and give one verdict: supports,
partly, does not support, not found, or no full text. An abstract alone gives no verdict.
Does not support is Major; partly and not found are Medium; no full text means not
checked.

**Check 3: numbers and statistics.** Every number in the text that also appears in a table
or figure, with the place of each. A number in the text that appears nowhere else is a
finding: say where it came from, or that you cannot tell. Watch for a table renumbered in
revision that the text still calls by its old number. Check every claim the text makes
about a table cell by cell: the sign, the column, the significance level, and phrases such
as "robust across all specifications". A table read from PDF text may have shifted
columns: check the page itself, or say the table was read as text.

Where the document reports statistics (otherwise say it reports none), also check:

- the sample size in the text, each table, and the degrees of freedom, and whether the
  subgroups add up to the total;
- a test statistic without its degrees of freedom or p-value, and an effect size missing
  where the style requires one;
- p-values against their statistics where the ingredients are printed, and against the
  words: a result the text calls significant while its table does not is a finding;
- from a coefficient and its standard error, the t value; each confidence interval against
  its estimate and standard error; the stars against the p values and the table note;
- values that cannot be what they claim, such as a correlation outside minus one to plus
  one or percentages that do not sum;
- rounding and decimal places used inconsistently for one quantity.

Recompute only from numbers the document prints. Where your tool can run code, do every
recomputation in code and put the expression and its result in the finding. Where it
cannot, write the arithmetic out in full. A total you only read is not checked, and a
recomputation you cannot show is reported as not run, never as a mismatch. Where I gave
you my data output, compare every number in the tables and text against it and quote both;
a disagreement is Major even where the document agrees with itself. A check that needs
data you do not have is not run; say what you would need. Never open a raw data file
yourself: only code may read it, and that code prints no rows.

**Check 4: consistency.** Terms used in more than one sense, variables named differently
in different chapters, a hypothesis stated one way early and another way in the results,
and sample sizes that change between sections. Text never finished is Major: a placeholder
such as [TODO] or [CITE], a note to myself, an empty section, a paragraph pasted twice.
Every table, figure, section, appendix, equation, and hypothesis the text names exists
under that number and is referred to, the numbering has no gap or repeat, and a paragraph
that announces the structure matches it.

**Check 5: overclaiming.** Sentences that state more than the design supports: causal
verbs for a correlational design, a finding called established on one study, a limitation
acknowledged in one chapter and forgotten in the conclusion, a prediction phrased as a
result. Read the abstract, the contribution sentence, and the conclusion against the
document's own limitations, robustness discussion, and any null result. A headline claim
the document concedes against elsewhere is Major, with both quotes. A claim that the
document itself bounds where it makes it, or in a limitations passage it points to, is not
a finding.

**Check 6: the format rules I named.** Only those from the intake, each met or not met,
with the measurement beside it, such as the word count against the limit.

A check that found nothing is reported as clean, with the number of items it checked.
