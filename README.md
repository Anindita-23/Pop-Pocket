# The Pop Pocket

*A little pressure. A softer landing.*

The Pop Pocket is a small, tactile bubble-wrap playground for the in-between moments. Hold a bubble, let the plastic gather under your pointer, then release and watch it softly deflate.

## The feel

- **Press and hold** to build pressure and gently swell a bubble.
- **Move while holding** to shift the creases and glossy highlight; a soft plastic crinkle follows your hand.
- **Release** to pop the bubble into a round, dulled pocket.
- **Start a new sheet** to watch fresh wrap settle over the old one.
- **Toggle sound** whenever you want a quieter session.
- **Use a keyboard**: focus a bubble and press `Enter` or `Space` to pop it.

## Run it

There is no build step or package install. Open `index.html` in a modern browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Built with

A single HTML page, CSS, and vanilla JavaScript. The bubble sheet is generated in the browser; pressure, folds, deflation, and sheet placement are CSS animations. Audio uses the Web Audio API alongside the reference bubble-pop recordings.

Google Fonts provides DM Sans, DM Mono, Fraunces, and Cormorant Garamond. The pop recordings are served by [bubblespop.netlify.app](https://bubblespop.netlify.app/), so sound playback requires an internet connection. Browser audio may begin after the first user interaction.

## Deploy with Vercel

Import the repository into Vercel and deploy it as a static site. Because `index.html` is at the repository root, no framework preset, build command, or configuration file is needed. Vercel will serve it as the site homepage.

You can also deploy from the Vercel CLI with `vercel` from the project folder.

## Security note

The page uses a restrictive Content Security Policy. Its inline application script is authorized by a SHA-256 hash; if you change the inline JavaScript, update the matching hash in the CSP meta tag or the browser will block the app. External fonts and pop audio are limited to their respective hosts.
