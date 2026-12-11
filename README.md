# ThumbStop

Will your Reel/Short/TikTok get reach? ThumbStop simulates a small audience of viewer personas reacting to your script, then gives you a **reach score (0-100)**, what to fix, and **better hooks**.

```bash
pip install -e .            # offline heuristic mode, zero dependencies
pip install -e ".[llm]"     # + LLM persona simulation (set ANTHROPIC_API_KEY)

thumbstop analyze script.txt --niche fitness
thumbstop plan --niche fitness --days 7
thumbstop post https://example.com/reel.mp4 "caption"        # dry-run
thumbstop post https://example.com/reel.mp4 "caption" --yes  # publish (needs IG_USER_ID, IG_TOKEN)
```

Example:

```
REACH SCORE: 49/100 (average)  [heuristic]
Fix these:
  - Hook never addresses the viewer ('you') directly.
  - Under 8s: too short to deliver value or earn a follow.
```

See [ROADMAP.md](ROADMAP.md) for the roadmap. Contributions welcome: persona packs, better heuristics, calibration data. MIT licensed.

## Crowd simulation (every metric, every format)

Simulates a population of viewers (age groups, user types, interests, followers vs cold feed) deciding whether to skip, how long to stay, and what to do.

```bash
thumbstop crowd reel.mp4 --niche fitness                      # video/audio: transcribed, real timings
thumbstop crowd slides/ --kind carousel --caption "..."       # folder of slide1.txt.. (or images + API key for vision)
thumbstop crowd post.json                                     # spec: {"kind","slides"|"script"|"body","caption","topics"}
thumbstop crowd post.txt --kind text --platform linkedin -n 5000 --followers 0.1
thumbstop crowd reel.txt --kind reel --hooks                  # LLM writes hooks, the same crowd re-scores each
```

Reports skip rate, 3s hold, retention curve (or reach per slide), watch %, completion, replays, likes, comments, shares, saves, profile visits, follows, link clicks, not-interested, engagement, with +/- error bars and tables by age, user type, and followers vs cold feed. The score compares your post to a neutral average post of the same kind, topic and length shown to the same crowd (50 = average).
The population priors in `demographics.py` are assumptions, not measured data: use results to compare drafts and find weak segments, and run `calibrate` against your real numbers.

## Calibration (learn from your real results)

```bash
thumbstop analyze s.txt --save day1                 # remember the prediction
thumbstop result day1 --media-id <IG_MEDIA_ID> x=0  # or: result day1 reach=900 likes=50 comments=4 shares=9 saved=12
thumbstop calibrate                                 # after 5+ posts, re-weights the score toward what actually predicts engagement
```

## Video input

```bash
pip install -e ".[video]"
thumbstop analyze reel.mp4 --niche fitness   # transcribes, scores the real first 3s, dead air and pacing
```

## Persona packs

Each niche has its own audience and hook trigger words. `thumbstop packs` lists them; `--niche fitness` picks one.
Make your own by dropping `~/.thumbstop/packs/<niche>.json` (see `src/thumbstop/packs/fitness.json` for the format) - PRs with new packs are welcome.

## Web UI

```bash
python dev_server.py        # local preview at http://localhost:8000
vercel                      # deploy: Vercel picks up public/ and api/analyze.py
```

The public web version runs the offline scorer only. Set `THUMBSTOP_WEB_LLM=1` plus `ANTHROPIC_API_KEY` on the server to enable LLM mode (this spends your API credits on every visitor request).

## Trends -> hook ideas

```bash
thumbstop trends --niche fitness --ideas 5
```

Pulls what's trending (Google Trends, your niche's subreddits via Reddit RSS, Hacker News for tech) and ranks hook ideas with the same scorer you use on your own scripts. Add `"subreddits": [...]` to a pack to choose the sources. Reddit rate-limits anonymous clients; if a source fails you get a warning and the rest still work. Trending audio isn't covered: Instagram has no public API for it.

## Validation

