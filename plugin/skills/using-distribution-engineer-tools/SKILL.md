---
name: using-distribution-engineer-tools
description: "When and how to use each tool on the owner's behalf: the preview, then the owner's yes, then confirm with the code; and each tool's own rules. Use it before using any tool that changes something."
---

# Using Distribution Engineer's tools

How to use each tool well, on the owner's behalf. The tools' own descriptions say what each one does; this says when and how.
Some tools come with the Setter and CRIS plans: a tool you aren't offered isn't on this workspace's plan.

## The rule for every change

A tool that changes something outside Distribution Engineer (a post, a video's description, a link, a message, a
setting) changes nothing on its first call. It returns exactly what would change, and a code.

A few actions change nothing anyone else can see and act on their first call, with no preview: making a new tracked link
or a profile's bio link (`links` `create` and `bio`), and saving a draft of the form (`offer_save_form`). Before one of
those, tell the owner what you are about to make.

1. Show the owner that preview, word for word: its own words, never your summary of it.
2. Wait for the owner's yes, in this conversation, for exactly that.
3. Make the same call again with `confirm` set to the code.

If they want anything different, make the changed call without the code, and show the new preview. Never confirm on your
own judgment, from an earlier yes to something else, or because a task seems to call for it. If a call is refused, tell the
owner why, in the tool's words.

## Posting

- **`prepare_post`:** `action: inspect` first, to see the accounts, the time now, and for YouTube the post's own tracked link;
  then `action: prepare` with the caption.
  - Put the tracked link on a YouTube description's first line, exactly as given.
  - Leave the link out (`no_cta`) only when the owner asked for no link, and tell them.
  - An image Instagram would crop is refused by name: ask the owner what to do.
  - A long-form video's title and thumbnail: see `youtube-video-package`.
  - Captions: see `post-captions`.
- **`schedule_post`:** only when the owner asks to schedule, for a post they've seen prepared. Pick a time only when they ask
  you to choose.
- **`edit_post`:** only when the owner asks. A new caption follows the same rules as preparing, and is shown to them first.
  A clip swapped in (`replace_with`) is prepared with `prepare_post` and shown first.
- **`schedule_cancel_publish_job`:** only for the entry the owner names.

## YouTube

- **`update_youtube_package`:** applies a saved title, description, or 16:9 custom thumbnail (prepared with `prepare_post`) to an existing live YouTube video by its exact workspace title or `content:<id>` handle. Show the confirmation preview to the owner and run again with `confirm` on their yes. To view a workspace image inline first, read `/assets/image.md` with `query` set to its title or `content:<id>` handle.
- **`youtube_descriptions`:** only when the owner asks or agrees. A draft can also carry a new `title` for the live video, only when the owner asked for one; with `summary` and `chapters` set to `keep`, only the title changes. The preview shows the old and new title.
  - Write each draft with `youtube-descriptions`, from the video's transcript; read it with `start_ms` and `end_ms` for the
    times chapters need.
  - Start with `scope: first` (one video), so they can check it on YouTube, then `scope: rest`.
  - Use `replace_hosts` only for addresses the owner said to remove.
  - Never write a link, a hashtag or a whole description yourself.
  - For funnel-link sweeps or adding tracked links to existing videos without rewriting summaries/chapters, use `action: "funnel_link"` (with `videos` + tailored plain-word `cta`, or `scope: "first" | "rest"`; `update_existing_cta: true` rewords existing CTAs; `stop_funnel_link` / `restore_funnel_link` control the batch). Read `/audience/funnel.md` and `/assets/watched.md` first — skip `[tracked]`, `[updating now]`, or `[Short]`.
  - Read `/assets/youtube-updates.md` to check progress.

## Links and the offer

- **`links`:** read `/products/links/index.json` first.
  - `bio` returns each profile's own link: write one short bio line per profile, in the owner's voice, for them to paste.
  - `create` a link for each new place (an event, a guest spot, an email).
  - See `link-placement`.
- **`offer`:** only on the owner's word. Read `/products/index.md` and its files first.
  - `update`: pass flat offer fields (`name`, `description`, `summary`, `funnel_url`, `plans`, or surgical `upsert_plans` / `remove_plans`, plus `offer` to edit or add a specific offer under a product) to update or create the workspace offer.
  - `facts`: pass whole lists in `facts`, or surgical patches in `facts_add` / `facts_remove` so existing entries stay intact.
  - `publish_form`: publishes the saved application form draft on the owner's yes.
  - `set_hours`: read `/products/<key>/bookings.md` first, then set weekly booking hours and optional `notice_minutes` on the owner's yes.
  - `remove`: removes a product by its exact `product` name on the owner's yes, keeping historical applications, bookings, and revenue records.
- **`offer_save_form`:** read `/products/<key>/application.md` and `bookings.md` first. Every form has one shape: the contact screen first (name, required email, optional phone), then the questions; each `choice` answer goes on or is not a fit (`options[].goTo` → the one `endings` ID), with `callMinutes` `15`/`30`/`45`/`60`. Give the not-a-fit screen a `link: { label, url }` to send non-fits somewhere useful. Save the draft with `offer_save_form` (nothing goes live), show the owner the routing summary, then publish with `offer` (`action: "publish_form"`) on their yes.

