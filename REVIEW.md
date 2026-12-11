# Cosmilume — 15s Wellness Instagram Reel Review

## Creative Calls
- **Format & Safe Zone:** Built at `1080×1920` (9:16 vertical, 15s total, 30 fps) with all readable typography, ritual cards, and the Cosmilume logo framed inside Instagram Reels' safe zone (`--safe-zone reels`).
- **Four-Beat Arc:**
  1. **Hook (`0–3.5s`, `compositions/hook.html`)**: Opens immediately on warm alabaster (`#FAF6EE`) with an expanding golden breath orb and `"Pause. Take one slow breath."` visible at frame 0, then transitions via a sharp deep-sage iris out of the orb.
  2. **Contrast (`3.5–7.2s`, `compositions/noise.html`)**: Shifts to deep botanical charcoal (`#1E241E`) with `"Loud mornings. / Restless nights. / Your mind deserves quiet."` highlighted in warm gold, wiping upward into sunlit dawn.
  3. **Ritual (`7.2–11.4s`, `compositions/ritual.html`)**: Presents three staggered, high-contrast ritual cards (`01 Breathe`, `02 Move`, `03 Reflect`) before flooding to pure white.
  4. **Payoff (`11.4–15.0s`, `compositions/outro.html`)**: Lands seamlessly on `#FFFFFF` with `assets/cosmilume-logo.jpg` (`COSMILUME — REDISCOVER YOUR INNER LIGHT`) and a subtle `"MINDFUL WELLNESS · DAILY RITUAL"` pill held cleanly to 15.0s.
- **Editability:** All headlines, step labels, closing tag, and brand colors are exposed as Studio variables in `index.html`.

## Verified Checks & Observations
- **Measured:** `npx hyperframes check --safe-zone reels --json` passed (`ok: true`) with 0 errors and 0 warnings across `lint`, `runtime`, `layout`, `contrast` (18/18 checked passed), and `craft` (120 samples).
- **Inspected Visually:** Opened `review-beats.jpg`, `review-seam-01.jpg`, `review-seam-02.jpg`, `review-seam-03.jpg`, and `review-phone.jpg` (360 px width).
- **Sound:** Delivered silent because no HeyGen account sign-in or local audio model is configured (`audio_none` info finding). An ambient audio track can be added anytime via `<audio id="bgm" ...>` in `index.html` or by signing in to HeyGen.

## Weakest Shot & Next Iteration
- The built-in tagline inside `COSMILUME YELLOW.jpg` (`"REDISCOVER YOUR INNER LIGHT"`) uses a very fine serif weight; if viewed on a small phone screen it is legible but delicate. With more time, pairing a gentle ambient audio bed and optionally extracting a vector/transparent mark would allow placing the logo directly over colored grounds.
