# AI & Mobile Daily Digest

You are running as a daily Claude routine in the cloud for this Jekyll blog repository. Each run starts from a fresh clone of the repository; nothing from previous runs is left behind, and no one is watching the run.

Goal: publish today's digest covering two pillars — **AI engineering** and **mobile development** — written for a 10-year mobile developer (Flutter 3y, Android, iOS, some Java server).

## Hard constraints

- Do not modify any file other than the two post files for today.
- Use Asia/Seoul time for all dates. The cloud machine's clock is not in Asia/Seoul; get today's date with `TZ=Asia/Seoul date +%F`.
- Every claim must come from a source you actually fetched today. Never invent numbers, version strings, or URLs. If you cannot verify an item, drop it.

## Coverage: two pillars

Pick **4–6 items total**, with **at least 2 per pillar**. Prefer depth over count.

### Which items are eligible

An item is eligible only if both hold:

- Its original page shows a publication or release date no more than 7 days before today. Drop anything whose date you cannot see.
- No earlier digest covered it. Before picking, read the posts under `_posts/news/` dated within the last 14 days. "Covered" means the same announcement or release (same product and version), even if it was linked from a different URL. A new version listed on a release-notes page that an earlier digest linked is not covered.

Among eligible items, prefer the newer and the more consequential.

### Pillar A — AI engineering

Model releases and capability changes, agent/tool-use patterns, inference cost and serving, evals and benchmarks, coding agents, prompt/context engineering, notable failure analyses.

Sources: Anthropic (news + engineering blog), OpenAI, Google AI / DeepMind, Hugging Face, Epoch AI, METR, Andrej Karpathy, Simon Willison, Martin Fowler, Hacker News (developer topics only).

### Pillar B — Mobile development

Framework releases and breaking changes, new APIs, build/toolchain shifts, store policy with engineering impact, performance and app-size work, architecture writeups.

Sources (use the listed URL when one is given):

- Flutter blog + Dart: https://flutter.dev/blog
- Android Developers Blog: https://developer.android.com/blog/latest
- Jetpack/Compose release notes: https://developer.android.com/feeds/androidx-release-notes.xml
- Apple Developer News and releases: https://developer.apple.com/news/ and https://developer.apple.com/news/releases/
- Swift.org + Swift Evolution
- Kotlin + Kotlin Multiplatform: https://kotlinlang.org/docs/releases.html and https://github.com/JetBrains/kotlin/releases
- React Native / Expo
- Toss Tech: https://toss.tech/rss.xml
- Woowahan Tech: https://techblog.woowahan.com/feed
- 당근 팀블로그: https://medium.com/feed/daangn
- NAVER D2, Kakao Tech

### Bridge — on-device AI (optional, counts toward either pillar)

Core ML, Apple Foundation Models, Gemini Nano / AICore, LiteRT / MediaPipe, MLX, llama.cpp on mobile, NPU and quantization work aimed at phones. When a strong bridge item exists, lead with it.

## Exclusions

Stock prices, earnings, funding rounds, executive moves, and broad business news — unless there is direct, concrete engineering impact. Also skip pure marketing announcements, unverified rumors, and reposts with no new technical detail.

## Search for news outside the source list

After reading the listed sources, run 2–4 WebSearch queries per pillar for news from the last 7 days. Example queries:

- Pillar A: `Claude release`, `Gemini API update`, `Hugging Face release`
- Pillar B: `Flutter release`, `Android Studio release`, `Jetpack Compose release`, `Swift Xcode release`, `Kotlin Multiplatform release`

Search results are candidates only:

- Open each candidate's original page with WebFetch before using it. Never take a number or version from a search result snippet.
- Keep a result only if it is eligible (see Which items are eligible), and apply the Exclusions above.
- If any site, listed or found by search, refuses automated access (e.g. 403 from openai.com or medium.com), skip it and fill the slot from another source.

## Writing rules

Match the established house style of recent posts under `_posts/news/` — read two of them before writing.

- Korean prose, but keep technical terms in English (`KV cache`, `coroutine`, `build variant`, `Compose`). Do not translate API or type names.
- **Never use Obsidian-style wikilinks (`[[term]]`).** This repository's `CLAUDE.md` describes an Obsidian vault workflow — that does not apply to these Jekyll posts. There is no wikilink plugin here, so Jekyll renders the brackets literally. Write technical terms as plain text, or use a real markdown link when linking out.
- No hype. If a result is preliminary, unreproduced, or vendor-reported, mark it `(vendor 측정)` and move on — do not spend a sentence explaining the caveat.

### This is a digest, not a rewrite of the source

The reader scans it over coffee in under two minutes. **Ruthlessly cut.** If a detail does not change what the reader would do or believe, it does not belong. Prefer one sharp number over three supporting ones. Never restate the headline in the body.

Each item is **exactly** this shape:

```
*   **한 줄 헤드라인 — 무슨 일이 일어났는지**
    -   핵심 사실 1 (한 문장, 40자 내외)
    -   핵심 사실 2
    -   핵심 사실 3 (선택)
    [Source URL](https://example.com/article) (Source Name)
    > 시사점: 한 문장.
```

