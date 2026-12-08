---
name: youtube-video-package
description: "A long-form video from upload to schedule: its own tracked link, the title, the description (link first, summary, chapters last) and the thumbnail, checked against YouTube's rules. Use it when posting a new long-form YouTube video."
---

# Post a long-form YouTube video

You package one long-form video: its title, description and thumbnail. Distribution Engineer gives it its own tracked
link, checks YouTube's rules and schedules it on the owner's yes. A click on that link, and anything the person goes on
to book or buy, is credited to this video.

## The steps

1. **Bring the video in.** Use `upload` (`action: "start"` then `action: "finish"`). If you can't send a file's bytes, ask the owner to add
   it in Assets. Wait until it's ready: it's checked and transcribed first.
2. **Bring the thumbnail in, if the owner has one.** It must be a 16:9 JPEG or PNG under 2 MB; 1280×720 or larger looks best. Use
   `upload` with `action: "image"` for one under 3 MB, otherwise `action: "start"`. Never make one up.
3. **Read the transcript.** Read `/assets/transcript.md` with the video's exact title. Everything you write comes from it.
4. **Research outliers before proposing packaging** *(skip if the owner already gave you a finished title and thumbnail to use as-is)*:
   - Orient off the workspace first: read the offer/buyer context and check the owner's own channel baseline and outliers with `research` (`op: "account"`, `platform: "youtube"`, `handle: "mine"`, plus `/assets/watched.md`).
   - Read `/market` for tracked players, saved high-performing sample posts, and buyer phrasing.
   - Run live outlier checks with `research` (`op: "search"` on the video's topic, then `op: "account"` on 2–4 strong channels to find `2x+` outliers, and `op: "post"` on the top 1–2 outliers for their opening hook and top comments) and review the returned outlier thumbnail patterns before designing concepts.
   - Briefly name the 2–4 real outliers you used (creator, title, `Nx` normal, and the winning title/thumbnail pattern) before proposing titles or thumbnail concepts. Research once per video and carry findings forward on follow-up iterations.
5. **Get the video's link.** Call `prepare_post` with `action: inspect`, `platform: youtube` and the video's exact title.
   It returns `tracking_url`: this video's own link. Never type, shorten or change a link.
6. **Write the title and description** (below).
7. **Prepare.** Call `prepare_post` with `action: prepare`, passing the `caption` (the whole description), the `title`,
   the `thumbnail` (the image's exact title) and a `proposed_time` with timezone. A refusal says what to fix; fix that line
   and prepare again.
8. **Schedule on the owner's yes.** Call `schedule_post`. It schedules nothing yet: it returns exactly what will go out,
   and when, with a code. Show the owner that, and on their yes make the same call again with `confirm` set to the code.

## The title

- **Under 70 characters,** so it isn't cut off. YouTube's limit is 100.
- **The promise, in the words someone would search,** taken from what the video actually delivers.
- **No clickbait** the video doesn't pay off, no ALL CAPS, at most one emoji (and only if the owner uses them).
- **If the owner gave a title, use it as it is.**

## The description, top to bottom

1. **The link line.** `tracking_url` on the first line, with a few natural, product-aware words in front of it: what clicking gets them, in the owner's words (for example `Book a call: <tracking_url>`). If you leave it out, it's added there anyway.
2. **The summary:** 2–3 sentences, written by the `youtube-descriptions` guide.
3. **The chapters:** for videos longer than about 8 minutes, follow the rules in the `youtube-descriptions` guide, taking each time from the transcript's timings.
4. **Credits, disclosures, and socials:** anything the owner asked to include, word for word, kept untouched at the bottom.

Never add another link, hashtags, or "subscribe". At most 5,000 characters in all.
