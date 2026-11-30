# Yoga-Doc

Tap where it hurts. Get three yoga poses to ease the pain.

[Try the live demo](https://adityabal.com/demos/yoga-doc) · [Project page](https://adityabal.com/projects/yoga-doc)

<!-- how-i-built-it:start -->
## How I built it

The questions I'd expect with the laptop closed, answered. Also on [adityabal.com](https://adityabal.com/projects/yoga-doc#how-i-built-it).

This repo is the open-source version: a Vite app that calls Claude Haiku 4.5 from the browser with your own Anthropic API key. The answers below describe the live demo on adityabal.com, which runs the same interface on Cloudflare Workers AI.

### How does it work, end to end?

1. A visitor taps one of 14 body zones on the live demo. The browser sends only the zone id.
2. The /api/yoga route checks the origin, a per-IP limit of 10 requests a minute, and a Turnstile human check that issues a 30-minute signed session cookie.
3. It checks the demo's kill switch and daily cap in D1, then builds the prompt on the server from the zone id.
4. Llama 3.3 70B on Workers AI streams three poses back as plain text. If the AI is unavailable or the cap is used up, the page shows sample poses and says so.
5. One anonymous row goes into D1: the demo, the outcome and a salted hash of the IP. No prompt and no raw IP is stored.

### Why this stack?

- **Live demo: An Astro route on Cloudflare Workers calling Llama 3.3 70B on Workers AI.** No third-party API key is involved.
- **Open-source version: A Vite app that calls Claude Haiku 4.5 straight from the browser with the visitor's own Anthropic key, deployed to GitHub Pages.** It's a static site on GitHub Pages, so there's no server to hide a key on. Each visitor's own key stays in their browser, keeps mine out of the repo, and keeps the bill with the person using it.

### Which database, and why?

- **D1 (adityabal-demos)** holds the kill switch and daily cap per demo, a count of requests per day, and the anonymous request log. The cap and kill switch can be changed with one SQL command, without redeploying.

### Why these design decisions?

- **Fixed body zones, not free text.** The prompt is built on the server, so visitors can't inject instructions.
- **A daily cap of 70 requests.** The PDF RAG demo shares the same free 10,000 Workers AI neurons a day, so both were capped lower when it launched.
- **A body map and three poses per answer.** People in pain know where it hurts, not what to call it, so a tap is faster and more accurate than typing, and fixed zones keep the prompt on the server. Three poses gives a choice without turning quick relief into a routine to plan.
- **Beginner-only poses, a stop-if-sharp-pain line and a not-medical-advice note on every result.** It touches health, and the model can't examine anyone. Limiting it to beginner poses with a stop rule trades advanced guidance for a worst case of a gentle stretch.

### What AI did, and what I decided

Claude Code wrote the code, and every commit is co-authored with it. My part was the problem, the fixed-zone design that blocks prompt injection, the safety rules, and the guards that keep a public AI demo inside a free budget.

### What I'd change

- Measure whether it helps: a one-tap 'did this ease it?' after each answer, counted in the existing D1 log. I'd also have a yoga teacher review the poses per zone, and have the model pick from that reviewed set instead of writing poses freely.
<!-- how-i-built-it:end -->