`python scripts/validate.py` prints a model report (stability across crowds, direction of each effect, ordering against a human-labelled ladder, segment sanity, score distribution, calibration recovery, speed) and `pytest` runs 38 tests including a 250-case fuzz run.
What this shows: the simulation is stable (score noise is about +/-3 points, so treat gaps under 5 as noise), each lever moves the score the right way, and it ranks posts like a human would on a small labelled set.
What it can't show: that scores match real platform performance. That needs your real results via `thumbstop calibrate`.

## Example Posts and Sample Crowd Outputs

### 1. Reel Example

**Input:** `example/reel.txt`

**Command:**

```bash
thumbstop crowd example/reel.txt --kind reel
```

**Output:**

```text
CROWD SCORE: 77/100 (viral potential)   reel on instagram, 2000 simulated users, 25% followers, ~26.9s
topics: education, tech   (50 = a neutral average post, 100 = double on every metric)

skip rate 19.3% +/-1.7%   3s hold 80.7% +/-1.7%   avg watched 40.7% +/-2.1%   completion 20.0% +/-1.8%   replays 5.1%
likes 8.2% +/-1.2%   comments 0.5% +/-0.3%   shares 1.3% +/-0.5%   saves 3.8% +/-0.8%
profile visits 2.8% +/-0.7%   follows 0.1% +/-0.2%   link clicks 0.0%   engagement 13.9%   not interested 0.3%

Retention: 10%:81%  20%:53%  30%:45%  40%:39%  50%:34%  60%:30%  70%:27%  80%:24%  90%:21%  100%:19%

By age:
  13-17       n=152   skip 16%  watched 42%  like 9.2%  share 0.0%  save 4.0%
  18-24       n=633   skip 15%  watched 39%  like 10.1%  share 1.3%  save 4.1%
  25-34       n=606   skip 18%  watched 42%  like 7.4%  share 1.8%  save 4.0%
  35-44       n=310   skip 26%  watched 41%  like 8.1%  share 1.3%  save 3.9%
  45-54       n=152   skip 23%  watched 39%  like 5.9%  share 1.3%  save 3.3%
  55+         n=147   skip 27%  watched 42%  like 4.8%  share 0.7%  save 2.0%

By user type:
  casual      n=517   skip 17%  watched 42%  like 9.1%  share 2.1%  save 3.3%
  engager     n=191   skip 13%  watched 43%  like 15.7%  share 1.6%  save 3.1%
  lurker      n=324   skip 12%  watched 47%  like 2.5%  share 0.3%  save 4.3%
  saver       n=93    skip 11%  watched 47%  like 5.4%  share 1.1%  save 17.2%
  scroller    n=712   skip 30%  watched 32%  like 4.9%  share 0.7%  save 0.7%
  sharer      n=113   skip 8%  watched 51%  like 15.9%  share 2.6%  save 6.2%
  superfan    n=50    skip 0%  watched 68%  like 42.0%  share 4.0%  save 22.0%

By audience:
  cold feed   n=1474  skip 25%  watched 36%  like 6.2%  share 0.8%  save 3.0%
  followers   n=526   skip 2%  watched 55%  like 13.7%  share 2.9%  save 5.9%

Insights:
  - Biggest retention cliff between 2.7s and 5.4s: re-hook or cut there.

Hook issues:
  - No number or concrete result in the hook - specifics stop the scroll.
```

**What to learn:** This example demonstrates how ThumbStop analyzes a reel script and identifies audience retention and hook issues.

### 2. Carousel Example

**Input:** `example/carousel1/`

**Command:**

```bash
thumbstop crowd example/carousel1 --kind carousel
```

**Output:**

