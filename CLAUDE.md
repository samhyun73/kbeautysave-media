# CLAUDE.md — kbeautysave-media

Daily content pipeline for the @kbeautysave Olive Young Global affiliate accounts. A daily scheduled Claude session clones this repo, follows `RUNBOOK.md`, renders a reel, and schedules it in Buffer (Instagram, Facebook, YouTube Shorts). Read `RUNBOOK.md` before doing anything; it is the source of truth for the daily steps and content rules.

## Stack
- Python 3 (numpy, scipy) — `tools/bgm.py` synthesizes royalty-free BGM.
- Node + Playwright (global install, Chromium at /opt/pw-browsers) — renders HTML slides frame by frame.
- ffmpeg — assembles slides, crossfades, loudness-normalizes audio (-14 LUFS).
- Fonts: Noto Sans/Serif CJK (KR/SC/JP) from the system. No web fonts (network is blocked in the workspace).
- Publishing: **Buffer** connector (org 6ac09e1778721e574b910296; IG, FB, YouTube channels — IDs in RUNBOOK). Metricool (brand 7131683) is analytics-only. Media is served from this public repo via raw.githubusercontent.com URLs pinned to a commit hash.

## Layout
- `tools/make_reel.py` — spec JSON → animated 9:16 reel (+ cover `frame1.png`, + Pinterest `pin.png` if the spec has `pin`). Visual system v2 "rice mist & celadon"; Hangul topic word watermark; beat-grid timing. **Every Short looks and sounds different (user decision 2026-11-18)**: the spec `seed` picks the hook ground (blush / celadon / dark / mist) and the slide transition; `tools/bgm.py` uses the same seed for key, chord progression, drum feel and melody; `voice_short.py` uses it for the headline-band colours. So give every day's spec (and voice spec) a new seed — the next number after the previous day's.
- `tools/bgm.py` — BGM generator (moods: calm 84 bpm, bright 96 bpm; keep in sync with `BPM` in make_reel.py; seed varies key/progression/drums/melody).
- `tools/keywords.py` + `.github/workflows/keywords.yml` — free daily YouTube keyword check (autocomplete + top-10 results via yt-dlp) run in Actions; output on the `keywords` branch. RUNBOOK step 1 requires it before writing any upload copy.
- `tools/events.py` + `.github/workflows/events.yml` — daily 07:17 KST render of Olive Young Global's live banners/events per shipping market (US/CA/UK/AU/JP/PH); output on the `events` branch. RUNBOOK step 1 reads it before the topic is picked.
- `tools/check_post.py` — quality gate. Must pass before anything is scheduled.
- `tools/voice_short.py` + `.github/workflows/voice-short.yml` — **voice Shorts pilot** (Typecast narration + Pixabay/Coverr stock footage, ~30 s; Coverr clips need "🎥 Stock footage: Coverr" in the post copy (meta.json "attribution")). Renders only in GitHub Actions (keys in repo Secrets; the workspace can't reach these APIs). Flow: `candidates` → Claude looks at candidates.jpg and pins clip ids in the spec → `render` → Claude checks stills and runs the gate → Buffer (no user approval since 2026-11-18). Review files live on the `voice-previews` branch, never on main. Specs: `specs/voice/`. Content: a real viewer question, answered with concrete steps (where, how much, which tool, how long), one common mistake. **No discount code or link in voice Shorts** — not in the video and not in any description/caption; the last scene and the copy point to the profile ("The shopping link is in my profile"); `#oliveyoungaffiliate #ad` stays (user decision 2026-10-12). Voices rotate per Short (Daeun → Krista → Eunkyung → Seohyeon, `VOICES` in the tool; spec `voice_id` overrides) — user decision 2026-10-12. Optional avatar intro (user decision 2026-10-16: Google Vids preset avatar **Avery**, 3D cartoon, e.g. "Today's Korean beauty word" hook): first scene `{"avatar": "assets/ai/<file>.mp4", "trim": [..], "say": caption text}` uses the clip's own voice, keeps the provider watermark (never crop/cover/remove it), never shows products, results or first-person experience; meta.json `ai_generated: true` → turn on the AI-generated flag when scheduling (Buffer `isAiGenerated` on IG/YouTube) and tick "altered or synthetic content" on YouTube. Google Vids free tier: 6 AI clips/avatars per month combined. Avatar prompts always spell out Avery's outfit and background (template in `assets/ai/README.md`, user request 2026-10-16). Cadence: **6 voice Shorts a week, Mon–Fri + Sun 19:00 KST on IG + FB + YouTube (user decision 2026-12-30**, W52 review; Mon/Wed/Fri/Sun from 2026-11-18; Tue–Fri before that, but human-present-only meant 0 Shorts for 3 weeks). Length 27–33 s; pick topics the stock footage can show (RUNBOOK "Voice Short scripts"). **The unattended daily run makes and schedules them itself, with no approval step (user decision 2026-11-18)**: RUNBOOK step 5v (spec → candidates → pick clips from candidates.jpg → render → gate + stills → Buffer). Unattended Shorts use stock footage only (no avatar intro: Google Vids is manual, so `ai_generated` stays false). If any step fails, the run posts the slide reel instead and tells the user. The slide reel still goes into the manual kit every day (X, Weibo, Pinterest). No closing comment question, open on the viewer's problem (RUNBOOK "Voice Short scripts"). A human-present session may still make a Short ahead of time; the daily run then sees it queued in Buffer and skips 5v.
- `specs/YYYY-MM-DD-<slug>.json` (+ `-zh.json` for Weibo; `-tiktok.json` only in the 10-14..10-20 history — TikTok paused 2026-10-20) — one spec per day.
- **TikTok is paused (user decision 2026-10-20)**: no TikTok video, caption or post.md section until the user resumes it.
- `specs/YYYY-MM-DD-x2-<slug>.json` / `-x3-<slug>.json` — the two extra X reels (user request 2026-11-26: 3 X reels a day, RUNBOOK step 3d).
- `media/YYYY-MM-DD/` — published files: `reel.mp4`, `reel_x2.mp4`, `reel_x3.mp4` (X only), `reel_zh.mp4`, `cover.png`, `pin.png`, `post.md` (the user's manual posting kit).
- `topics.md` — topic log; never repeat a topic from the last 30 entries.
- `out/` — scratch renders (git-ignored).

## Commands
```
python3 tools/make_reel.py specs/<file>.json out/<date>          # render
python3 tools/check_post.py --spec specs/<file>.json --video out/<date>/<slug>.mp4 --caption caption.txt [--platform instagram|facebook|youtube|tiktok|x|weibo|pinterest]
```

## Never
- Never put the affiliate link (a URL) in any caption, comment, frame or pin. Exception (user decision 2026-10-03): Instagram/Facebook captions say the code and shopping link are **in the profile** — the user keeps them in the bio. Other platforms stay code-only (TikTok/X: no code either, since 2026-10-08).
- Never claim medical effects, never invent personal experience or testimonials.
- Never omit `#oliveyoungaffiliate` + `#ad` (Weibo `#广告#`). Code benefit ("Extra 5% off with code KBEAUTY73") goes in YouTube/Weibo/Pinterest copy and the video CTA; IG/FB captions point to the profile instead and must keep `@oliveyoung_global` on IG; TikTok/X copy has no code line and is a detailed how-to (X = 3–4 post thread) — user decision 2026-10-08, see RUNBOOK "TikTok & X copy".
- Never schedule if `check_post.py` fails — fix and re-render, or stop and tell the user.
- Never double-post: check Buffer `list_posts` for the day first. Never schedule in Metricool (free plan counts each network; it runs out mid-month).
- Don't hand-build images or videos outside `tools/`; change the generator instead so every day stays consistent.
- Don't force-push or rewrite history on `main` (published raw URLs point at commits).

## Scope of the daily scheduled run (guardrails)
The unattended daily run may write only: `specs/` (incl. `specs/voice/`), `media/`, `topics.md`, `LEARNINGS.md` (the weekly review run: `reports/` and `LEARNINGS.md` only) — dispatch the read-only `keywords.yml` and `events.yml` research workflows (results on the `keywords` / `events` branches) and `voice-short.yml` in `candidates` / `render` mode on voice days (results on `voice-previews`; never `voices`) — and schedule at most **one Buffer post per channel** (Instagram, Facebook, YouTube) per day — three in total, never more — on weekdays and on Sunday (voice Short); Saturday stays manual-kit only.
It must NOT edit `tools/`, `RUNBOOK.md` or `CLAUDE.md` on its own. If it thinks a rule or tool should change, it writes the proposal in `LEARNINGS.md` and in its message to the user, and a human-present session makes the change. Every change is a normal git commit, so the history is the audit log.

## Weekly review (Observe step)
Every Monday a separate scheduled run pulls last week's performance from Metricool (Instagram reels IGRE*, Facebook reels) and Buffer (YouTube Shorts: `list_posts` with includeMetrics) and writes `reports/YYYY-Www.md`: one row per post (date, topic, emotion, views, reach, likes, saves, shares, comments, watch/retention where available, plus share rate = shares/reach and save rate = saves/reach), the top and bottom posts, what the winners have in common (hook style, emotion, topic type, length; judge by share and save rate first), and 2–3 concrete suggestions for this week's topics/hooks. Durable lessons go into `LEARNINGS.md`. The daily run reads the latest report before picking a topic.
Data sanity: a post with 0 views/reach 48 h+ after publishing is almost always a data/permission problem (or a platform restriction), not a real result — flag it to the user instead of drawing conclusions from it.

## LEARNINGS.md
Append-only log of what went wrong or what was learned (failed schedules, gate failures, platform errors, things the user corrected). One dated line each, newest at the bottom. Read it before a run so the same mistake isn't repeated.

## Working principles (adapted from Karpathy's guidelines, forrestchang/andrej-karpathy-skills, MIT)
1. **Think before changing**: state your assumptions; if a request is ambiguous and a wrong guess is costly (anything published), ask or stop instead of guessing.
2. **Simplicity first**: the smallest change that does the job; no speculative options, flags or "might need later" features in `tools/`.
3. **Surgical changes**: touch only what the task needs; don't refactor or reformat working code (old specs must keep rendering).
4. **Goal-driven**: define a checkable success test first (gate passes, stills look right, Buffer status `scheduled`) and iterate until it is met — then report the observed result, not the intent.

## Working on the tools (spec → plan → build → test → review)
Changes to `tools/` go in small steps: describe the change, render one existing spec before/after, extract stills (`ffmpeg -ss`) and look at them, run `check_post.py`, then commit. Keep old specs rendering — they are the regression set.
