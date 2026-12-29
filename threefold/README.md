# Threefold Charts — language router

**Live URL: https://peterwoncho.github.io/mypage/threefold/**

A single static page (GitHub Pages, no build step, no external requests, ~26 KB) used as the
link-in-bio target for `@threefoldchart` (Instagram) and TikTok.

- Korean visitors → `https://litt.ly/threefoldcharts` — 얼리버드 7,900원 (정가 29,000원) · 30분 이내 발송
- Everyone else → `https://payhip.com/b/7WX2k` — $9 Early Bird (Reg. $19) · delivered within 24 hours

## Why the URL is under /mypage/threefold/

The Pickle GitHub connection (GitHub App token) can read/write the repositories it is installed on,
but it is **not permitted to create new repositories** — both `gh repo create` (GraphQL
`createRepository`) and `POST /user/repos` return `403 Resource not accessible by integration`.
`PeterWonCho/mypage` is the only public repo the connection can write to and it already serves
GitHub Pages (`main` / root), so the router was deployed as the `threefold/` folder there.

- Repo: https://github.com/PeterWonCho/mypage (folder `threefold/`)
- Commit: `2ac711c` (first deploy), see `git log` for later
- The existing `mypage/index.html` (2023 버킷리스트) is untouched.

If a dedicated public repo is later needed (`threefold-links`), create it from the GitHub web UI
and copy this `index.html` to its root, enable Pages → `main` / `/`. Then the clean URL becomes
`https://peterwoncho.github.io/threefold-links/`. No code change needed.

## How it decides

1. `?stay=1` — never auto-redirect; the visitor picks a card.
2. `?lang=ko` / `?lang=en` (also accepts `ko-KR` etc.) — force that language and go there right away.
3. Otherwise: `navigator.languages` / `navigator.language` starting with `ko`, or
   `Intl.DateTimeFormat().resolvedOptions().timeZone === 'Asia/Seoul'` → Korean; anything else → English.

The page never redirects to a blank screen: both cards render immediately (the chosen language's card
is shown on top with a "For you / 추천" badge), and the destination opens after a 1.5-second countdown
with a progress bar that can be cancelled with **Stay on this page / 자동 이동 취소** or by tapping
either card.

## Files

- `index.html` — the whole page (inline CSS/JS, inline SVG star map, favicon data URI).
- `build.py` — regenerates `index.html` (deterministic star field).
- `test_router.py` — QuickJS logic tests for the inline script (16 cases).
- `qa_shots.py` + `shots/` — local headless Chromium QA (isolated from the remote browser):
  en-GB/Europe/London → Payhip, ko-KR/Asia/Seoul → litt.ly, `?lang=`, `?stay=1`, cancel, 360/390/1280 widths.
- `README.md` — this file.

## Local preview

Open `index.html`, e.g. `index.html?lang=ko`, `index.html?lang=en`, `index.html?stay=1`.

No analytics tag is included: no Threefold Charts GA4 property exists yet, and the KWC ID
(`G-2F8CKMEC23`) must not be reused. `<meta name="robots" content="noindex, follow">` keeps this
gateway page from competing with the litt.ly / Payhip sales pages in search.

## Copy rules respected

No hanja, no exaggerated or predictive claims, no personal data (name / birth date) anywhere.