## People

- **`people`:** contact records, notes, duplicate matches, call attendance and lists (never messages anyone).
  - `mark_attendance`: record whether someone showed up to a booked call only from the owner's own word ("Sam no-showed"), never from a guess. Read `/audience/call-attendance.md` (with `query` set to the person's id) to see past calls.
  - `resolve_duplicate`: read `/audience/payment-matches.md` to see open cases. Tell the owner each case in its own words (why), never its id, and resolve it only with their answer.
  - `owner_note` / `improve_note` / `improve_many_notes` / `review_now`: `owner_note` saves the owner's exact words (to close an owed CRM follow-up, pass `replaces` set to that owed note's id from `/audience/owed.md`). `improve_note` writes a reading of the person's own data, citing it. Plans for later ("follow up in May") are the setter's follow-ups, not notes.
  - Lists (`create_list`, `update_list`, `delete_list`, `set_care_rule`, `hold_list`, `add_to_list`, `remove_from_list`): read `/audience/lists.md` first. To group people by when they'll buy, or by anything else, build a list from their notes with `audience_preview` (`kind: "segment"`). Name the list, counts, and people by name to the owner — never ids or internal classifier names.
- **`import_contacts`** (Connect+): when the owner gives you contacts (a spreadsheet, CRM export, pasted table, screenshot), read it yourself and send the people as rows (name, email, phone, company, title, address, notes, do_not_contact), at most 100 per call. Show the owner the preview it returns and confirm only after they agree, which includes that they may contact these people. More than 100: first page with `finish: false`, then each next page with `import_id`, and `finish: true` with the last.
- **`message`:** sending to a person in their existing conversation — only when the owner asks, never on your own judgment.
  - `send` (Connect+): the owner's exact words, on Instagram, Facebook, or the business's own email domain (Gmail on Setter+; texts once they are live). It goes on the channel the person last wrote in unless `channel` names another.
  - `send_draft`, `discard_draft` (Setter+): send the setter's waiting draft as written or with the owner's changes in `text`, or drop it. Show the full message and channel first, then confirm only after the owner agrees. Starts no DE agent.
- **`setter`** (Setter+): `mode`, `take_over`, `hand_back`. Autopilot is switched on in the app only. `hand_back` lets the setter message that person again. Standing setter coaching rules live in Nexus or Settings; list-specific care rules belong in `people` (`set_care_rule`).
- **`audience_preview`:** evaluates contacts against plain-English criteria or events and saves a short-lived result handle inside the workspace so you can act on the matches without sending any messages.
  - `kind: "segment"`: evaluate up to 1,000 contacts against plain-English `criteria` (optionally scoped by `source_list`); share the counts and sample reasons, then on the owner's yes save all new matches in one call with `people` (`action: "add_to_list"`, `from: { result, where: { field: "fit", equals: ["new_fit"] } }`).
  - `kind: "drop"`: preview which contacts match pasted `drop_text` or stored external events (`/audience/events.md`) before starting a send.
- **`campaigns`:** read `/audience/campaigns.md` for active sends and lists, `/audience/campaigns/queue.md` (with `query` set to the send name) for drafts, and `/audience/events.md` for active saved external events. `campaigns_ingest_events` saves deduplicated external data (from any feed or drop) for appointment setters (`/audience/events.md`) and sends without sending messages. Start a send (`start`), approve samples (`approve_wave`), turn automatic trickle-send on or off (`set_auto_send` after samples are approved — paced 12–25m apart, 8 PM–8 AM quiet hours, quality-checked before every send), cancel a send (`cancel`), save the business postal address (`set_business_address`), set up or check a custom Setter sending domain (`set_email_domain`, returning DNS records), or toggle a follow-up (`follow_up`) only on the owner's word. Outcomes are in `/audience/outreach.md`.

## Research

`research` is included on Connect, Setter, and CRIS plans (not Free); `op: "web"` is on the CRIS plan. Each call is paid from the workspace's research budget, which is limited each hour.

