# Read My Destiny with Vera: sales page

This repository holds the whole sales page: a static site with no server and no database.

- `index.html`: the sales page. The visitor enters a birth date, then Vera's video reading plays: PART-1, then the karmic-tail clip, the life-area clip and PART-2.
- `thanks.html`: the page buyers return to after paying on ClickBank.
- `n7/`: the current cut of the videos. `n7/v/`: the videos, wide (1280x720) and tall (720x1280); phones get the tall one. `n7/c/`: the subtitles. `n7/manifest.json` and `n7/v/index-*.json`: lengths and the index the player uses to join the parts without a break.
- `p/`: the posters.

## Connecting ClickBank (do this before selling)

Open `index.html` and find `const CONFIG` near the bottom. Fill in:

| Field | What to enter |
|---|---|
| `clickbankVendor` | your ClickBank account nickname |
| `clickbankItem` | the product's item number (default `1`) |
| `price` | the price shown on the page |
| `guarantee` | the money-back guarantee text (leave it empty to hide it) |
| `reviewBar` | `true` shows a seek bar with the minute under the video, for checking the videos. **Set it to `false` before selling** |
| `leadUrl` | optional: the URL of an email form (Mailchimp, ConvertKit…). The email field appears only when this is set |

In ClickBank, set the product's **Thank You Page** to the `thanks.html` address of this site.

Until `clickbankVendor` is filled in, the order button shows a "not connected yet" notice instead of taking payment.

## Viewing and hosting

- Online: Settings → Pages → Deploy from branch `main`, folder `/ (root)`. The site then lives at `https://<user>.github.io/<repo>/`.
- On a computer: download the ZIP and run a local web server in the folder, for example `python -m http.server`, then open `http://localhost:8000`. Opening `index.html` by double-click won't load the videos.
- Any static host works: Netlify, Cloudflare Pages, Vercel, or your own hosting.
