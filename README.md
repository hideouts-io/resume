# Résumé website

A minimal static website that opens the checked-in résumé PDF. The HTML entry page redirects to `resume.pdf` and also provides a normal link to the same document.

[Open the website](https://resume.hideouts.io/) · [View the PDF](resume.pdf) · [Inspect the entry page](index.html)

## Contents

- [How it works](#how-it-works)
- [Preview locally](#preview-locally)
- [Update the résumé](#update-the-résumé)
- [Verification and limits](#verification-and-limits)
- [Privacy, contributions and licensing](#privacy-contributions-and-licensing)

## How it works

| File | Role |
| --- | --- |
| [`index.html`](index.html) | Responsive HTML entry page with a relative PDF redirect and a visible PDF link |
| [`resume.pdf`](resume.pdf) | The résumé document served to visitors |
| [`CNAME`](CNAME) | Custom-domain declaration for `resume.hideouts.io` |
| [`.nojekyll`](.nojekyll) | Keeps this static content out of Jekyll processing on GitHub Pages |

This is a document website, not a web application. It has no application screenshots, account system, backend, JavaScript bundle, package manager or build step. The PDF itself is the visual artifact.

## Preview locally

Open `index.html` in a browser, or serve this directory using an already installed Python 3:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/`. The browser should open the local PDF; if automatic navigation is disabled, select **Open résumé (PDF)**. Stop the server with Control-C when finished. No dependency installation is required.

## Update the résumé

1. Replace `resume.pdf` with the reviewed document, keeping that filename unless you also update both links in `index.html`.
2. Check the PDF's text, links, reading order, page size and accessibility in an actual PDF viewer.
3. Review document metadata and every contact detail for intentional public disclosure.
4. Preview the HTML entry page and PDF locally before submitting the change.

Keep `CNAME` aligned with the intended domain. Do not change domain or hosting configuration as a side effect of editing the document.

## Verification and limits

Check that the PDF loads, text remains selectable, hyperlinks point to the intended destinations and the document is usable at narrow screen sizes and high zoom. Verify both automatic navigation and the ordinary HTML link. A local file check does not establish that DNS, HTTPS or the hosted copy has updated.

No automated test suite or CI workflow is included. Publishing depends on the repository's configured hosting settings; this README does not claim a current deployment or a particular PDF revision is live.

## Privacy, contributions and licensing

The document is intentionally public. Do not add private addresses, identifiers, reference contact details or other information without the owner's approval. Changes should preserve the document's factual content and authorial intent.

Use focused pull requests for presentation or link corrections. See the [shared contribution guide](https://github.com/hideouts-io/.github/blob/main/CONTRIBUTING.md) for account-wide expectations. No license file is present; public availability does not grant a general reuse license for personal content.
