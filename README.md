# 🦔 Hog the Million

A small browser arcade game about scaling a startup to **1,000,000 customers** by unlocking **17 PostHog products** as upgrades.

▶️ **Play:** https://scisouz.github.io/hog-the-million/

![Gameplay](demo.gif)

> **Disclaimer:** This is an unofficial, fan-made prototype. It is **not** an official PostHog product or service, and it is not affiliated with, sponsored by, or endorsed by PostHog Inc. All product names and trademarks belong to their respective owners.

---

## How to play

Guide Max the hedgehog around the arena, collect customers, and spend Funding on upgrades. Reach 1,000,000 customers to win, or keep going in Endless Mode. The start screen has two quick looping demos: one for the dash-and-slam, one for collecting customers.

| Action | Keyboard | Touch |
|---|---|---|
| Move | `WASD` / arrow keys | Press and hold, Max follows your finger |
| Why Not Now? (dash) | `Space` | Double-tap the arena, or the 🚀 button |
| Pause | `Esc` | ⏸ Pause button |

**Things to know**

- 🚀 **Why Not Now?** is your dash. It collects customers and is the only way to slam bugs. It starts at roughly a 12s cooldown, and Feature Flags cuts that to about 2s.
- 🐛 **Bugs** wander in from the edges. Without **Error Tracking**, touching one costs you 25% of your funding (at most once per bug per second), and the bug stays put until you slam it. With Error Tracking, bugs bounce off Max, and every bug slam sets off an area blast.
- 🌀 **Do More Weird:** every so often a viral post pops up with a funding bonus. The game freezes while it is open.
- 💰 **Customer colors show their value:** gold are regular customers, 🟠 orange are VIPs (Web Analytics) and 🩷 pink are Enterprise Whales (Revenue Analytics), the most valuable of all. Higher tiers are bigger and glow more, and whales pulse. Purple ones are small LLM token bursts.
- 📈 **Product-Market Fit:** keep a long pickup streak going for a bonus and a short multiplier burst.
- 🧪 **Experiments (A/B)** gives 20% of pickups a 3x payout.
- The sidebar lists all 17 products. Each unlock raises your global multiplier.
- The game **pauses automatically** when the tab or window loses focus.
- After a win you get your time, a **personal best** (saved in your browser only) and a **Copy my result** button.

---

## Run it locally

It is a single self-contained file, so there is no build step and no dependencies.

```bash
git clone https://github.com/scisouz/hog-the-million.git
cd hog-the-million
# open index.html in your browser, or serve it:
python3 -m http.server 8000   # then visit http://localhost:8000
```

---

## PostHog setup

Analytics and feature flags are optional and **off whenever `apiKey` is empty**, in which case the game runs normally and sends nothing anywhere.

> The hosted build sends events to the author's PostHog project. If you fork or copy this game, replace the token with your own (or empty it) so your players' data doesn't land in someone else's project.

1. Create a PostHog project (a dedicated one for the game is recommended) and copy its **public project token** (`phc_…`).
2. In `index.html`, find `POSTHOG_CONFIG` and fill it in:

   ```js
   const POSTHOG_CONFIG = {
     apiKey: 'phc_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
     apiHost: 'https://us.i.posthog.com', // or 'https://eu.i.posthog.com'
     enableSessionReplay: HOG_URL_PARAMS.get('replay') === '1' // off unless ?replay=1
   };
   ```

   Only ever use the public `phc_` token here. Never put a personal API key (`phx_…`) in this file, because everything in it is public.
