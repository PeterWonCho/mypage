# Threefold Charts — language router

A single static page (GitHub Pages, no build step, no external requests) used as the
link-in-bio target for `@threefoldchart` (Instagram) and TikTok.

- Korean visitors → `https://litt.ly/threefoldcharts` — 7,900원 얼리버드 (정가 29,000원) · 30분 이내 발송
- Everyone else → `https://payhip.com/b/7WX2k` — $9 Early Bird (Reg. $19) · delivered within 24 hours

## How it decides

1. `?stay=1` — never auto-redirect; the visitor picks a card.
2. `?lang=ko` / `?lang=en` — force that language (shown first with the "For you" badge) and go there.
3. Otherwise: `navigator.languages` / `navigator.language` starting with `ko`, or
   `Intl.DateTimeFormat().resolvedOptions().timeZone === 'Asia/Seoul'` → Korean; anything else → English.

The page never redirects to a blank screen: both cards render immediately, and the chosen
destination is opened after a 1.5-second countdown (progress bar) that can be cancelled with
**Stay on this page / 자동 이동 취소** or by tapping either card.

## Files

- `index.html` — the whole page (inline CSS/JS, inline SVG star map).
- `build.py` — regenerates `index.html` (deterministic star field).

## Local preview

Just open `index.html`, e.g. `index.html?lang=ko`, `index.html?lang=en`, `index.html?stay=1`.

No analytics tag is included (no Threefold Charts GA4 property exists yet; the KWC ID must not be reused).
