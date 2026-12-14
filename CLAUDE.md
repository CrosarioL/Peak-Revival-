# Peak Revival posting system (read before touching anything)

This repo posts videos automatically: GitHub Actions runs `post.py` at 8:47am, 1:47pm and 7:47pm US Eastern. Each run posts ONE video from `queue.json`:
1. Instagram reel (the CTA comment is added about 15 minutes later)
2. Instagram trial reel of the PREVIOUS video, a few hours after its main reel, using its own altered copy `videos/trial_<name>.mp4` (3% zoom, slight colour shift, near-silent noise, fresh encode; made automatically by `make_trial.py` when videos are queued). Posting the identical file minutes after the main reel got flagged as "similar content" with 0 views, so never post the same file as both.
3. ONE Facebook Page post (never two)
4. TikTok (optional, `tiktok.py`): runs only when `brand.json` has `"tiktok"` and the `TIKTOK_*` secrets exist; a TikTok failure never blocks Instagram/Facebook.

Scheduling: GitHub runs this account's scheduled workflows hours late or not at all, so `clock.yml` keeps its own time: it waits until each posting time and wakes `post.yml` (a `tick`), then starts its own next run before GitHub's 6-hour job limit (its cron only restarts it if the chain breaks). `post.yml` also wakes every 20 minutes as a backup. `slot.py` lets only the first wake-up after each posting time post (`last_slot.txt` records the last handled time). Manual runs always post.

Brand settings live in `brand.json`. The Meta token is the `META_TOKEN` repository secret; never put a token in any file or commit.

## Queuing videos from Google Drive (easiest)
Write `batch.txt` (blocks separated by a line `---`): Drive link on the first line, then the Instagram caption, then optionally `COMMENT: ...`, then optionally `FB:` followed by a separate Facebook caption (last in the block).
Run `python3 queue_from_drive.py batch.txt`, then `git add videos queue.json && git commit -m "Queue <idea>" && git push`.
Facebook posts automatically get `fb_link_line` from `brand.json` as the FIRST line of the caption (product link). A queue entry may also have its own `fb_caption` (used on Facebook instead of `caption`).

## Queuing a new batch (one idea, 3 versions)
1. Write `batch.json`: `[{"file": "/abs/path/v1.mp4", "caption": "...", "comment": "..."}, ...]`
2. `python3 add_videos.py batch.json`. It copies the files into `videos/`, puts them ahead of older videos, and refuses exact duplicate files or repeated captions.
3. `git add videos queue.json && git commit -m "Queue <idea name>" && git push`

## Rules
- Every version must be a real variation (different hook, pixels, CTA or body), never the same file re-uploaded.
- Do not add a second Facebook post, and do not post anything by hand with the API; let the schedule do it.
- Do not change the trial logic in `post.py` (trials use the public video link; the repo must stay public for that).
- Videos must be under 95 MB.
- Health supplement content: no claims that the product cures, treats or prevents any disease, and no medical or before/after promises. Describe ingredients and how people use it; keep any benefit wording general and truthful.

