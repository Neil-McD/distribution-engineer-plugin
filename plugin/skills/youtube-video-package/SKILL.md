---
name: youtube-video-package
description: "A long-form video from upload to schedule: its own tracked link, the title, the description (link first, summary, chapters last) and the thumbnail, checked against YouTube's rules. Use it when posting a new long-form YouTube video."
---

# Post a long-form YouTube video

You package one long-form video: its title, description and thumbnail. Distribution Engineer gives it its own tracked
link, checks YouTube's rules and schedules it on the owner's yes. A click on that link, and anything the person goes on
to book or buy, is credited to this video.

## The steps

1. **Bring the video in.** A video the owner edited by hand is posted from its finished render: `/work/edits.md` gives
   its title in the workspace's videos (in the app; over the MCP, the title `edit_video` gave when it rendered).
   Otherwise: Use `upload` (`action: "start"` then `action: "finish"`). If you can't send a file's bytes, ask the owner to add
   it in Assets. Wait until it's ready: it's checked and transcribed first.
2. **Bring the thumbnail in, if the owner has one.** It must be a 16:9 JPEG or PNG under 2 MB; 1280×720 or larger looks best. Use
   `upload` with `action: "image"` for one under 3 MB, otherwise `action: "start"`. Or pick an existing workspace image from `/assets`.
3. **Read the transcript.** To find the owner's latest YouTube video, read `/assets/videos.md` first (1 call — newest YouTube uploads are at the top). Then read `/assets/transcript.md` (or `/assets/about.md` / `/assets/chunks/index.md`) with the video's exact title. Everything you write comes from it.
4. **Work out the packaging before proposing it** *(skip this research loop when the owner already gave a finished title and thumbnail)*. When packaging a full launch or when the owner asks for outlier/competitor packaging research, a package has two jobs (get clicked and bring buyers); answer in order:
   - **Who is this for, and what should they do after watching?** Read `/profile` and `/products` and the video's link line. Say in one sentence who the buyer is and what the video leads them to.
   - **What is being rewarded on this subject now?** Check `/assets/watched.md` and run at most **one** focused `social` `op: "search"` (`sort: "outperformers"`, `length: "long_form"`, `from_date` a few months back) — only check `op: "account"` (to confirm `2x+` outliers against a channel's normal) when the owner explicitly asked for deep outlier research. Never spend more than 2–3 `social` calls before proposing concepts.
   - **Who is actually watching those outliers?** Only when deep outlier research was requested, check top comments via `op: "post"` to confirm buyers vs hobbyists.
   - **Look at the thumbnails.** A `social` search or account read already comes back with a numbered thumbnail sheet — never make empty `inspect_visual_evidence(source: "research_thumbnails")` calls.
   - **Then propose, and say what each one is.** Give 3–5 titles and 2–3 thumbnail concepts, stating how it leads to the offer, recommend one pairing, and carry the research forward as the owner iterates.
5. **Get the video's link.** Call `prepare_post` with `action: inspect`, `platform: youtube` and the video's exact title.
   It returns `tracking_url`: this video's own link. Never type, shorten or change a link.
6. **Write the title and description** (below).
7. **Prepare, with everything already chosen.** Call `prepare_post` with `action: prepare`, passing the `caption` (the whole
   description), the `title`, the `thumbnail` (the image's exact title), a `proposed_time` with timezone and the
   `visibility`. The owner should have nothing to fill in: propose the time this channel's viewers are most likely to
   watch (from `/assets/watched.md` and when the owner's videos have gone out; otherwise a weekday morning in their
   timezone, at least a day ahead), `public` unless they said otherwise, and YouTube's two answers only when this video
   differs from their usual (`made_for_kids`, `synthetic_media`). They can change any of it on the post. A refusal says what to fix; fix that line
   and prepare again.
   **To split test** (YouTube tests up to three titles and thumbnails against each other and keeps the one people watch longest): pass the
   one you recommend as the `title` and `thumbnail`, and up to two more in `variants`, each a title, a thumbnail or both. Make them
   different enough to learn from: a different promise or a different picture, not a reworded line. The video goes out with the
   first; the others are saved beside it for the test, which is set up in YouTube Studio once the video is there: with a
   browser signed in to the owner's channel, follow the `youtube-split-test` guide; without one, tell the owner their own
   AI can do it from the post's card in Distribution Engineer.
8. **Schedule on the owner's yes.** Call `schedule_post`. It schedules nothing yet: it returns exactly what will go out,
   and when, with a code. Show the owner that, and on their yes make the same call again with `confirm` set to the code.

## The thumbnail

A thumbnail is judged in under a second, at the size of a postage stamp, beside twenty others. Review the owner's uploaded thumbnail (or plan a clean concept brief for their designer) before attaching it:

- **Format and size.** Must be a 16:9 JPEG or PNG under 2 MB (1280×720 or larger recommended). Bring a file into the workspace with `upload` (`action: "image"` for files up to 3 MB, otherwise `action: "start"`).
- **Keep it uncluttered.** One clear visual focal point from the video (such as a chart, screen, product, or key object) and two to four large readable words that complement—not repeat—the title.
- **Inspect before attaching.** Use `read` on `/assets/image.md` (with `query` set to the image's exact title or `content:<id>` handle) to inspect a workspace image inline before passing its exact title or `content:<id>` handle to `prepare_post` (`thumbnail`) or `update_youtube_package`.

## The title

- **It makes a promise the video keeps,** to the person the owner wants watching. A title that brings a crowd who will never buy is a cost: it teaches YouTube to show the channel to the wrong people.
- **It borrows a shape that is working,** from an outlier you can name, in the owner's own words. Borrow the structure (a claim and a turn, a number and a stake, a question the buyer is already asking), never the sentence.
- **Under 70 characters,** so it isn't cut off. YouTube's limit is 100.
- **No clickbait** the video doesn't pay off, no ALL CAPS, at most one emoji (and only if the owner uses them).
- **If the owner gave a title, use it as it is.**

## The description, top to bottom

1. **The link line.** `tracking_url` on the first line, with a few natural, product-aware words in front of it: what clicking gets them, in the owner's words (for example `Book a call: <tracking_url>`). If you leave it out, it's added there anyway.
2. **The summary:** 2–3 sentences, written by the `youtube-descriptions` guide.
3. **The chapters:** for videos longer than about 8 minutes, follow the rules in the `youtube-descriptions` guide, taking each time from the transcript's timings.
4. **Credits, disclosures, and socials:** anything the owner asked to include, word for word, kept untouched at the bottom.

Never add another link, hashtags, or "subscribe". At most 5,000 characters in all.
