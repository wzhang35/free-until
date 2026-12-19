# Free Until…

**What can you finish for $0?** Real tasks, screenshots and files you can check. [Suggest a test or report a change](https://github.com/wzhang35/free-until/issues/new).

<a name="001"></a>

## 001 · Can I change one word in a PDF for free?

**[Sejda](https://www.sejda.com/pdf-editor) let me change the original text for $0.** Upload a PDF with selectable text, choose **Text**, click the line, edit, then **Apply changes → Download**. No sign-in, trial or visible watermark in my test. [3 free tasks per hour](001/sejda-start.png).

I checked 11 Google results for “free PDF editor” and got **5 downloads**. Four were free without signing in. I signed in for Canva. [Save the 8-tool guide](001/results.png).

![Are “free” PDF editors really free? I checked 11 Google results to change Friday to Monday. Sejda, PDFescape, SimplePDF and iLovePDF let me download without paying or signing in. I signed in for Canva. All five PDFs showed Monday, but the SimplePDF and iLovePDF overlays left Friday searchable.](001/word-check.png)

### Can you find Friday?

Download the [SimplePDF version][overlay] and the [Sejda version][direct]. Open both in a PDF reader and search for `Friday` with **Ctrl+F** or **⌘F**. Apple PDFKit found it once under “Monday” in the first file and zero times in the second. [Get the original PDF][source] to compare.

**Covering a word can leave it searchable.** These results describe the exact steps below. PDF readers can handle overlapping text differently. Finding no matches does not prove a document was securely redacted.

| Editor | What I did | Download the PDF |
| --- | --- | --- |
| [Sejda](https://www.sejda.com/pdf-editor) | [Edited the original line](001/sejda-edit.png) and [downloaded](001/sejda-download.png). The [upload page](001/sejda-start.png) lists up to 200 pages or 50 MB. | [Monday only][direct] |
| [PDFescape](https://www.pdfescape.com/) | Used [Whiteout](001/pdfescape-whiteout.png) on the [old word](001/pdfescape-start.png) and [positioned the new one by hand](001/pdfescape-download.png). [Why Whiteout?](https://support.pdfescape.com/hc/en-us/articles/360026444112-Adding-or-Modifying-Text) | [Monday only][whiteout] |
| [SimplePDF](https://simplepdf.com/) | Placed [new text with a white background](001/simplepdf-edit.png) over [Friday](001/simplepdf-start.png) using the [background option](https://simplepdf.com/help/faq/how-to-add-background). | [Friday and Monday][overlay] |
| [iLovePDF](https://www.ilovepdf.com/edit-pdf) | Used [Annotate](001/ilovepdf-before.png) to add [a white box and new text](001/ilovepdf-edit.png), then [downloaded](001/ilovepdf-download.png). The separate [Edit mode kept loading](001/ilovepdf-loading.png). On a retry, its tooltip said “Premium feature.” | [Friday and Monday][annotated] |
| [Canva](https://www.canva.com/pdf-editor/) | Got a [sign-in prompt](001/canva-signin.png) after [choosing the file](001/canva-start.png). After signing in, I edited the imported text directly. | [Monday only, new line][canva] |

### What changed after sign-in?

**Canva suggested PNG for a PDF I’d just edited.** I chose **Download → PDF → Digital**. I got the file without a payment or trial prompt. I couldn't confirm this account was on the standard Free plan.

* **Check the line breaks.** Friday and Monday both have six letters. In my Canva export, Monday wrapped onto the divider.
* **Check the author field in document properties.** My export included a name. I removed identifying metadata from the [public copy][canva] and verified that the page pixels and extracted text still matched.

<details>
<summary>Compare the original line with Sejda and Canva</summary>

![The original notice and the Sejda PDF keep the sentence on one line. In Canva’s download, Monday sits on the horizontal divider below.](001/line-break.png)

</details>

**Adobe Acrobat** says [its free online editor can annotate but cannot change existing body text](001/adobe-faq.png). [Adobe’s FAQ on accounts](https://www.adobe.com/acrobat/online/pdf-editor.html#:~:text=Do%20I%20need%20an%20Adobe%20account) says downloading an annotated PDF requires sign-in.

I saw [“Something went wrong”](001/adobe-error.png) after selecting the file as a guest. After the Google sign-in flow, I got the same error opening Acrobat without a file. I couldn’t verify export or determine the cause.

### When did I see a trial or subscription?

* **[Smallpdf](https://smallpdf.com/edit-pdf)** advertised a [free editor](001/smallpdf-start.png) and marked [Edit Text with a crown](001/smallpdf-before.png). I could [change Friday to Monday](001/smallpdf-edit.png). Download opened a [7-day Pro trial offer](001/smallpdf-download.png). I stopped there.
* **[PDF House](https://pdfhouse.com/pdf-to-edit)** showed [a subscription requirement for downloads](001/pdfhouse-terms.png) before upload. I stopped before sending the file.

![The same edit in two editors. Smallpdf showed a trial offer when I clicked Download. Sejda gave me the file.](001/proof.png)

### Three more editors I couldn't finish testing

I didn't count loading screens as paywalls. The last column lists published terms I couldn't verify with this PDF.

| Editor | Where I got stuck | What the provider says |
| --- | --- | --- |
| [pdfFiller](https://edit-pdf.pdffiller.com/) | I [uploaded the file](001/pdffiller-start.png) and [changed the word](001/pdffiller-edit.png). Download showed [“Working on it”](001/pdffiller-export.png). | Eligible users can try it for a limited time. [No permanent free plan.](https://blog.pdffiller.com/pdffiller-free-version/) |
| [Lumin](https://www.luminpdf.com/pdf-editor) | I chose the file on the [upload screen](001/lumin-start.png) and reached a [loading screen](001/lumin-loading.png). | The free plan allows [3 documents per month](https://help.luminpdf.com/en/articles/12853624-key-things-to-know-about-lumin-s-pricing) across downloads, printing and external sharing. |
| [Xodo](https://xodo.com/pdf-editor) | [The filename appeared](001/xodo-start.png), but the page didn't render and Download stayed disabled. | [1 free file per day](https://xodo.com/pdf-editor#:~:text=You%20can%20edit%20and%20download%20one%20file). Xodo lists advanced text editing as a premium feature. |

[See the user discussion that inspired this test.](https://www.reddit.com/r/pdf/comments/17z3sfh/)

<details>
<summary>How I picked the 11 editors and checked the PDFs · 19 December 2026</summary>

I used an AI agent to operate Chrome and inspect the files. The task was to change Friday to Monday in the same one-page meeting notice. I searched Google for [free pdf editor](https://www.google.com/search?q=free+pdf+editor&hl=en) in English with a US location and personalization on. I started with the first five distinct web editors on page 1 (positions 2, 3, 5, 6 and 8). I then checked pdfFiller, iLovePDF and PDF House from [page 2](https://www.google.com/search?q=free+pdf+editor&hl=en&start=10) and Lumin, Xodo and SimplePDF from [page 3](https://www.google.com/search?q=free+pdf+editor&hl=en&start=20). I skipped desktop apps, articles, forums and tools primarily for generating forms. Rankings can change.

The test PDF uses selectable Helvetica text. I made no payments. I tried each site as a guest first. Canva prompted me to sign in twice when I picked a file. I then used Google sign-in for Canva and Adobe. I did not activate a trial. I didn't test scans, complex layouts or what happens after the free quota.

The middle column of the first image shows crops of the downloaded PDFs rendered by Apple PDFKit. The right column shows the end of the sentence returned by PDFKit, including punctuation. The yellow highlight is mine. PDFKit search and Poppler text extraction agreed on which files contained Friday, although different readers may change the spacing and word order.

From the repository root, run this with Poppler installed.

```sh
for file in 001/*.pdf; do
  echo "$file"
  pdftotext -layout "$file" -
done
```

To reproduce the exact text in the image on macOS with Swift installed, run this in Terminal.

```sh
swift -e '
import Foundation
import PDFKit
for path in CommandLine.arguments.dropFirst() {
    guard let pdf = PDFDocument(url: URL(fileURLWithPath: path)) else { continue }
    print(path, pdf.findString("Friday", withOptions: .caseInsensitive).count, "matches")
    print(pdf.string ?? "")
}
' 001/*.pdf
```

</details>

[source]: https://raw.githubusercontent.com/wzhang35/free-until/main/001/meeting.pdf
[canva]: https://raw.githubusercontent.com/wzhang35/free-until/main/001/canva-digital.pdf
[direct]: https://raw.githubusercontent.com/wzhang35/free-until/main/001/sejda.pdf
[whiteout]: https://raw.githubusercontent.com/wzhang35/free-until/main/001/pdfescape.pdf
[overlay]: https://raw.githubusercontent.com/wzhang35/free-until/main/001/simplepdf-download.pdf
[annotated]: https://raw.githubusercontent.com/wzhang35/free-until/main/001/ilovepdf-annotated.pdf