## Captions (Stack Science)
Every caption: hook line, 1-3 short lines of value (sources/disclaimer allowed), then a DIRECT-RESPONSE call to action. Never "link in bio" anywhere (TikTok has no bio link until 1,000 followers; links can't be clicked), never a raw link in Instagram or TikTok captions, no "🔗" CTA line at the top. Never re-post or re-schedule a video that already went out (TikTok hides it as unoriginal).

The CTA is copywriting, not a label. It must:
- hit the pain point or fear from THAT video (losing muscle with age, getting weaker, watching it disappear in a hospital bed, "skinny-fat", plateaus) and make waiting feel costly;
- give a new reason to act now, never repeat what the video already explained (don't offer to "tell them what's in the stack" when the video just showed it);
- name the product (Peak Revival's Muscle Stack) and one clear action;
- stay honest: no cure/prevent/guaranteed-result claims; frame it as what lifters use alongside training.

Good: "Most guys only start caring about muscle once it's already going. Don't be most guys. Comment YES and I'll send you the Muscle Stack 👇"
Good: "Every year you wait, the reserve gets smaller. Start building it while it's easy. Comment YES for the stack 👇"
Bad: "Comment YES and we'll tell you what's in the stack" (repeats the video, no reason to act). Bad: anything with "link in bio".

- Instagram: end with the comment keyword YES (the DM automation sends the link to every commenter). Then 3-5 hashtags.
- Facebook: the product link is added automatically as line 1 (`fb_link_line`); end with "...tap the link above 👆" (via `fb_caption`).
- TikTok (`tiktok_caption`, required for every video): no links and no comment-for-link (TikTok has no DM automation). Use a search CTA, e.g. "...Search \"Peak Revival Muscle Stack\" and start building your reserve today."

## TikTok (scheduled in TikTok Studio, not by the scripts)
- TikTok's API only posts publicly from an app TikTok has approved, and its rules exclude tools for your own accounts ("Apps must not be for private or personal use"). So `brand.json` `tiktok.mode` is `studio`: `post.py` skips TikTok entirely.
- Whenever videos are queued, also schedule them in TikTok Studio by running the local script on the user's Mac (no Claude browser clicking): `python3 ~/.posting-hq/tiktok_schedule.py hayattime|stackscience` (`--dry-run` prints the plan). It refreshes a copy of the user's proxied Chrome profile, refuses to run if the browser IP equals the Mac's (proxy off), copies the TikTok login cookies from the user's real Chrome (so the real Chrome must be signed into that brand's TikTok account; the script checks the account name and stops otherwise), uploads each pending video at full quality with its TikTok caption (`tiktok_caption`, or `caption` with the "Comment YES" part swapped for `tiktok.cta`), schedules it at its Instagram slot rounded up to 5 minutes, and marks the entry with `tiktok_studio`. Uploads are slow through the proxy (minutes per video); run it in a Terminal tab and let it finish.
- After scheduling, record it on the queue entry: `"tiktok_studio": {"scheduled_for": "<ISO UTC>", "account": "<username>"}` (add `"link"` once it is live), commit and push. Posting HQ counts these.
- The old API code (`tiktok.py`, modes `draft`/`direct`) still works if the app is ever approved; the `TIKTOK_*` secrets stay.

## Posting HQ (dashboard)
- `stats.yml` runs `stats.py` (read-only) after every post and every 6 hours and commits `stats.json`: Instagram/trial/Facebook numbers, thumbnails, queue, idea + format per video.
- When queuing, add every new file to `content_map.json` as `{"file.mp4": {"idea": "...", "format": "..."}}` so the dashboard can rank ideas (average across versions) and formats. Reuse existing format names.
- The dashboard is the Claude artifact "Posting HQ"; a scheduled task ("Sync Posting HQ", every 3 hours while the Claude app is open) copies stats.json into it via `~/.posting-hq/build_docs.py`. New brands go in that script's ACCOUNTS list.

## Stories (Instagram + Facebook Page stories, separate content)
- Story files go in `stories/`, the queue is `stories.json`. Queue new ones with `python3 stories.py --add <files>` (jpg/png images or mp4 videos 3–60 s, 9:16; PNG is converted to JPEG; exact duplicates are refused), then `git add stories stories.json && git commit -m "Queue stories" && git push`.
- `post.yml` runs `stories.py` right after each reel run: ONE story per posting time, to the Instagram story and the Facebook Page story (a story is not a feed post, so the one-Facebook-post rule is unaffected). Set `"fb_stories": false` in brand.json to skip Facebook stories. A story failure never blocks the reels.
- TikTok stories can't be automated: TikTok only allows stories from its phone app (not TikTok Studio on a computer).
- The user drops new story files in ~/Documents/Claude/<Brand>/Stories.
