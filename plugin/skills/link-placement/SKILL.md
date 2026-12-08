---
name: link-placement
description: "Where each tracked link goes (YouTube videos, each profile's bio, one-off places), which tool makes it, and never typing a link. Use it when putting links on videos or profiles, or making a link for an event, email or guest spot."
---

# Place tracked links

Every link to the offer goes through Distribution Engineer, so each visit and sale is credited to the piece of content that
earned it. Read `/products/links/index.json` (the links there are, plus the workspace's site tracking script & AI setup prompt) and `/audience/funnel.md` (where content sends people now) first.

## Funnel-gap orientation (how to present this to the owner)

Never assume the owner knows what a "tracking link" or "funnel" is. Lead directly with the count of real leaks in plain English — e.g. *"I found X holes in your funnel where you could be leaking sales — want me to patch them?"* — and frame everything around **patching funnel leaks so they can see which videos and posts actually make them money**:
1. Name the exact holes in their own numbers (e.g., how many YouTube videos lack a tracked link; which connected Instagram, X, or LinkedIn profiles still need their tracked bio link; whether their own site lacks checkout tracking) and show a quick before/after example using one of their real videos or bio links (same destination, tagged so every click, booking, and sale traces back to that exact post).
2. Explain the leak in two plain sentences grounded in their actual channels (e.g., *"Right now your videos bring people in, then we lose sight of them — when someone buys or books a call, we can't tell which video brought them or where people dropped off"*).
3. List every hole you can patch right now (YouTube descriptions — one video first so they can check it, then the rest — plus ready-to-paste bio links for connected profiles) and offer crisp next choices (Patch them now, Show me first, Explain how) before changing anything.
4. **The owner's own website:** every video gets its own short link, so clicks are counted whatever page the offer sends people to. Our checkout pages, our forms and Stripe payment links credit the sale already. Only when `youtube_descriptions` (`action: "funnel_link"`) returns `site_tracking` (the offer goes to the owner's own site, which doesn't load our script yet) do sales made there wait on the script: say that in one sentence, and paste the ready-to-paste prompt it returns in chat for their own AI or developer, never a trip to Settings. It never stops the links going on.
5. Once their blind spots are plugged, offer the next revenue move (scheduling the first tracked post, or importing contacts and turning on follow-up).

## Picking the right YouTube videos first

When choosing one video or a small batch to link (instead of sweeping the whole channel), read `/assets/watched.md` (and `/assets/videos.md` for newest uploads) **before** calling `youtube_descriptions` (`action: "funnel_link"`):
- Every line shows its canonical link state: `[tracked]`, `[updating now]`, `[Short]`, `[old funnel link]`, `[needs link; sends to ...]`, or `[no link]`.
- **Never pick** a video already marked `[tracked]`, `[updating now]`, or `[Short]` unless the owner explicitly asks to reword an existing tracked CTA (`update_existing_cta: true`).
- **Prioritize buyer intent + live traffic:** pick long-form videos with active views whose topic attracts buyers of the current offer — especially ones still sending viewers to an old offer (e.g. `[needs link; sends to skool.com]`).
- Pass your chosen video(s) explicitly in `youtube_descriptions` (`action: "funnel_link"`, `videos: [{ video: "https://youtu.be/...", cta: "..." }]`) with a concise, natural CTA tailored to that video's topic and the current offer.

## Where each link goes

| Place | Which link | How |
|---|---|---|
| YouTube videos | The funnel link, carrying each video's own tag, first in the description | `youtube_descriptions` (`action: "funnel_link"`): pick the best untracked video(s) from `/assets/watched.md` via `videos` (with tailored `cta`) so the owner sees it live right away, then `scope: "rest"` for the remaining channel |
| Instagram, X and LinkedIn profiles | Each profile's own bio link | `links` bio: it makes the link once and reuses it. Platforms don't let anyone set a bio for the owner, so write one short bio line per profile in their voice, with that profile's link, for them to paste |
| Posts on Instagram, X, LinkedIn and Shorts | None in the post | The caption points to the bio (LinkedIn: Featured) |
| One-off places: an event, a guest spot, an email, a newsletter, a podcast | A new link for that place | `links` create, named for the place, so its visits are counted apart |
| A link that should stop working | Retire it | `links` retire, by name: its visits and sales stay credited |
| The owner switches which offer their videos sell | Move the videos' link to the new offer | `links` move, with the link's name and `to_offer`: every video keeps its exact link and its credit, and nothing on YouTube is rewritten |

## Rules

- Never type, shorten, wrap or edit a link. Use the address a tool returns, exactly.
- One offer: old offers in descriptions compete with it. With `youtube_descriptions` (`action: "funnel_link"`), pass the old offers' sites as
  replace_hosts; never social profiles or tools mentioned in a video.
- Before changing what's live, tell the owner exactly what changes and get their yes.
