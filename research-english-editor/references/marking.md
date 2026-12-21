# How to mark the changes, by file type

The marking routes for research-english-editor. Read the general rules and the one route
that fits my file.

## Every route

Never overwrite my original or an earlier edit: `draft.docx` becomes `draft_edited.docx`,
with a number added if that name is taken. Number every change, and use the same numbers
in the list you hand me. Never put one change inside another. A withdrawn change keeps its
number, marked withdrawn, and no other change takes it.

Whichever route, rejecting every change must give me back my own document word for word.
Check it before you hand the file over, and fix any marker that fails.

## Word (.docx)

Real Word tracked changes: each change a deletion plus an insertion carrying the change
number, so rejecting it gives my own sentence back exactly. The changes carry my name as
their author, or `Author` where my document names none, never the name of a tool. If your
tool cannot set that name, say so in your first message. If your tool cannot write
tracked changes, say so in your first message, before you edit, and use the Markdown
route. Never hand back a Word file that looks clean but was rewritten.

## LaTeX (.tex)

The changes go in comments, and the file still compiles. Comment out my original line in
full and put your replacement live underneath, in a numbered block:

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

Where one line needs more than one change, use one block for that line and put the number
of every change in all three markers: `% [1, 2] BEGIN`, `% [1, 2] INS`, `% [1, 2] END`.
The new line then holds all these changes. The numbered list still shows each change on
its own, so I can accept one and reject the other.

## Markdown, plain text, or text pasted in the chat

Write both versions in one numbered marker:

```
The data {1: was analysed -> was analyzed} using SPSS.
```

Left of the arrow is my text, right of it yours. Leave one side empty to add or remove:
`{2: -> ,}` adds a comma. Wrap the smallest piece that captures the change.

## PDF with no editable original

Hand me the numbered list of changes and the questions, and say so before you start.
