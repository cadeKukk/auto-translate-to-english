# Auto Translate to English

A Chrome extension that detects the language of a webpage and replaces its text with English in place, without a click.

![The bundled test page before (left: French, German, Spanish and Japanese) and after the extension runs (right: all English; the code sample and the translate="no" line stay as they were)](docs/screenshots/before-after.png)

The bundled [test page](test.html) before and after the extension loads, captured in Chrome 156 on 2026-11-04. The English paragraph, the code sample and the line marked `translate="no"` are left alone, and so is the input's placeholder. The page also has [an image fixture](test-image.png) for OCR translation; it isn't repainted at the moment (see [Known issues](#known-issues)), so it isn't shown here.

## How it works

```mermaid
flowchart LR
  page["Web page"] -->|text nodes| content["content.js"]
  content -->|"translate (batched)"| bg["background.js<br/>service worker + cache"]
  bg -->|HTTPS| google["translate.googleapis.com"]
  content -->|"images near the viewport"| bg
  bg -->|OCR request| off["offscreen.js<br/>Tesseract.js"]
  popup["popup.js"] <-->|"status, show original, re-translate"| content
  popup -->|settings| storage[("chrome.storage.sync")]
  storage --> content
```

`content.js` finds the page's text, sends it to the service worker in batches and writes the English back into the same elements. The service worker calls Google's public translation endpoint and keeps an in-memory cache. Images go through an offscreen document that runs Tesseract, then their recognised text is translated the same way.

## Features

- **Automatic language detection** — uses Chrome's built-in detector to identify the page language, plus per-segment detection so mixed-language pages are handled correctly.
- **In-place replacement** — text is swapped directly in the page's own elements, so layout, styling, and interactivity are untouched.
- **Dynamic content support** — new text added by infinite scroll, single-page apps, chat feeds, etc. is translated as it appears.
- **Smart skipping** — pages already in English are left alone, as are code blocks, inputs, URLs, numbers, and elements marked `translate="no"` / `.notranslate` (full list [below](#what-gets-translated)).
- **Show original** — flip back to the untranslated page at any time from the popup.
- **Per-site control** — disable translation globally or for specific sites.
- **No API key required** — uses Google's public web translation endpoint, with caching to minimize requests.
- **Text in images** — recognizes text inside images with on-device OCR (Tesseract), translates it, and repaints the image with English text over the original (Google Lens-style). Toggleable in the popup.

![Clicking the test page's button three times: a French, a German and a Spanish paragraph appear and each turns into English a moment later, then all the text is switched to the original and back](docs/screenshots/live-content.gif)

Text added after the page loads, on the bundled test page. Each click adds a paragraph in French, German or Spanish, and the extension replaces it. At the end the page is switched to the original text and back, as the popup's **Show original** button does. Recorded at normal speed in headless Chrome on 2026-12-12.

## What gets translated

| Translated | Left as it is |
| --- | --- |
| Text in the page, including buttons and links | Form fields: typed text, placeholders, dropdown options, `<input type="submit">` labels |
| `alt` text and `title` tooltips | The page title in the browser tab, and `aria-label` |
| Labels inside inline SVG, such as charts | `<code>`, `<pre>`, `<kbd>`, `<samp>`, `<var>` and `<time>` |
| Web components with an open shadow root | Text the visitor can edit (`contenteditable`) |
| Frames that load an `http`, `https` or `file` page | Frames written inline with `srcdoc` |
| Text added while the page is open | Anything marked `translate="no"` or `class="notranslate"` |

If Chrome is sure the page is English, only text in other scripts (Japanese, Russian, Arabic and so on) is translated, so a French sentence on an English page stays French.

### Sentences with links or bold text

Each piece of text between two tags is translated on its own. A link, bold word or italic word in the middle of a sentence splits it, and the pieces are translated without seeing each other. The same sentences with and without a tag, from a run on 2026-12-31:

| Source | With the tag | Without it |
| --- | --- | --- |
| Elle ne *mange* jamais de viande, mais elle aime le poisson. | She doesn't many never meat, but she likes fish. | She never eats meat, but she loves fish. |
| Ich **rufe** dich morgen Abend nach der Arbeit an. | I cover you tomorrow evening after work. | I'll call you tomorrow evening after work. |

If a sentence reads oddly, use **Show original** in the popup to check it.

## Installation

1. Open Chrome and go to `chrome://extensions`.
2. Turn on **Developer mode** (toggle in the top-right corner).
3. Click **Load unpacked**.
4. Select this folder (the one with `manifest.json` in it).
5. Visit any non-English webpage — it translates automatically.

## Usage

Just browse. Pages in other languages are translated to English automatically a moment after they load.

Click the extension icon to:

- See the detected language and how many text segments were translated.
- Toggle auto-translate globally or for the current site.
- Switch between the translation and the original text.
- Look for text that was missed (**Translate again**). Text that is already translated isn't sent a second time.

<img src="docs/screenshots/popup.png" width="300" alt="The extension popup on the test page: a green dot with Translated from Spanish and 8 text segments replaced, three switches (Auto-translate, Enable on this site: localhost, Translate text in images), and the buttons Show original and Translate again">

The popup on the bundled test page, captured in headless Chrome on 2026-11-23 with the extension loaded unpacked. The popup was opened as a tab and pointed at the test page's tab; its status, switches and buttons are the real ones. It names one language per page, the one Chrome's detector reports, which on this mixed-language page was Spanish.

## Testing

After loading the extension, serve this folder and open the test page:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080/test.html
```

It has French, German, Spanish and Japanese text, an English paragraph and code that should stay as they are, an image for OCR, and a button that adds foreign-language text after load so you can watch it get translated. Use **Show original** in the popup to switch back. Translation needs a network connection even for a local page.

To open `test.html` as a `file://` page instead, turn on **Allow access to file URLs** for the extension on `chrome://extensions`.

## What leaves your browser

- **Page text.** Every piece of text the extension decides to translate is sent over HTTPS to `translate.googleapis.com`, Google's public translation endpoint. That includes text on pages you are signed in to. Turn the extension off for a site in the popup if you don't want its text sent.
- **Image text.** OCR runs inside the browser (Tesseract compiled to WebAssembly, bundled in `vendor/`). The image itself is not uploaded; only the lines of text recognised in it go to the same translation endpoint. The OCR language data is downloaded from `tessdata.projectnaptha.com` the first time a language is needed.
- **Settings.** The three switches and the list of disabled sites are stored in `chrome.storage.sync`, which Chrome syncs to your Google account if sync is on. Translations are cached in memory only and are gone when the service worker stops.

There is no account, API key or analytics.

### Permissions

| Permission | Why it is asked for |
| --- | --- |
| `<all_urls>` (host) | Read and replace text on any page, and fetch a page's images for OCR |
| `storage` | Save the popup's switches and the disabled-sites list |
| `scripting` | Inject `content.js` into tabs that were already open at install time, or after the extension is reloaded |
| `activeTab` | Access to the tab the popup is opened on |
| `offscreen` | Open the hidden page that runs Tesseract (a service worker can't host it) |

## Known issues

**Failed translations aren't reported or recovered.** If the translation endpoint can't be reached, the popup says "Nothing needed translating". Each piece of text is retried three times; after that it stays in the original language until the page is reloaded, even if you press **Translate again**.

**Text added while the original is showing.** It isn't translated when you switch back with **Show translation**. Scrolling the page picks it up.

**Text in images is not translated at the moment.** In Chrome 158 the Tesseract worker fails to start: the offscreen page logs `Failed to execute 'importScripts' on 'WorkerGlobalScope': The script at 'chrome-extension://…/vendor/worker.min.js' failed to load`, and the image is left as it was. Page text is not affected. Reproduced on the bundled test page on 2026-11-23.

**Turning the extension off and on again on an English page.** After the switch goes off and back on, foreign text added to that page later is not translated until the page is reloaded.

**Stylesheets inside inline SVG.** A `<style>` inside an inline `<svg>` is treated as page text. If its class names or comments aren't in English they get translated too, and the drawing can lose its styling.

## Image translation notes

- Images are processed only as they approach the viewport, one at a time, to keep pages responsive. Small images (icons, thumbnails) are skipped.
- The OCR language model for the page's detected language is downloaded once (a few MB) and cached, so the first foreign-language image on a new language takes longest.
- OCR works best on clear, horizontal text (banners, screenshots, memes). Stylized logos, handwriting, and text on busy photos may be missed — those are left untouched rather than repainted badly.
- CSS `background-image` text is not supported, only `<img>` elements.

## Files

| File | Purpose |
| --- | --- |
| `manifest.json` | Extension manifest (Manifest V3) |
| `background.js` | Service worker that performs translation requests and caching |
| `content.js` | Finds, translates, and replaces page text; watches for dynamic content |
| `popup.html/css/js` | Toolbar popup UI |
| `offscreen.html/js` | Offscreen document that runs the Tesseract OCR engine |
| `vendor/` | Bundled Tesseract.js runtime (OCR) |
| `icons/` | Extension icons |
| `make_icons.py` | Script that generated the icons (not needed at runtime) |
| `test.html`, `test-image.png` | Multi-language test page and its OCR image |
| `docs/screenshots/` | README images |
