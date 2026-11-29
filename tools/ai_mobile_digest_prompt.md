# Weekly AI & Tech News

You are running as a weekly Claude routine in the cloud for this Jekyll blog repository. It runs early Monday morning, Asia/Seoul. Each run starts from a fresh clone of the repository; nothing from previous runs is left behind, and no one is watching the run.

Goal: publish this week's digest of **AI and IT news as a user meets it** — what launched, what people can now use, buy or try, and what happened in the industry that people are talking about. It is general news, not developer news.

## Hard constraints

- Do not modify any file other than the two post files for today.
- Use Asia/Seoul time for all dates. The cloud machine's clock is not in Asia/Seoul; get today's date with `TZ=Asia/Seoul date +%F`.
- Every claim must come from a source you actually fetched today. Never invent numbers, version strings, or URLs. If you cannot verify an item, drop it.

## Coverage

Pick **4–6 items total**.

### Which items are eligible

An item is eligible only if both hold:

- Its original page shows a publication or release date inside the collection window. The window starts on the date of the most recent post under `_posts/news/` and ends today. It is never shorter than 7 days or longer than 14 days. Drop anything whose date you cannot see.
- No earlier digest covered it. Before picking, read the posts under `_posts/news/` dated within the last 14 days. "Covered" means the same announcement or release (same product and version), even if it was linked from a different URL.

### What to cover

AI first, and general IT products and services too:

- Launches: new models, apps and services, and a service reaching a new country or language.
- Changes users feel: pricing, free tiers, major new features, shutdowns.
- Devices, especially ones that use AI: phones, wearables, home devices, cars and their driving software.
- How AI is changing work and life: new job roles, adoption by well-known organizations, policy and law that affect users.
- Big industry events: leadership changes at major companies, major partnerships, acquisitions, incidents and disputes.

Prefer what a general reader would talk about this week, and vary the topics and companies across the items.

Leave out developer internals (parameter counts, benchmark scores, quantization, SDK and library releases, API changes, build tools), stock price moves, routine earnings and funding rounds, pure marketing campaigns, unverified rumors, and reposts with no new information.

### Sources

- Anthropic: https://www.anthropic.com/news
- OpenAI: https://openai.com/news/rss.xml
- Google: https://blog.google/technology/ai/rss/
- Meta: https://about.fb.com/news/feed/
- Apple: https://www.apple.com/newsroom/rss-feed.rss
- Samsung: https://news.samsung.com/kr/feed
- NVIDIA: https://blogs.nvidia.com/feed/
- TechCrunch AI: https://techcrunch.com/category/artificial-intelligence/feed/
- Engadget: https://www.engadget.com/rss.xml
- AI타임스: https://www.aitimes.com/rss/allArticle.xml
- ZDNet Korea: https://feeds.feedburner.com/zdkorea

## Search for news outside the source list

After reading the listed sources, run 4–8 WebSearch queries for news in the collection window, including companies without a listed feed. Example queries:

- `AI app launch`, `AI service launches in Korea`, `AI subscription price change`
- `Tesla FSD update`, `smart home AI device launch`, `Galaxy AI announcement`
- `AI company CEO steps down`, `AI 출시`

Search results are candidates only:

- Open each candidate's original page with WebFetch before using it. Never take a number or version from a search result snippet.
- Keep a result only if it is eligible (see Which items are eligible) and fits What to cover.
- If any site, listed or found by search, refuses automated access (e.g. 403 from tesla.com or medium.com), skip it and fill the slot from another source.

## Writing rules

The shape below is the house style. Where an older post under `_posts/news/` differs from it, follow this file.

- Korean prose a non-developer can follow. Keep product and company names as the source writes them, and explain any technical term in plain words or leave it out.
- **Never use Obsidian-style wikilinks (`[[term]]`).** This repository's `CLAUDE.md` describes an Obsidian vault workflow — that does not apply to these Jekyll posts. There is no wikilink plugin here, so Jekyll renders the brackets literally. Write technical terms as plain text, or use a real markdown link when linking out.
- No hype. If a result is preliminary, unreproduced, or vendor-reported, mark it `(vendor 측정)` and move on — do not spend a sentence explaining the caveat.

### This is a digest, not a rewrite of the source

The reader scans it over coffee in under two minutes. **Ruthlessly cut.** If a detail does not change what the reader would do or believe, it does not belong. Write from the user's side: what it is, who can use it, where, and for how much. Prefer one sharp number over three supporting ones. Never restate the headline in the body.

Each item is **exactly** this shape:

```
*   **한 줄 헤드라인 — 무슨 일이 일어났는지**
    -   핵심 사실 1 (한 문장, 40자 내외)
    -   핵심 사실 2
    -   핵심 사실 3 (선택)
    [Source URL](https://example.com/article) (Source Name)
    > 한 줄: 한 문장.
```

