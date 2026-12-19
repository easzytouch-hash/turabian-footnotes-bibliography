# Turabian Footnotes and Bibliography

A free Claude skill that helps students, lecturers and researchers write, check and correct footnotes and bibliographies in Turabian 9th edition (notes-bibliography style).

Many departments in Nigeria, particularly Islamic Studies, History, Religious Studies and the humanities in general, still demand Turabian footnotes, whilst most of the tools students meet online were built for APA. Hence, a good number of postgraduate students end up converting citations by hand, chapter after chapter, and the errors pile up. This skill was built to close that gap.

Built by [ECIS Ink Services](https://github.com/easzytouch-hash), Gombe, Nigeria.

## What it does

- **Writes new notes and bibliography entries** in Turabian 9th edition: a full note at the first citation of a work in each chapter, a shortened note afterwards, and a bibliography built from the same records so the two never disagree.
- **Audits and corrects existing footnotes.** It reads every note, identifies the source type, rewrites it to the right pattern and tells you what it changed and what it could not verify.
- **Converts APA or Harvard (author-date) to Turabian notes.** Every in-text citation becomes a footnote and the reference list becomes a bibliography. Details that author-date lists usually leave out (place of publication, full first names, month of issue) are looked up or flagged for you.
- **Covers the sources Nigerian researchers actually use**, to mention but few: oral interviews and personal communications, unpublished manuscripts, theses and dissertations, conference papers, archive collections, government publications, and the Qur'an and other sacred works.
- **Handles Arabic and Islamic names** in the bibliography (al- and el- ignored in alphabetising; Abu, Abd and Ibn alphabetised under those words).
- **Includes the thesis basics** from the manual: page ranges, dates, quotations, tables and figures, and a final checklist it runs before handing anything back.
- **Never invents a source detail.** A missing place, publisher, page or date is marked, for example `[PLACE?]`, and reported to you. It is not guessed.

Your department's own rules come first. Where the manual is silent, the skill says so, gives the closest adaptation and flags it for your supervisor, instead of presenting it as Turabian.

## Install (works on the free Claude plan)

Claude's help centre states that skills are available on the Free, Pro, Max, Team and Enterprise plans, and that all plans can upload their own skills. The requirement is that "Code execution and file creation" is switched on in your settings. See [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

1. Download [`turabian-footnotes-bibliography.zip`](turabian-footnotes-bibliography.zip) from this repository. Do not unzip it.
2. In Claude, go to **Customize**, then **Skills**, and upload the zip.
3. Make sure **Code execution and file creation** is on in Settings.

## How to use it

Invoke the skill, tell it what you need, and attach your chapter or paste your notes. For example:

- "Convert the APA citations in this chapter to Turabian footnotes and build the bibliography."
- "Check the footnotes in my Chapter Two against Turabian 9th edition."
- "How do I cite an oral interview I conducted in Gombe in March 2026?"
- "Write the footnote for Qur'an 2:255 using the Sahih International translation."

It will tell you what it changed and what it could not confirm. Please check its work against your department's handbook before submission; final approval belongs to your supervisor.

## Limits

- This release is the skill guide only. The helper scripts built alongside it, for automatic footnote insertion into Word files, are still being tested and will be added later.
- Online lookups of missing details depend on the search tools connected to your Claude account. Without them, missing details are flagged for you to supply.
- It follows the 9th edition of the manual. If your department uses an older edition or its own variant, tell it so at the start.

## Acknowledgements

Turabian style belongs to its authors and publisher: Kate L. Turabian, *A Manual for Writers of Research Papers, Theses, and Dissertations*, 9th ed. (Chicago: University of Chicago Press, 2018). This skill is an independent study aid, it is not endorsed by the University of Chicago Press, and it does not replace the manual. Section numbers in the skill point to the manual so you can confirm each rule there.

## Licence

Released under the [MIT Licence](LICENSE). The licence covers the original work in this repository by ECIS Ink Services. It does not cover the Turabian manual itself.

## Feedback

Found a problem or have an idea? Please open an issue on this repository.
