# Decision-Bouncer

A fork of [Bouncer](https://github.com/imbue-ai/bouncer) that adds support for a self-hosted decision layer.

## What's Added

- **Self-hosted provider**: [judge](https://github.com/rde9/judge) — *Judgement layer for Bouncer*, leveraging [Typesafe's Jev decision model](https://typesafe.ai/blog/introducing-system-one-models-and-jev).
- **Batched judging**: Sends queued posts in batches with structured metadata.
- **Hybrid rules**: Runs against server-side rules + extra sidebar filters.
- **Feedback & ID caching**: Shows server scores/attribution in the UI and caches X verdicts by tweet ID.

## Usage with `judge`

1. Set up and run [judge](https://github.com/rde9/judge) locally or on a VPS.
2. Build the extension without the Imbue backend:
   ```bash
   cd Bouncer
   npm install
   npm run build:no-ad
   ```
3. Open `chrome://extensions`, enable **Developer mode**, click **Load unpacked**, and select `Bouncer/`.
4. Open Bouncer **Settings**, select **Judge (self-hosted)**, fill in your **Server URL** and **Access Token**, and click **Test /health**.
5. Browse `x.com` — add temporary filter phrases in the sidebar if needed, inspect hidden posts via **View filtered**, and use **Restore** or the bounce button to feed labels back to `judge`.