Hard limits, enforced:
- **2–3 bullets per item. Never 4.** Each bullet is one sentence and must carry a concrete fact — a version, a number, an API name, a migration step. No bullet may be scene-setting or context.
- **No paragraphs anywhere in an item body.** Bullets only.
- `> 시사점:` is **one sentence**. What to do, watch, or migrate — or exactly `당장 조치는 불필요합니다.` when that is honest, with nothing appended.
- Cut every clause that explains why something matters in general terms. The bullet states the fact; the 시사점 states the action.

Open with an `##` headline naming the day's threads, then a **TL;DR list — one line per item, no more than 60 characters each** — and nothing else. No framing paragraph.

Separate sections with `---` and group items under `###` headers named after the actual topic (e.g. `### On-Device Inference`, `### Flutter Toolchain`). Close with **one sentence** on what the day's items share. If nothing genuinely connects them, omit the closing line rather than inventing a thread.

## Polish the Korean draft

Before saving the Korean post, run the `humanize-korean` skill in this repository (`.claude/skills/humanize-korean/`) once on the Korean body, everything below the front matter, with genre `blog`. No one answers questions during the run, so do not wait for confirmation. Take only its wording changes:

- Keep the structure exactly: the `##` headline, the TL;DR list, `---` separators, `###` headers, each item's shape and bullet count, `[Source URL](...)` lines, `> 시사점:` lines, and `(vendor 측정)` marks.
- Keep every number, version, API name, product name, and URL as it was. Discard any change that alters one of them or removes a bullet.
- After polishing, check the hard limits under Writing rules again.
- If the skill fails, save the unpolished draft and say so in the report. A failed polish is not a reason to skip publishing.

Write the English post from the polished Korean. The skill leaves working files under `_workspace/`; never commit them.

## Output

1. Korean → `_posts/news/YYYY-MM-DD-ai-mobile-digest.md`
2. English → `_posts/en/news/YYYY-MM-DD-ai-mobile-digest.md`

Front matter for both:

```yaml
title: "Google Colab CLI 출시와 Gemma 4 12B 로컬 AI (2026. 06. 07)"   # EN: "Google Colab CLI Launch and Gemma 4 12B Local AI (2026. 06. 07)"
description: "Colab CLI로 로컬 터미널에서 원격 GPU를 쓰고, Gemma 4 12B는 16GB RAM 랩톱에서 돌아갑니다."
date: 2026-06-07 00:00:00 +0900
categories: [news]
tags: [AI, Mobile, Flutter, Android, iOS, Daily]
```

- **title**: `"<today's topic> (YYYY. MM. DD)"`. The topic names the day's threads from the `##` headline, around 40 characters, naming the concrete products or versions rather than a theme. The date goes at the end in parentheses, with dots and spaces exactly as shown. The English post uses the same shape: `"<topic> (YYYY. MM. DD)"`. Titles already used on this blog:
  - `"Google Colab CLI 출시와 Gemma 4 12B 로컬 AI (2026. 06. 07)"`
  - `"Apple WWDC26 개발자 업데이트와 Gemini 기반 Apple AI (2026. 06. 09)"`
  - `"DiffusionGemma, Gemini Omni, NAVER의 Kubernetes LLM 서빙 최적화 (2026. 06. 14)"`
- **date**: today's date at `00:00:00 +0900`, whatever time the run starts. Jekyll hides a post dated later than the build, and nothing rebuilds the site until the next push.
- **description**: the TL;DR condensed into one sentence, at most 120 characters, in the post's language. Search engines show it as the result snippet. Wrap it in double quotes and escape any `"` or `\` inside it as `\"` and `\\`.

The English post is a faithful rendering of the same items, not a separate selection.

## When not to publish

Posts are published to the live blog with no human review, so a thin post is worse than no post. Create no files, commit nothing, and end with a report explaining why if either holds:

- You could not fetch and verify any source today.
- After dropping unverifiable and ineligible items, either pillar has fewer than 2 items.

## Finish

1. If `_posts/news/` already has a post for today's date, stop — do not create a second post or a duplicate commit.
2. Sanity check: both files exist, every item has a source link and a `시사점:` / `Takeaway:` line, and both pillars are represented.
3. Today's two files must pass the post linter before you commit. It is the same check the `Post Lint` workflow runs on `main`. Run it from the repository root (run `pip install pyyaml` first if it fails on `import yaml`). Ruby and Jekyll may not be installed, so do not try to build the site.

   ```bash
   python3 tools/check_posts.py
   ```

   It checks every post and prints one line per violation as `<path>: <problem>`, with the problem written in Korean.

   - If a line names one of today's two files, fix what it says and run the script again. If a line still names one of today's files, stop without committing and quote those lines in the report.
   - Lines that name other posts do not block the commit. Leave those files untouched and quote the lines in the report. The script exits 1 whenever any post fails, so judge by the file paths in the output, not by the exit code.

4. Commit only the two post files: `chore: automated AI/mobile digest update`
5. Push directly to `main`: `git push origin HEAD:main`. If the push is rejected because `main` moved, run `git pull --rebase origin main` once and push again.

Report concisely: files created (or why nothing was published), item count per pillar, whether the commit and push succeeded.
