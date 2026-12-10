# ADLY — ad compliance pre-check

Creators upload an ad (image, video or text). They choose the countries where it will run and get a **red / yellow / green light per country**. Each light comes with feedback on what to fix and what already passes. When every light is green, the company reviews the ad in its queue and can **approve and post** it.

Open `index.html` in a browser to run it. No build step is needed.

- **Rule check**: runs on the ad text and the ticked facts. It covers ad disclosure, absolute claims, "free", fake urgency, medical, weight-loss and green claims, alcohol, tobacco, gambling, finance and crypto, minors, AI and retouched images, discounts, reviews, comparisons, and local-language rules. Countries: LT, DE, FR, PL, UK, US.
- **AI visual review** (hosted version only): reads the image or 3 frames from the video and adds findings the rules cannot see.
- **Storage**: the hosted version keeps a shared queue between creators and the company. Opened locally, it falls back to the browser's localStorage.

This is an automated pre-check, not legal advice.