```text
CROWD SCORE: 61/100 (good)   carousel on instagram, 2000 simulated users, 25% followers, ~24.6s
topics: tech, education   (50 = a neutral average post, 100 = double on every metric)

skip rate 44.2% +/-2.2%   3s hold 55.8% +/-2.2%   avg watched 36.5% +/-2.1%   completion 21.4% +/-1.8%   replays 0.0%
likes 6.3% +/-1.1%   comments 0.4% +/-0.3%   shares 1.0% +/-0.4%   saves 4.0% +/-0.9%
profile visits 2.2% +/-0.6%   follows 0.0% +/-0.0%   link clicks 0.0%   engagement 11.8%   not interested 0.2%

Reach per slide: 1:100%  2:42%  3:34%  4:28%  5:24%

By age:
  13-17       n=152   skip 50%  watched 33%  like 7.2%  share 0.0%  save 2.6%
  18-24       n=633   skip 42%  watched 35%  like 7.0%  share 0.9%  save 4.6%
  25-34       n=606   skip 43%  watched 38%  like 5.9%  share 1.3%  save 4.1%
  35-44       n=310   skip 47%  watched 38%  like 6.5%  share 1.0%  save 4.2%
  45-54       n=152   skip 45%  watched 37%  like 5.9%  share 1.3%  save 4.0%
  55+         n=147   skip 48%  watched 35%  like 4.8%  share 0.7%  save 2.7%

By user type:
  casual      n=517   skip 41%  watched 39%  like 7.0%  share 1.9%  save 3.9%
  engager     n=191   skip 35%  watched 39%  like 11.5%  share 1.6%  save 3.1%
  lurker      n=324   skip 34%  watched 43%  like 3.4%  share 0.0%  save 4.6%
  saver       n=93    skip 44%  watched 39%  like 6.5%  share 1.1%  save 14.0%
  scroller    n=712   skip 59%  watched 26%  like 2.5%  share 0.3%  save 1.1%
  sharer      n=113   skip 29%  watched 48%  like 12.4%  share 1.8%  save 5.3%
  superfan    n=50    skip 2%  watched 72%  like 40.0%  share 4.0%  save 26.0%

By audience:
  cold feed   n=1474  skip 55%  watched 29%  like 4.1%  share 0.6%  save 2.6%
  followers   n=526   skip 13%  watched 57%  like 12.6%  share 2.1%  save 8.0%

Insights:
    - Works for people who already follow you but not for strangers: the hook relies on context new viewers lack.
    - Biggest drop-off is at slide 2 (58% of viewers leave): tighten or reorder around it.

Hook issues:
    - No number or concrete result in the hook - specifics stop the scroll.
    - Hook never addresses the viewer ('you') directly.
    - No curiosity gap or tension - promise a payoff the viewer must watch to get.
```

**What to learn:** This example shows how ThumbStop evaluates carousel slides and audience engagement.

### 3. Text Post Example

**Input:** `example/text-post.txt`

**Command:**

```bash
thumbstop crowd example/text-post.txt --kind text --platform linkedin
```

**Output:**

```text
CROWD SCORE: 62/100 (good)   text on linkedin, 2000 simulated users, 25% followers, ~13.2s
topics: education   (50 = a neutral average post, 100 = double on every metric)

skip rate 51.6% +/-2.2%   3s hold 48.4% +/-2.2%   avg watched 41.1% +/-2.2%   completion 24.6% +/-1.9%   replays 0.0%
likes 6.6% +/-1.1%   comments 0.1% +/-0.1%   shares 1.2% +/-0.5%   saves 3.5% +/-0.8%
profile visits 2.1% +/-0.6%   follows 0.0% +/-0.0%   link clicks 0.0%   engagement 11.5%   not interested 0.4%

Retention: 10%:83%  20%:50%  30%:37%  40%:34%  50%:32%  60%:30%  70%:28%  80%:27%  90%:25%  100%:24%

By age:
  18-24       n=269   skip 51%  watched 39%  like 7.1%  share 3.0%  save 1.5%
  25-34       n=772   skip 54%  watched 39%  like 6.3%  share 1.3%  save 4.2%
  35-44       n=520   skip 52%  watched 41%  like 6.9%  share 0.6%  save 3.6%
  45-54       n=306   skip 52%  watched 42%  like 6.5%  share 0.7%  save 3.9%
  55+         n=133   skip 33%  watched 55%  like 6.0%  share 1.5%  save 2.3%

By user type:
  casual      n=467   skip 49%  watched 42%  like 6.6%  share 1.3%  save 3.0%
  engager     n=182   skip 40%  watched 51%  like 17.6%  share 1.1%  save 3.3%
  lurker      n=297   skip 45%  watched 45%  like 2.0%  share 0.3%  save 4.4%
  saver       n=100   skip 40%  watched 46%  like 4.0%  share 1.0%  save 18.0%
  scroller    n=758   skip 65%  watched 32%  like 2.8%  share 0.8%  save 0.4%
  sharer      n=131   skip 45%  watched 45%  like 9.2%  share 5.3%  save 3.0%
  superfan    n=65    skip 3%  watched 79%  like 40.0%  share 3.1%  save 18.5%

By audience:
  cold feed   n=1468  skip 66%  watched 31%  like 3.5%  share 0.7%  save 1.6%
  followers   n=532   skip 13%  watched 68%  like 15.2%  share 2.8%  save 8.8%

Insights:
  - Resonates with 55+ (skip 33%) but loses 25-34 (skip 54%).
  - Works for people who already follow you but not for strangers: the hook relies on context new viewers lack.
  - Biggest retention cliff between 1.3s and 2.6s: re-hook or cut there.

Hook issues:
  - No number or concrete result in the hook - specifics stop the scroll.
  - Hook never addresses the viewer ('you') directly.
  - No curiosity gap or tension - promise a payoff the viewer must watch to get.
```

