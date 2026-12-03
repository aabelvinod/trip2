# trip
Wanderer collecting stories, not souvenirs. I chase sunrises, off‑map trails, and local flavors — turning every trip into a new chapter of curiosity and growth.


## Tripledger 2.0 — Trek AI & Safety Center

- **Trek AI** is the floating robot button at the bottom right (above the "+" button). It opens a chat panel: full screen on phones, docked on tablets and desktops.
- **Safety** tab: emergency dial, trusted contacts, location, check-ins, emergency card. Works offline.
- **Home insights card:** safe daily spend, projected total, days left and an on-track check, calculated from your own records.
- **Desktop layout:** side navigation rail and a wider canvas from 1000px up.

Spend analysis, trip story, budget split and a starter packing list work with no setup. Chat, itineraries, destination guides and personalised packing need the AI backend:
1. `npm i -g wrangler && wrangler login`
2. `wrangler deploy worker/ai-proxy.js --name tripledger-ai --compatibility-date 2025-01-01`
3. `wrangler secret put ANTHROPIC_API_KEY --name tripledger-ai`
4. Optional variables: `ALLOWED_ORIGIN=https://aabelvinod.github.io`, `AI_MODEL=<model name>`
5. In the app: tap the Trek AI button, then the settings icon, and paste the Worker URL.

The API key lives only in the Worker. Trip data is shared with the AI only when the share switch is on.
