---
name: youtube-split-test
description: "A video prepared with more than one title or thumbnail: adding the other options to YouTube's own A/B test in YouTube Studio, in the owner's browser, and reading back what Studio shows. Use it when a long-form YouTube video has variants saved to test and is on YouTube."
---

# Set up a YouTube split test

YouTube can show up to three titles and thumbnails of one video to different viewers at the same time and keep the one
people watch longest. It only does this inside YouTube Studio, so this is the one step of posting done in the owner's
browser. Distribution Engineer has already uploaded the video with option 1, its description and its tracked link. You
add the other options to the test. You change nothing else.

You need a browser you can operate that is signed in to the owner's YouTube channel. If you have none, say so and stop:
the video is already posted correctly as option 1.

## The steps

1. **Ask for the test.** Call `prepare_post` with `action: "split_test"` and `post` set to the video's exact title. It
   returns the `options` (1, then 2 and sometimes 3: each a title, and a `thumbnail_file` link when its thumbnail
   differs from option 1's), what is being tested (`test`: the title, the thumbnail, or both), and `studio_url`.
   - If it says the video is not on YouTube yet, stop and tell the owner: it goes up when it is scheduled. Come back then.
   - If it says no options are saved, there is nothing to test. Tell the owner.
2. **Save the thumbnail files.** Download each `thumbnail_file` to the computer now, named for its option (2, 3). The
   links last a few minutes; if one has expired, ask for the test again to get fresh ones. Never paste these links
   anywhere else.
3. **Open the video in YouTube Studio** at `studio_url`. If Studio asks you to sign in or to verify, stop and ask the
   owner to do it; never enter a password or a code yourself.
4. **Check the channel can test.** The video's details page shows an A/B testing control beside the title or under the
   thumbnail. If it is not there, the channel doesn't have the feature (it needs YouTube's advanced features, and works
   only for long-form videos): tell the owner, and stop. The video stays as option 1.
5. **Check no test is already there.** If a test is running or set up on this video, do not start another or change it.
   Read back what it holds and tell the owner.
6. **Start the test.** Choose what `test` says: title only, thumbnail only, or title and thumbnail. The first option is
   what the video already has: leave it exactly as it is. Add option 2, and option 3 if there is one: type each title exactly as given
   and upload its saved thumbnail file. Where an option's thumbnail is the same as option 1's, use option 1's.
7. **Save, and read it back.** Save the test. Then read the page again and compare what Studio shows with the options
   you were given, word for word.
   On a video that is scheduled and not yet public, Studio saves the test and labels it "Ineligible: your video is not
   public". That is expected: it starts when the video goes public. Say so, and offer to check it after it goes out.
8. **Record it.** Once Studio shows the test saved with the right options, call `prepare_post` again with
   `action: "split_test"`, the same `post`, and `test_set_up: true`. The post then says the test is set up. Never record
   a test you did not read back in Studio.
9. **Tell the owner what Studio shows:** that the test is set up (or, for a video scheduled to go public later, waiting
   for it to go public), with each option's title, and how long YouTube says it will run. If Studio refused any step,
   say exactly what it said.

## Rules

- **Only the test.** Never change the video's own title, thumbnail, description, visibility or schedule, and never
  delete anything. Changing the title or thumbnail of a video with a test running stops the test.
- **Go by what the page says, not by where things were.** Studio's layout changes. Find the A/B testing control by its
  name, and if you can't find it, say so; don't guess at another control.
- **The words are the owner's.** Type titles exactly as given. If one is refused (too long, not allowed), stop and say so;
  don't rewrite it.
- **One video.** Do this for the video you were asked about and no other.
- **Later, the result.** YouTube shows the winner in Studio when the test ends, in up to two weeks. When the owner asks,
  open the same page and read them the result. Then record that the test is over (`prepare_post`, `action: "split_test"`,
  `test_set_up: false`, with `test_outcome` set to `winner`, `inconclusive`, `removed`, or `unknown`, `winning_option` set
  to `1`, `2`, or `3` when a winner was chosen, and a short `outcome_note` of what Studio reported): until that is recorded,
  Distribution Engineer keeps the video's title and thumbnail as they are, because changing either stops a test, and saving
  the result lets future packaging reuse what won.
