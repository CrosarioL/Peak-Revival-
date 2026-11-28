# Peak Revival auto-poster (Instagram + Facebook)

Posts one video 3 times a day (11:47, 16:47, 20:47 UK winter time). Each video goes out as an Instagram reel (CTA comment added ~15 min later), an Instagram trial reel (non-followers only, different caption) and one Facebook Page post.

**Setup**
1. Instagram must be a professional account (Creator or Business) linked to the brand's Facebook Page.
2. Make a Meta token with the brand's Page and Instagram selected, and add it as the repository secret `META_TOKEN` (Settings, Secrets and variables, Actions).
3. Run the workflow once (Actions, "Post next video", Run workflow). With empty IDs it prints the Page and Instagram IDs; put them in `brand.json`.

**Add videos:** see `CLAUDE.md` (`python3 add_videos.py batch.json`, then commit and push). Keep this repo public so Instagram can fetch trial videos; the token stays private in Secrets.
