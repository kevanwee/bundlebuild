---
name: bundlebuild
description: Assemble a court or hearing bundle from PDFs, with continuous page numbers, a linked index and bookmarks, after checking for missing, unreadable or scanned files. Use for "put together the bundle", "paginate these exhibits", "make a bundle of authorities", or checking a bundle before filing.
---

# bundlebuild

Turn a set of PDFs into one paginated, indexed bundle.

## Before you start

- Run the `bundlebuild` command; do not redo its work by hand. If the command is not found, ask the user before
  installing it from GitHub:
  `python -m pip install "bundlebuild @ git+https://github.com/kevanwee/bundlebuild.git"`.
  If it cannot be installed, say that the check was not run.
- Work only from files the user supplied or named. Never use an example from this skill's own folder
  as if it were the user's document.
- Every document must be a PDF. If one is not, ask the user to supply a PDF. Do not
  install a converter without asking.
- Ask for the court's or tribunal's directions on order, page numbers and volume size. Until you have
  them, call the order a proposal. Do not describe it as the court's usual practice.

## Workflow

1. Read every file in the user's folder, not only its name. List the files that will not go in, and why.
2. **Hold back anything that may be privileged or confidential**: notes of calls or meetings, anything
   prepared for or by lawyers, advice, internal emails, drafts, and "without prejudice" letters. Leave
   it out of `bundle.yaml` and quote the words that raised the doubt. Add it only when the user, having
   seen that, says to include it.
3. Run `bundlebuild init bundle.yaml` and replace the sample entries. Take each title and date from the
   document itself. If it has no date, write `Undated`. Do not guess from the file name.
4. Show the user the proposed order and index before building.
5. Run `bundlebuild check bundle.yaml`. Fix each error. Report each warning: a page with no text layer
   needs OCR before it can be searched.
6. Run `bundlebuild build bundle.yaml`. Do not use `--skip-check`.
7. Open the result. Compare the index with the first and last page of several documents, including the
   last one, and check that no page number covers text.

For a second volume, set `volume` and `start_page`. For authorities, add `citation` to each document. The
build then also writes a `.citecheck.json` list that `citecheck` can read.

## Rules

- Correct a mistake in `bundle.yaml` and build again. Never edit the finished PDF.
- The index pages are not numbered. Page 1 is the first page of the first document. Tell the user if the
  directions require something else.
- Page numbers already printed on a document stay. Move the new ones with `stamp.position` if they clash.
- The lawyer decides what is privileged, confidential or relevant. You only raise the question.
- Do not file or serve the bundle.

**Report:** documents held back and why, first. Then the bundle's location, documents and pages, warnings
that remain, other files left out, and what the
lawyer must confirm.