**What to learn:** This example demonstrates how ThumbStop evaluates a text post's engagement, audience interest, and performance.

### 4. JSON Specification Example

**Input:** `example/post.json`

**Command:**

```bash
thumbstop crowd example/post.json
```

**Output:**

```text
CROWD SCORE: 68/100 (good)   text on instagram, 2000 simulated users, 25% followers, ~8.8s
topics: education, health, diy   (50 = a neutral average post, 100 = double on every metric)

skip rate 45.3% +/-2.2%   3s hold 54.7% +/-2.2%   avg watched 50.5% +/-2.2%   completion 30.0% +/-2.0%   replays 0.0%
likes 7.3% +/-1.1%   comments 0.5% +/-0.3%   shares 1.2% +/-0.5%   saves 3.2% +/-0.8%
profile visits 2.6% +/-0.7%   follows 0.1% +/-0.1%   link clicks 0.0%   engagement 12.3%   not interested 0.2%

Retention: 10%:94%  20%:76%  30%:56%  40%:41%  50%:38%  60%:36%  70%:34%  80%:32%  90%:31%  100%:29%

By age:
  13-17       n=152   skip 48%  watched 50%  like 9.9%  share 0.0%  save 1.3%
  18-24       n=633   skip 45%  watched 48%  like 6.8%  share 1.3%  save 3.8%
  25-34       n=606   skip 49%  watched 48%  like 6.8%  share 1.3%  save 3.1%
  35-44       n=310   skip 45%  watched 53%  like 8.7%  share 1.3%  save 3.9%
  45-54       n=152   skip 38%  watched 58%  like 7.2%  share 2.0%  save 4.0%
  55+         n=147   skip 36%  watched 57%  like 6.8%  share 1.4%  save 1.4%

By user type:
  casual      n=517   skip 42%  watched 52%  like 7.3%  share 2.3%  save 2.5%
  engager     n=191   skip 34%  watched 55%  like 14.1%  share 2.1%  save 3.7%
  lurker      n=324   skip 32%  watched 59%  like 4.9%  share 0.3%  save 3.4%
  saver       n=93    skip 44%  watched 54%  like 6.5%  share 0.0%  save 11.8%
  scroller    n=712   skip 61%  watched 40%  like 3.2%  share 0.4%  save 0.7%
  sharer      n=113   skip 35%  watched 60%  like 13.3%  share 2.6%  save 4.4%
  superfan    n=50    skip 2%  watched 84%  like 44.0%  share 4.0%  save 26.0%

By audience:
  cold feed   n=1474  skip 56%  watched 44%  like 5.0%  share 0.9%  save 2.2%
  followers   n=526   skip 15%  watched 70%  like 13.9%  share 2.3%  save 6.3%

Insights:
  - Works for people who already follow you but not for strangers: the hook relies on context new viewers lack.
  - Biggest retention cliff between 1.8s and 2.6s: re-hook or cut there.
  - text is a weak format on instagram (native formats do far better); consider reworking it.

Hook issues:
  - No number or concrete result in the hook - specifics stop the scroll.
  - No curiosity gap or tension - promise a payoff the viewer must watch to get.
```

**What to learn:** This example demonstrates how ThumbStop processes a post defined using a JSON specification.
