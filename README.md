# 🎙️ Podcast Steroid

**File sizes, downloads and sponsorship maths for creators.**

Built for podcasters and audio creators: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Episodes & guests** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Podcast Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Episode file size: Minutes = 42, Bitrate (kbps) = 128 → **40.32 MB**
- Upload time: File size (MB) = 40, Upload speed (Mbps) = 20 → **0.27 minutes**
- Storage per year: Episodes per year = 52, File size (MB) = 40, Backup copies = 2 → **4.16 GB/year**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/podcast-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Episodes & guests board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Episode file size** (MB)
- **Upload time** (minutes)
- **Storage per year** (GB/year)
- **Sponsorship revenue** (€/episode)
- **Monthly ad revenue** (€/month)
- **Audience growth projection** (downloads)
- **Completion rate** (%)
- **Production hours per episode** (hours)
- **Transcript word count** (words)
- **Bitrate for target size** (kbps)
- **Break-even downloads** (downloads)
- **Listener hours per episode** (hours)

## Honest limits

- Estimates from the bitrates, rates and audience numbers you enter. Platform analytics, ad fill and sponsor pricing vary widely; treat revenue figures as scenarios, not promises.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