3. Create these feature flags (both fall back to their defaults if they don't exist):

   | Flag | Type | What it does |
   |---|---|---|
   | `auto-upgrade-ff` | Multivariate (`manual-upgrade` / `auto-upgrade`), used as an experiment | `auto-upgrade` makes the game buy the next affordable upgrade automatically. |
   | `use_fake_ceo_quotes` | Boolean | When on, the "Do More Weird" popups use invented parody posts (marked **PARODY**) instead of the real ones. |
4. Optional: create a **Survey** (popover) in PostHog that is shown when the event `playtest_survey_opened` fires. The pause menu and the win screen both trigger that event.

### Product coverage

| PostHog product | How it is used |
|---|---|
| Product analytics | Custom events (table below), funnels, retention and paths |
| Feature flags and Experiments | `auto-upgrade-ff` and `use_fake_ceo_quotes`, with flag exposure sent by the SDK |
| Surveys | Native PostHog survey, triggered by `playtest_survey_opened` |
| Error tracking | `capture_exceptions` is on. Unhandled errors and promise rejections arrive as `$exception` events with `run_id`, `game_version`, `game_elapsed_sec`, `game_customers` and `game_upgrades` attached. Test it with `?debug=throw` (unhandled) or `?debug=handled` (caught and sent with `captureException`). Exceptions from test links carry `is_debug_error: true`. |
| Heatmaps | `capture_heatmaps` is on. View it in the PostHog Heatmaps page with the Display URL set to the live site, or through the toolbar after adding the site to your authorized URLs. Click positions are most useful on the start screen, sidebar and modals. |
| Session replay | **Off for everyone.** Open the game with `?replay=1` to record your own session. It also needs session recording enabled in your project settings. |
| Web analytics | `$pageview` plus UTM parameters on shared links (`utm_source=share`, `utm_medium=result`) |
| Logs | Every game event below is also sent as a structured log record with `posthog.logger` (service `hog-the-million`, environment `production` on GitHub Pages and `development` elsewhere). Unhandled errors and promise rejections are logged at `error` level. View them in the PostHog Logs page and filter by service name. Console autocapture is **off**, so only what the game sends goes to PostHog. |

### Events sent

| Event | When |
|---|---|
| `$pageview` | Page load |
| `$feature_flag_called` | Flag exposure, sent by the PostHog SDK once flags have loaded |
| `$exception` | Unhandled error or promise rejection (error tracking) |
| `game_started` | A run begins |
| `product_upgrade_purchased` | Any upgrade bought (`product_id`, `product_name`, `cost_paid`, `trigger_source`, `time_since_last_upgrade_sec`) |
| `why_not_now_used` | First dash of each run only |
| `product_market_fit_achieved` | Capped at 3 per run |
| `ceo_viral_post_triggered` | A "Do More Weird" popup appears (`ceo_popup_number` counts them within the run) |
| `game_paused` / `game_resumed` | Pause menu (`game_paused` includes `trigger_source`: `manual` or `auto_blur`) |
| `game_quit_early` | Run quit from the pause menu |
| `million_customers_reached` | Win |
| `result_shared` | "Copy my result" clicked after a win |
| `endless_mode_entered` | Continued after winning |
| `playtest_survey_opened` | Feedback survey requested from the pause or win screen |

Each of these events is also sent to PostHog Logs (`game_quit_early` as `warn`, `game_paused`, `game_resumed` and `why_not_now_used` as `debug`, the rest as `info`), with the same properties as log attributes. Page load logs a `page_loaded` record and errors log `unhandled_error` or `unhandled_rejection`.

Every game event also carries `game_version`, `run_id`, elapsed time, customers, funding, upgrade count, the flag variant, and basic device context (viewport size, touch or keyboard). The end-of-run events (`million_customers_reached`, `game_quit_early`) add running totals such as bugs slammed, bugs that hit Max, Why Not Now? uses and Product-Market Fit streaks.

### Telling runs and sessions apart

- **`run_id`** is a random UUID created for every run. "Play Again" or a page refresh starts a new one, so the same person's plays can be separated. Filter or break down by it in PostHog.
- **`$session_id`** is added by PostHog to every event and marks one browser visit (it ends after 30 minutes of inactivity). A session can contain several runs.
- **`distinct_id`** is an anonymous per-browser ID. The game never identifies anyone.
- Events the SDK sends itself (`$pageview`, `$feature_flag_called`) carry `$session_id` but not `run_id`.

### Privacy notes

- Session replay is **off** unless you add `?replay=1`, and autocapture is off.
- Heatmaps record click positions and the page URL, not typed text.
- Logs only contain the game's own records (the event properties above, and error messages). `captureConsoleLogs` is not enabled, so nothing else the browser prints reaches PostHog.
- `person_profiles` is set to `identified_only`, and the game never identifies anyone.
- When a token is set, PostHog stores a cookie or localStorage entry in the browser. The game itself stores one value in localStorage: your personal best win time.
- The survey comment box is free text. Players should not enter personal information.
- Ad blockers will block PostHog requests, so those players' events (and flag values) won't arrive. The start screen shows a notice when it detects this.

---

## Deploy on GitHub Pages

1. Keep `index.html`, `og-image.png` and `demo.gif` in the root of the repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute or two, the site is live at `https://scisouz.github.io/hog-the-million/`.
5. Optional: under **Settings → General → Social preview**, upload `og-image.png` so the repository link also shows a card.

---

## Project notes

- Single file: HTML, CSS, JavaScript and a canvas game loop, with no framework.
- Styling uses a **precompiled Tailwind CSS** build inlined in the file. If you add new Tailwind utility classes, regenerate that CSS block (the Tailwind Play CDN is intentionally not used).
- **Tuning knobs** near the top of the script: `GAME_TUNING` (`customerRatio`, `upgradeMultStep`) speeds runs up or slows them down for live demos, and `SKILL_CD_SCALE` scales every skill cooldown at once.
- Debug helper: run `inspectHogTelemetry()` in the browser console to see the events the game has queued.
- Share previews use `og-image.png` (1200×630).
- Version: `1.16`.

## Credits

Built with AI assistance. Game design and direction by the repository owner.

## License

[MIT](LICENSE)