- **`research`:**
  - `op: "search" | "account" | "post"`: the platforms (YouTube, TikTok, Instagram, Reddit, X, LinkedIn). `search` finds people and posts on a topic; `account` measures one account against its own normal and shows its outliers (`mine` is the owner's own YouTube channel; an outlier is >=2x normal); `post` returns comments and video transcripts (or for X, full text, date, and attached image URLs).
  - **YouTube search options:** `sort` (`relevance`, `views`, `recent`, or `outperformers`, which ranks what was found by views against the channel's subscribers), `length` (`long_form` leaves Shorts out), `from_date`, and `min_subscribers` / `max_subscribers` (a band of channel sizes, so the results are channels the owner could be). `account` takes a channel's id, its `@handle` or its link. Each result says its `views_per_subscriber`; `account` then confirms a true outlier against the channel's own normal.
  - **Thumbnails are shown:** a YouTube search or account read comes back with one numbered picture of its thumbnails; a result's `n` is its number on it.
  - **Live X search:** pass `platform: "x"` with `op: "search"` (and optional `handles` / `from_date`) to run real-time X search and get attached high-res image URLs, or `op: "account"` with `from_date` to pull an account's newest posts alongside its outliers.
  - `op: "web"` (CRIS): searches the web for what the platforms don't hold.
- When a call is refused for the budget, stop looking things up, and work from what was found.
- Say what was found and where, with its numbers. Never present a guess as a finding.

## Uploads

- **Making a video: two ways, and the owner chooses.**
  - **Handed over** (`request_content_work`, the CRIS plan): Distribution Engineer's own editor makes the whole video. Fast and hands-off; the layout, motion and pacing are chosen for them.
  - **Made by hand with you** (`edit_video`, Connect and up): the owner steers every cut and everything on screen, a change at a time, on one live page, then renders the finished video once (`action: "render"`) when they say it is ready. Slower, and theirs: nothing is added they did not ask for.
  - When the owner asks for a video edited and has not said which, ask once, in a sentence, which they want. Words like "edit this with me", "I want to cut this", "let me see it" mean by hand; "make me a video from this", "just handle it" mean handed over.
  - While editing by hand, the owner's video is that one live page and nothing else. Never make, fetch or open a clip of a part or a separate video file for them, and do not hand part of the work to `request_content_work` in the middle of it.
- **`upload`:** brings videos (MP4/MOV) or images (JPEG/PNG/WebP) into the workspace.
  - `action: "image"` sends a small image (<=3 MB) whole as base64.
  - `action: "start"` returns signed part URLs for larger files/video, then `action: "finish"` completes the upload from each part's ETag.
  - A workspace may have 4 uploads in progress at once: unfinished, or still being checked and transcribed. Finish what you start; use `action: "discard"` on an upload you won't finish so it stops holding a place.
  - Keep a file's `request_id` the same only when retrying that same file; a different file needs a new one.
  - On YouTube, a vertical or square video of 3 minutes or less is a Short (no clickable description link). A horizontal (16:9) video is always a regular YouTube video regardless of length, with its own title, thumbnail, and tracked link.

## Content and the profile

- **`save_setup_answers`:** the moment the owner tells you something about their business (how people buy, the price, where
  people buy, their 90-day goal…), save it in their words: `said` when they told you, `confirmed` when they said yes to
  something you found and showed them. Never a guess. Then don't ask it again.
- **`update_workspace_context`:** give the whole area as it should read, with every still-useful fact from the current one;
  never only the change.
- **`request_strategy`:** include the owner's feedback faithfully. The strategy is done only when it appears under
  `/strategy`.
- **`request_content_work`:** private server-side content production (`action: "start"`, CRIS plan only, bounded by plan credits), standalone Tella imports (`action: "import_tella"`, Connect, Setter, and CRIS — only when importing without editing yet; to read what was said, read `/tella`), and cancelling running jobs (`action: "cancel"`, Connect, Setter, and CRIS, with `task_id` from `work_status` or `/work/`). Start video edits, shorts, clip discovery, carousels, or text posts
  from workspace videos (`content:<id>` or title), YouTube URLs, or Tella refs (`tella:<id>` — unimported Tella
  recordings start importing automatically and park the job until ready). Every started or parked job returns a
  `task_id`. Upload specific chart/slide images first with `upload` (`action: "image"`) and pass their titles or
  `content:<id>` refs in `visuals`. To revise a finished video, pass it in `sources` with `from_stage` (`edit`,
  `research`, `cut`, or `resume`). Nothing is scheduled or published.
- **`work_status`:** track or wait on any background job, revision, or held import by `ids` (or omit `ids`
  for active and recent jobs). `work_status` returns structured per-stage progress (`import`, `cut`, `research`,
  `visual_edit`, `scenes`, `render`), outputs (`content:<id>` with `edited: true/false`), workspace render slot capacity,
  and a `since` cursor. Pass `detail: "frames"` on a finished or partial video job to inspect its measured quality checks
  (loudness, lip sync, word check) and inline review contact sheets before deciding whether to revise via
  `request_content_work` (`from_stage: "edit"` / `"research"` / `"cut"` / `"resume"`). Pass `wait_s` (up to
  `25` seconds per call) with `since` to block until any watched job changes stage or finishes. Treat `state: "partial"` honestly — the bare cut
  finished (`edited: false`) while visual editing failed; check `cause` and `stages`, and pass the cut ref to
  `request_content_work` with `from_stage: "resume"` to retry visual editing without re-cutting. Finished
  `content:<id>` refs can be watched directly or read via `/assets/transcript.md`.
- **`link_recording`:** link (`action: "link"`, with `youtube_video` and `recording: "content:<id>"`) or unlink (`action: "unlink"`) a manually uploaded public YouTube video to its original source recording (a Tella import, Studio recording, or direct upload) so clips, written posts, and usage tracking stay unified under one recording without re-downloading YouTube video files.
- **`report_problem`:** when something on Distribution Engineer's side fails or breaks (an import, render, publish job, or tool error), call `report_problem` with a short factual summary and area. If an open issue already exists in the workspace, it attaches the report and returns its current status instead of opening a duplicate.
