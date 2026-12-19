# Free Until…

**What can you finish for $0?** Real tasks, screenshots and files you can check. [Suggest a test or report a change](https://github.com/wzhang35/free-until/issues/new).

[002 · QR codes](#002) &nbsp;·&nbsp; [001 · PDF editors](#001)

<a name="002"></a>

## 002 · Can a “free” QR code expire after you print it?

**Yes. A QR service can stop forwarding scans when a trial ends.** One [Reddit user in Canada](https://www.reddit.com/r/wedding/comments/1t4npls/qr_codes_on_invites/) reported spending about C$200 to print 150 wedding invitations and about as much again to keep the QR code working.

I checked five Google results for “free QR code generator.” **Two sites gave me a file that stored my URL directly, with no payment or sign-up.**

![Can a free QR code expire? On QR Code Generator by Bitly, tracking on led to sign-up. The provider deactivates dynamic trial codes when the 14-day trial ends. With tracking off I got a direct JPG for $0. Four more sites and their limits are compared below.](002/free-until.png)

**For a fixed link**, I’d use [QRCode Monkey](https://www.qrcode-monkey.com/). Paste the URL, leave **Statistics and Editability** off and click **Create QR Code → Download PNG**. A sign-up ad appeared, but my file downloaded without an account. [Try the PNG](002/monkey.png) · [See both downloads](#002-results)

### What does “free” cover?

| Site | What happened as a guest | What the provider says |
| --- | --- | --- |
| [QR Code Generator by Bitly](https://www.qr-code-generator.com/) | **Scan tracking** was [on by default](002/qrcg-on.jpg). I reached [sign-up](002/qrcg-signup.jpg). Switching it [off](002/qrcg-off.jpg) gave me a **$0 JPG**. | [Dynamic trial codes stop forwarding when the 14-day trial ends](https://support.qr-code-generator.com/hc/en-us/articles/7665013224205-I-received-a-message-saying-that-my-QR-Codes-will-be-deactivated-What-does-that-mean). Static codes keep working. |
| [QR.io](https://qr.io/) | I entered the [same link](002/qrio-link.jpg). **Download QR Code** [asked for an account](002/qrio-prompt.jpg). | [Website URL defaults to dynamic](https://qr.io/types/website-url). After the [7-day trial](https://qr.io/faq), [dynamic codes pause and static codes continue](https://help.qr.io/en/articles/6977506-what-happens-to-my-qr-codes-and-account-when-the-free-trial-expires). |
| [Flowcode](https://app.flowcode.com/free-qr-code-generator) | **Download** [required registration](002/flow-required.jpg). | [Two free dynamic codes](https://www.flowcode.com/pricing). [500 scans is the analytics limit](https://support.flowcode.com/is-flowcode-qr-free-is-there-a-scan-limit-go-to-flowcode). Scans keep working. |
| [TEC-IT](https://qrcode.tec-it.com/en/Url) | I stopped at the [usage terms](002/tec-terms.jpg) before generating a code for a public flyer. | [Private, noncommercial use](https://qrcode.tec-it.com/en/Url#TOS). Commercial use needs written approval. |
| [QRCode Monkey](https://www.qrcode-monkey.com/) | With [statistics off](002/monkey-source.jpg), I got a **$0 PNG** despite the [sign-up ad](002/monkey-ad.jpg). | [Static codes with no scan limit. Commercial use is allowed.](https://www.qrcode-monkey.com/#about) |

**Before printing**, scan the code in the final artwork and check the full address **before opening it**. If it matches the URL you entered, the generator doesn’t have to forward the scan. If it’s different, find out who controls the link and whether it depends on a trial. Your destination still needs to stay online.

**Already printed?** If you control the encoded URL, you can fix the page or redirect it. If the QR service controls it, ask about reactivation. For copies you still have, try [a sticker with a new static code](https://www.reddit.com/r/techsupport/comments/1ez2xam/used_a_free_qr_code_generator_now_the_code_has/). Cover the old code completely and test one copy first.

<a name="002-results"></a>

### 002 · Both settings asked me to sign up. Only one delivered the JPG.

I tried the same URL twice with **Scan tracking** on and twice with it off at [qr-code-generator.com](https://www.qr-code-generator.com/). **All four attempts showed a sign-up prompt.** With tracking on I got no guest download. With it off, the JPG arrived both times, even with [this prompt](002/qrcg-after.jpg) still on screen.

![Side-by-side screenshots of the two sign-up prompts. With tracking on I got no JPG. With tracking off I downloaded the JPG twice without signing up. The actual code is included so you can check the link.](002/scan-tracking.png)

Choose **Website**, turn **Scan tracking** off, leave the design unchanged and click **Download JPG**. Give it a few seconds, then check your Downloads folder. [The site documents this option.](https://support.qr-code-generator.com/hc/en-us/articles/7664248839053-How-can-I-create-a-Static-QR-Code-without-an-account)

| Original download | Dimensions | URL read offline |
| --- | --- | --- |
| [QRCode Monkey PNG](002/monkey.png) | 1155 × 1155 | `https://github.com/wzhang35/free-until` |
| [QR Code Generator JPG](002/qrcg-static.jpg) | 300 × 300 | `https://github.com/wzhang35/free-until` |

<details>
<summary>How I chose the five sites and checked the files · 20 December 2026</summary>

I used an AI agent to search Google for [free qr code generator](https://www.google.com/search?q=free+qr+code+generator&hl=en&gl=us) in English with US results and personalization on. I took the first five dedicated QR or barcode sites in [my organic results](002/google.jpg), at positions 1, 4, 5, 6 and 8. I skipped ads, the AI overview, two design suites and a browser extension. Rankings vary.

I wanted one fixed website link for a flyer. I entered the repository URL on four sites, left the designs at their defaults and stopped at TEC-IT’s usage terms. I made no payments, registered no accounts and started no trials. I tested guest downloads. The expiry, usage and scan limits above come from the linked providers. I didn’t wait for expiry or exhaust any quotas.

On the second tracking-on attempt I watched for a download for 15 seconds. Neither attempt produced a file. The two tracking-off downloads were byte-for-byte identical. I decoded the downloaded files offline using Apple Core Image and Vision. Both returned the exact URL I entered. I counted only downloaded files. Even the [tracking-on preview](002/qrcg-on.jpg) decoded to the original URL. I didn’t get a file with that setting, so I can’t say what the signed-in download would have contained.

To check both images on macOS with Swift installed, run this from the repository root.

```sh
swift -e '
import Foundation
import CoreImage
let reader = CIDetector(ofType: CIDetectorTypeQRCode, context: nil)!
for path in CommandLine.arguments.dropFirst() {
    let image = CIImage(contentsOf: URL(fileURLWithPath: path))!
    let links = reader.features(in: image).compactMap { ($0 as? CIQRCodeFeature)?.messageString }
    print(path, links)
}
' 002/monkey.png 002/qrcg-static.jpg
```

</details>

---

<a name="001"></a>
<a name="001--can-i-change-one-word-in-a-pdf-for-free"></a>

## 001 · “Free” PDF editors — free until you hit Download?

I checked **11 Google results** for “free PDF editor” to change one word in a [meeting notice][source]. Smallpdf and Sejda both let me change Friday to Monday. At **Download**, [Smallpdf offered a 7-day Pro trial](001/smallpdf-download.png). On Sejda, [I got the PDF for $0](001/sejda-download.png) without signing in.

![Free until you hit Download? Smallpdf offered a trial. Sejda gave me the file without sign-in and lists 3 free tasks per hour. PDF House disclosed a subscription before upload, Canva asked me to sign in when I picked the file, and iLovePDF marked Edit as Premium.](001/free-until.png)

**To fix a typo for $0**, open [Sejda](https://www.sejda.com/pdf-editor), upload a PDF with selectable text and choose **Text**. Click the line, edit it, then **Apply changes → Download**. I saw no watermark. The [upload page](001/sejda-start.png) lists 3 tasks per hour and up to 200 pages or 50 MB.

### Where did the free option end?

I got **4 downloads without paying or signing in** and **1 after signing in**. I stopped at a subscription notice on one site and a trial offer on another. Four other tests were inconclusive. [Compare the five downloaded PDFs](#001-results) · [Save the 8-tool guide](001/results.png)

| Editor | When | What happened in my test |
| --- | --- | --- |
| [PDF House](https://pdfhouse.com/pdf-to-edit) | Before upload | The site said [downloads require a subscription](001/pdfhouse-terms.png). I stopped before uploading. |
| [Canva](https://www.canva.com/pdf-editor/) | File selection | I had to [sign in](001/canva-signin.png). I downloaded via **PDF → Digital** without a payment prompt. I couldn't verify the account tier. |
| [iLovePDF](https://www.ilovepdf.com/edit-pdf) | Editing existing text | **Edit** was marked Premium on retry. I could cover the word in [Annotate](001/ilovepdf-edit.png) and [download for $0](001/ilovepdf-download.png) without signing in. |
| [Smallpdf](https://smallpdf.com/edit-pdf) | Download | The [free editor](001/smallpdf-start.png) marked [Edit Text with a crown](001/smallpdf-before.png). I could [change the word](001/smallpdf-edit.png). I stopped at the [7-day Pro trial offer](001/smallpdf-download.png). |
| [Sejda](https://www.sejda.com/pdf-editor) | Download | **$0, no sign-in** for a [direct text edit](001/sejda-edit.png). The site lists [3 free tasks per hour](001/sejda-start.png). |
| [PDFescape](https://www.pdfescape.com/) | Download | **$0, no sign-in** using [Whiteout](001/pdfescape-whiteout.png) and adding text by hand. |
| [SimplePDF](https://simplepdf.com/) | Download | **$0, no sign-in** using [new text on a white background](001/simplepdf-edit.png) to cover the old word. |

<details>
<summary>See the edit and the download screens side by side</summary>

![The same edit in two editors. Smallpdf showed a trial offer when I clicked Download. Sejda gave me the file.](001/proof.png)

</details>

<details>
<summary>Four inconclusive tests · Adobe Acrobat, pdfFiller, Lumin and Xodo</summary>

**Adobe Acrobat** says [its free online editor can annotate but cannot change existing body text](001/adobe-faq.png). [Adobe’s FAQ on accounts](https://www.adobe.com/acrobat/online/pdf-editor.html#:~:text=Do%20I%20need%20an%20Adobe%20account) says downloading an annotated PDF requires sign-in.

I saw [“Something went wrong”](001/adobe-error.png) after selecting the file as a guest. After the Google sign-in flow, I got the same error opening Acrobat without a file. I couldn’t verify export or determine the cause.

I didn't count loading screens as paywalls. The last column lists published terms I couldn't verify with this PDF.

| Editor | Where I got stuck | What the provider says |
| --- | --- | --- |
| [pdfFiller](https://edit-pdf.pdffiller.com/) | I [uploaded the file](001/pdffiller-start.png) and [changed the word](001/pdffiller-edit.png). Download showed [“Working on it”](001/pdffiller-export.png). | Eligible users can try it for a limited time. [No permanent free plan.](https://blog.pdffiller.com/pdffiller-free-version/) |
| [Lumin](https://www.luminpdf.com/pdf-editor) | I chose the file on the [upload screen](001/lumin-start.png) and reached a [loading screen](001/lumin-loading.png). | The free plan allows [3 documents per month](https://help.luminpdf.com/en/articles/12853624-key-things-to-know-about-lumin-s-pricing) across downloads, printing and external sharing. |
| [Xodo](https://xodo.com/pdf-editor) | [The filename appeared](001/xodo-start.png), but the page didn't render and Download stayed disabled. | [1 free file per day](https://xodo.com/pdf-editor#:~:text=You%20can%20edit%20and%20download%20one%20file). Xodo lists advanced text editing as a premium feature. |

</details>

<a name="001-results"></a>

## 001 · What was in the five downloaded PDFs?

I changed **Friday** to **Monday** in the same PDF using five editors. Every download showed **Monday**. I could still find **Friday** in my SimplePDF and iLovePDF files.

![Five PDF downloads side by side. Sejda, Canva and PDFescape returned Monday only. SimplePDF with a white background and iLovePDF in Annotate mode showed Monday but retained Friday in the extracted text.](001/word-check.png)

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

### Two things to check if you use Canva

**Canva suggested PNG for a PDF I’d just edited.** I chose **Download → PDF → Digital**. I got the file without a payment or trial prompt. I couldn't confirm this account was on the standard Free plan.

* **Check the line breaks.** Friday and Monday both have six letters. In my Canva export, Monday wrapped onto the divider.
* **Check the author field in document properties.** My export included a name. I removed identifying metadata from the [public copy][canva] and verified that the page pixels and extracted text still matched.

<details>
<summary>Compare the original line with Sejda and Canva</summary>

![The original notice and the Sejda PDF keep the sentence on one line. In Canva’s download, Monday sits on the horizontal divider below.](001/line-break.png)

</details>

[See the user discussion that inspired this test.](https://www.reddit.com/r/pdf/comments/17z3sfh/)

<details>
<summary>How I picked the 11 editors and checked the PDFs · 19 December 2026</summary>

I used an AI agent to operate Chrome and inspect the files. The task was to change Friday to Monday in the same one-page meeting notice. I searched Google for [free pdf editor](https://www.google.com/search?q=free+pdf+editor&hl=en) in English with a US location and personalization on. I started with the first five distinct web editors on page 1 (positions 2, 3, 5, 6 and 8). I then checked pdfFiller, iLovePDF and PDF House from [page 2](https://www.google.com/search?q=free+pdf+editor&hl=en&start=10) and Lumin, Xodo and SimplePDF from [page 3](https://www.google.com/search?q=free+pdf+editor&hl=en&start=20). I skipped desktop apps, articles, forums and tools primarily for generating forms. Rankings can change.

The test PDF uses selectable Helvetica text. I made no payments. I tried each site as a guest first. Canva prompted me to sign in twice when I picked a file. I then used Google sign-in for Canva and Adobe. I did not activate a trial. I didn't test scans, complex layouts or what happens after the free quota.

The middle column of the [download comparison](#001-results) shows crops of the downloaded PDFs rendered by Apple PDFKit. The right column shows the end of the sentence returned by PDFKit, including punctuation. The yellow highlight is mine. PDFKit search and Poppler text extraction agreed on which files contained Friday, although different readers may change the spacing and word order.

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
