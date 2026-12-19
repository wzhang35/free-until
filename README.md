# Free Until…

**Find out what you can finish for $0 before you start.** Each test takes one everyday task through to the final file. [Suggest a test or report a change](https://github.com/wzhang35/free-until/issues/new).

## 001 · Can I change one word in a PDF for free?

**Use [Sejda](https://www.sejda.com/pdf-editor) for a quick typo fix.** Select **Text**, click the line, make the edit and apply changes. The [upload screen](001/sejda-start.png) lists three free tasks per hour and a limit of 200 pages or 50 MB.

I checked 11 Google results for “free PDF editor” with a $0 budget, no sign-in and no trials. I got four edited files back. All four showed **Monday** on the page. When I extracted the text, two still contained **Friday**.

![Four free PDF downloads showed Monday. Text extraction found only Monday in Sejda and PDFescape, and both Friday and Monday in the SimplePDF and iLovePDF overlays.](001/word-check.png)

### Try the files yourself

Open the [original meeting notice](001/meeting.pdf) and compare it with each download. Search for Friday, or run the text extraction commands below. PDF viewers can handle overlapping text differently.

| Download | How I changed the word | What pdftotext found |
| --- | --- | --- |
| [Sejda PDF](001/sejda.pdf) | [Edited the existing line](001/sejda-edit.png) and [downloaded](001/sejda-download.png). | Monday only |
| [PDFescape PDF](001/pdfescape.pdf) | Used [Whiteout](001/pdfescape-whiteout.png) on the [original](001/pdfescape-start.png), then [aligned new text](001/pdfescape-download.png) by hand. [Online editing limits](https://support.pdfescape.com/hc/en-us/articles/360026444112-Adding-or-Modifying-Text). | Monday only |
| [SimplePDF download](001/simplepdf-download.pdf) | Placed [text with a white background](001/simplepdf-edit.png) over the [old word](001/simplepdf-start.png) using the [background option](https://simplepdf.com/help/faq/how-to-add-background). | Monday and Friday |
| [iLovePDF download](001/ilovepdf-annotated.pdf) | Used [Annotate](001/ilovepdf-before.png), a [white rectangle and text](001/ilovepdf-edit.png), then [downloaded](001/ilovepdf-download.png). The separate [Edit mode was still loading](001/ilovepdf-loading.png). | Monday and Friday |

These results apply to those exact steps. Covering a word can leave it in the document. Checking one text extractor cannot establish secure redaction.

### When did the price appear?

[Save the six-tool guide to prices and limits](001/results.png)

* **[PDF House](https://pdfhouse.com/pdf-to-edit)** disclosed a [subscription requirement for downloads](001/pdfhouse-terms.png) before upload. I stopped there.
* **[Smallpdf](https://smallpdf.com/edit-pdf)** advertised a [free editor](001/smallpdf-start.png) and marked [Edit Text with a crown](001/smallpdf-before.png). I could [type Monday](001/smallpdf-edit.png). Download opened a [seven-day Pro trial offer](001/smallpdf-download.png).

![Smallpdf offered a Pro trial at download. Sejda provided the edited PDF.](001/proof.png)

### Where the test stalled

These are my browser observations. I couldn't verify free export for these tools or tell how often other users encounter the same issues.

| Tool | Last step I could verify |
| --- | --- |
| [Canva](https://www.canva.com/pdf-editor/) | After file selection I stayed on the landing page. A [Canva Pro user](https://www.reddit.com/r/canva/comments/16sdtj1/) also reported a PDF they couldn't view after import. |
| [Adobe Acrobat](https://www.adobe.com/acrobat/online/pdf-editor.html) | Acrobat showed “Something went wrong” after upload. A [subscriber reported the same message](https://community.adobe.com/questions-9/bonjour-je-rencontre-un-probleme-d-acces-a-acrobat-online-1627173) when opening Acrobat Online. Separately, Adobe's FAQ says editing existing body text requires Pro. |
| [pdfFiller](https://edit-pdf.pdffiller.com/) | I [uploaded the file](001/pdffiller-start.png) and [changed the word](001/pdffiller-edit.png). Download showed [“Working on it”](001/pdffiller-export.png). |
| [Lumin](https://www.luminpdf.com/pdf-editor) | I chose the file on the [upload screen](001/lumin-start.png) and reached a [loading screen](001/lumin-loading.png). |
| [Xodo](https://xodo.com/pdf-editor) | [The filename appeared](001/xodo-start.png), but the PDF page didn't render and Download stayed disabled. |

[Why test this? Read the original user discussion.](https://www.reddit.com/r/pdf/comments/17z3sfh/)

<details>
<summary>How to reproduce · 19 December 2026</summary>

I used an AI agent to operate Chrome and inspect the files. I searched Google for [free pdf editor](https://www.google.com/search?q=free+pdf+editor&hl=en) in English with a US location and personalization on. I started with the first five distinct web editors on page 1 (positions 2, 3, 5, 6 and 8). I then checked pdfFiller, iLovePDF and PDF House from [page 2](https://www.google.com/search?q=free+pdf+editor&hl=en&start=10) and Lumin, Xodo and SimplePDF from [page 3](https://www.google.com/search?q=free+pdf+editor&hl=en&start=20). I skipped desktop apps, articles, forums and tools primarily for generating forms. Rankings can change.

The input is a fictional meeting notice with selectable text in Helvetica. I retried stalled pages, including Canva and Adobe in regular Chrome after the automated session couldn't open them. A browser error doesn't establish a price or an account requirement. The comparison images use cropped screenshots and renders of the downloaded PDFs.

To repeat the check, open each file and inspect the page, then run these commands with Poppler installed.

```sh
pdftotext -layout 001/meeting.pdf -
pdftotext -layout 001/pdfescape.pdf -
pdftotext -layout 001/sejda.pdf -
pdftotext -layout 001/simplepdf-download.pdf -
pdftotext -layout 001/ilovepdf-annotated.pdf -
```

This test covers a single text PDF. Scans, complex layouts and repeated use were outside its scope.

</details>
