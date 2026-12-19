# Free Until…

**Find out what you can finish for $0 before you start.** Each test takes one everyday task through to the final file. [Suggest a test or report a change](https://github.com/wzhang35/free-until/issues/new).

## 001 · Can I change one word in a PDF for free?

I needed to move a meeting from **Friday** to **Monday**. I tried five online editors with the [same one-page PDF](001/meeting.pdf), without signing in, starting a trial or paying.

**For a quick fix, try [Sejda](https://www.sejda.com/pdf-editor).** Choose Text, click the sentence, change the word and apply changes. The site lists three free tasks per hour. [PDFescape](https://www.pdfescape.com/) also worked if you're willing to cover the word and position new text yourself.

![Smallpdf and Sejda both showed Monday in the editor. At export Smallpdf offered a Pro trial and Sejda offered a download.](001/proof.png)

### Five results for “free pdf editor”

| Google position | Tool | What happened in the browser | What to know |
| --- | --- | --- | --- |
| 2 | [Canva](https://www.canva.com/pdf-editor/) | After file selection I stayed on the landing page. | **Unverified.** I couldn't confirm guest editing or export. |
| 3 | [Adobe Acrobat](https://www.adobe.com/acrobat/online/pdf-editor.html) | Acrobat showed an error after upload. | **Unverified in this run.** Adobe's FAQ says adding text is free and changing existing body text requires Pro. |
| 5 | [Smallpdf](https://smallpdf.com/edit-pdf) | I could change the word in the preview. Download offered a seven-day Pro trial. | [Edit Text had a crown](001/smallpdf-before.png). Adding a new text box is a separate feature. |
| 6 | [PDFescape Online](https://www.pdfescape.com/) | **$0 download** via Whiteout and Text. | [Direct editing is limited](https://support.pdfescape.com/hc/en-us/articles/360026444112-Adding-or-Modifying-Text). I matched the font and aligned the word by hand. |
| 8 | [Sejda](https://www.sejda.com/pdf-editor) | **$0 download** after editing the original line. | [The upload screen](001/sejda-start.png) lists 200 pages or 50 MB and three tasks per hour. I didn't test the maximum. |

[Save the five-tool comparison](001/results.png) · [See the discussion that inspired this test](https://www.reddit.com/r/pdf/comments/17z3sfh/)

### Did Friday survive the whiteout?

I expected to find the old word underneath. In this file, **both downloads contained Monday once and Friday zero times** when I extracted the text. The sentence stayed on one line and I saw no watermark on either page. This simple check says nothing about secure redaction.

![PDFescape after Whiteout and Sejda after a direct edit, with the corresponding downloaded pages. Both show Monday.](001/files.png)

| Full screenshots | Start | Edit | Export | Downloaded PDF |
| --- | --- | --- | --- | --- |
| Smallpdf | [Landing page](001/smallpdf-start.png) | [Monday](001/smallpdf-edit.png) | [Pro prompt](001/smallpdf-download.png) | Stopped before trial |
| PDFescape | [Original](001/pdfescape-start.png) | [Whiteout](001/pdfescape-whiteout.png) | [Text aligned](001/pdfescape-download.png) | [Open PDF](001/pdfescape.pdf) |
| Sejda | [Limits](001/sejda-start.png) | [Monday](001/sejda-edit.png) | [Download](001/sejda-download.png) | [Open PDF](001/sejda.pdf) |

<details>
<summary>How to reproduce · 19 December 2026</summary>

I used an AI agent to operate Chrome and inspect the files. The sample came from one personalized [Google search](https://www.google.com/search?q=free+pdf+editor&hl=en) in English with a US location. I took the first five distinct web editors in the organic results. Positions 1 and 7 were Reddit discussions and 4 was an XDA article. I skipped ads and the AI overview. Results can vary by location, account and date.

The input is a fictional meeting notice with selectable text in Helvetica. I retried stalled pages, including Canva and Adobe in regular Chrome after the automated session couldn't open them. A browser error doesn't establish a price or an account requirement. The comparison images use cropped screenshots and renders of the downloaded PDFs.

To repeat the check, open each file and inspect the page, then run these commands with Poppler installed.

```sh
pdftotext -layout 001/meeting.pdf -
pdftotext -layout 001/pdfescape.pdf -
pdftotext -layout 001/sejda.pdf -
```

This test covers a single text PDF. Scans, complex layouts and repeated use were outside its scope.

</details>
