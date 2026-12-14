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
   `upload` with `action: "image"` for one under 3 MB, otherwise `action: "start"`. Without one, make it as *The thumbnail*
   below says: CRIS makes it in the app, and over the MCP `generate_images` does, from Connect up.
3. **Read the transcript.** Read `/assets/transcript.md` with the video's exact title. Everything you write comes from it.
4. **Work out the packaging before proposing it** *(skip if the owner already gave you a finished title and thumbnail to use as-is)*. A package has two jobs, and it is only good when it does both: it gets the video shown and clicked, and it brings the right people, the ones who could buy what the owner sells. Answer three questions, in this order.
   - **Who is this for, and what should they do after watching?** Read `/profile` and `/products` (the offer, who buys it, what they are trying to get done) and the video's own link line. Say in one sentence who the buyer is and what the video should lead them to. If the video's subject and the offer look far apart, find the bridge between them in the transcript (the moment the owner connects the idea to what they build or sell): that bridge is the positioning.
   - **What is being rewarded on this subject now?** Check the owner's own channel first (`research`, `op: "account"`, `platform: "youtube"`, `handle: "mine"`, plus `/assets/watched.md`). Then search the subject in the words its viewers use, not the words of the news: `op: "search"` with `sort: "outperformers"`, `length: "long_form"`, a `from_date` a few months back, and `max_subscribers` set so the results are channels the owner could be (a few hundred thousand is a good ceiling; leave it off to see everyone). Run two or three searches from different sides of the subject. Then `op: "account"` on the two or three strongest channels to confirm which videos are true outliers against that channel's own normal (`2x+`). Use two sets of references and say which each is: the owner's competitors for the offer (from `/market`) and the best creators on this subject more broadly.
   - **Who is actually watching those outliers?** A video seen thirty times over by hobbyists teaches a different lesson from one seen five times over by buyers. For the top two or three, read `op: "post"` (its opening and its top comments) and say who is in the comments: people who build, sell or run something, or people who are only curious. Weigh each outlier by that.
   - **Look at the thumbnails.** A search and an account read each come back with one numbered picture of their thumbnails (a result's `n` is its number on it). Name what the outliers' thumbnails have in common (the subject, the words on them, the contrast). Never describe a thumbnail you were not shown.
   - **Then propose, and say what each one is.** Give three to five titles across the range from widest reach to closest to the buyer, and for each: the outlier it borrows from and by how much that one outperformed, who would click it, and how it leads to the offer (or, plainly, that it is reach only and the video and its link must do the selling). The same for two or three thumbnail concepts, each planned as *The thumbnail* below says. Recommend one pairing and say why. Research once per video and carry it forward as the owner iterates.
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

A thumbnail is judged in under a second, at the size of a postage stamp, beside twenty others. Plan each one before you make it, and say the plan to the owner in a line. The plan holds whoever makes the picture; the options named below (a frame of the video, a borrowed layout) are those of Distribution Engineer's own image maker, when you have it.

- **Three things, no more.** The owner's face with one clear expression; one real thing from this video; two to four large words that are not the title. Anything else is clutter.
- **The real thing comes from the video.** The chart, screen, object or moment the video is actually about, found in its transcript or its frames. A chart or screen that appears in the video is taken as a frame of it (`source_frame`, below). Never a generic prop standing in for an idea: no chip that says "AI", no glowing brain, no stock laptop or building the video never shows.
- **The face comes from the video when it can.** Look at the video's own frames, pick one where the owner's expression fits the idea, and pass it as `source_frame` (the sheet and cell you were shown) with `with_owner: true`, naming the same video in `video` when it is not the one attached. Their stored photos keep the face true; the frame gives the expression, clothes and setting of this video.
- **Each concept borrows one layout.** Pass `layout_reference`: the YouTube link of the one outlier from your research whose thumbnail arrangement fits this concept. One per picture, a different one for each concept. The image model is shown it for its layout only; write the prompt so the subject and words are the owner's.
- **What the image maker gives back is redrawn.** A chart or screen taken from a frame comes back close, not exact: its
  labels and scale may shift. Say so once; if the owner is happy with it, it is done. Thumbnails are made only with the
  image maker: never hand one to video work, and never tell the owner a picture is on its way before it is made.
- **Brand colours are where you start, not a rule.** Keep the owner's real face and an honest match to the video. If the outliers on this subject win with a contrast the brand palette can't give (black and white with one hot colour, say), use it, and tell the owner you did.
- **Nothing added to show the brand.** No accent line, bar or underline under the words, no border, no coloured glow on the face, unless the owner asks for one: each is clutter that throws the picture off. A brand colour goes where it does work, in the words or the background.
- **Look at what came back before you show it.** You are shown each picture you make. Check each against the plan: readable at a glance, the words spelled right, the face theirs, nothing left of the other creator's thumbnail, no generic prop. If one is broken in a specific way, remake that one, passing it in `reference_image_ids` and naming the fix; never remake a whole batch, since every picture you make is shown to the owner.
- **Quality.** Leave `quality` out: a 16:9 picture is made well enough to judge. Remake the one the owner picks at `high`.
- **Over the MCP** `generate_images` has no frames of the video (`source_frame` and `video` are the app's): put the real
  thing from the video into the prompt in exact words (the chart's numbers, the screen's text), and set `with_owner: true`
  for the face. Pictures are on the workspace's credits, with a daily limit: make two or three concepts in one call, show
  them, and remake only the one the owner picks. Each comes back with its title, which `prepare_post` takes as `thumbnail`.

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