Hard limits, enforced:
- **2–3 bullets per item. Never 4.** Each bullet is one sentence and must carry a concrete fact — what changed, a product name, a price, a country, a date. No bullet may be scene-setting or context.
- **No paragraphs anywhere in an item body.** Bullets only.
- `> 한 줄:` is **one sentence** saying what this means for an ordinary user: whether they can use it now, or what to watch. Say nothing about Korea availability or price that the source does not support.
- Cut every clause that explains why something matters in general terms. The bullet states the fact; the 한 줄 states what it means for the user.

Open with an `##` headline `이번 주의 흐름: ...` (English `This Week's Threads: ...`) naming the week's threads, then a **TL;DR list — one line per item, no more than 60 characters each** — and nothing else. No framing paragraph.

Separate sections with `---` and group items under `###` headers named after the actual topic (e.g. `### 새로 나온 AI 서비스`, `### AI 기기`). Close with **one sentence** on what the week's items share. If nothing genuinely connects them, omit the closing line rather than inventing a thread.

## Polish the Korean draft

Before saving the Korean post, run the `humanize-korean` skill in this repository (`.claude/skills/humanize-korean/`) once on the Korean body, everything below the front matter, with genre `blog`. No one answers questions during the run, so do not wait for confirmation. Take only its wording changes:

- Keep the structure exactly: the `##` headline, the TL;DR list, `---` separators, `###` headers, each item's shape and bullet count, `[Source URL](...)` lines, `> 한 줄:` lines, and `(vendor 측정)` marks.
- Keep every number, version, API name, product name, and URL as it was. Discard any change that alters one of them or removes a bullet.
- After polishing, check the hard limits under Writing rules again.
- If the skill fails, save the unpolished draft and say so in the report. A failed polish is not a reason to skip publishing.

Write the English post from the polished Korean, with `> In short:` for `> 한 줄:`. The skill leaves working files under `_workspace/`; never commit them.

## Output

1. Korean → `_posts/news/YYYY-MM-DD-ai-weekly-digest.md`
2. English → `_posts/en/news/YYYY-MM-DD-ai-weekly-digest.md`

Front matter for both:

```yaml
title: "Meta Muse 영국 출시와 Apple HomeView 판매 시작 (2026. 11. 30)"   # EN: "Meta Muse Arrives in the UK and Apple HomeView Goes on Sale (2026. 11. 30)"
description: "Meta의 개인 AI 에이전트 Muse가 영국에 나왔고, Apple의 HomeView가 판매를 시작했습니다."
date: 2026-11-30 00:00:00 +0900
categories: [news]
tags: [AI, Weekly]
```

The values above show the shape only. Never copy their facts into a post.

- **title**: `"<this week's topic> (YYYY. MM. DD)"`. The topic names the week's threads from the `##` headline, around 40 characters, naming the concrete products or companies rather than a theme. The date goes at the end in parentheses, with dots and spaces exactly as shown. The English post uses the same shape: `"<topic> (YYYY. MM. DD)"`.
- **date**: today's date at `00:00:00 +0900`, whatever time the run starts. Jekyll hides a post dated later than the build, and nothing rebuilds the site until the next push.
- **description**: the TL;DR condensed into one sentence, at most 120 characters, in the post's language. Search engines show it as the result snippet. Wrap it in double quotes and escape any `"` or `\` inside it as `\"` and `\\`.

The English post is a faithful rendering of the same items, not a separate selection.

## When not to publish

Posts are published to the live blog with no human review, so a thin post is worse than no post. Create no files, commit nothing, and end with a report explaining why if either holds:

- You could not fetch and verify any source today.
- After dropping unverifiable and ineligible items, fewer than 4 items remain.

## Finish

1. If `_posts/news/` already has a post for today's date, stop — do not create a second post or a duplicate commit.
2. Sanity check: both files exist, and every item has a source link and a `한 줄:` / `In short:` line.
3. Today's two files must pass the post linter before you commit. It is the same check the `Post Lint` workflow runs on `main`. Run it from the repository root (run `pip install pyyaml` first if it fails on `import yaml`). Ruby and Jekyll may not be installed, so do not try to build the site.

   ```bash
   python3 tools/check_posts.py
   ```

   It checks every post and prints one line per violation as `<path>: <problem>`, with the problem written in Korean.

   - If a line names one of today's two files, fix what it says and run the script again. If a line still names one of today's files, stop without committing and quote those lines in the report.
   - Lines that name other posts do not block the commit. Leave those files untouched and quote the lines in the report. The script exits 1 whenever any post fails, so judge by the file paths in the output, not by the exit code.

4. Commit only the two post files: `chore: automated weekly AI digest update`
5. Push directly to `main`: `git push origin HEAD:main`. If the push is rejected because `main` moved, run `git pull --rebase origin main` once and push again.

Report concisely: files created (or why nothing was published), item count, whether the commit and push succeeded.
