# 🦔 Hog the Million

A small browser arcade game about scaling a startup to **1,000,000 customers** by unlocking **17 PostHog products** as upgrades.

▶️ **Play:** https://&lt;your-username&gt;.github.io/&lt;repo-name&gt;/

> **Disclaimer:** This is an unofficial, fan-made prototype. It is **not** an official PostHog product or service, and it is not affiliated with, sponsored by, or endorsed by PostHog Inc. All product names and trademarks belong to their respective owners.

---

## How to play

Guide Max the hedgehog around the arena, collect customers, and spend Funding on upgrades. Reach 1,000,000 customers to win, or keep going in Endless Mode.

| Action | Keyboard | Touch |
|---|---|---|
| Move | `WASD` / arrow keys | Press and hold, Max follows your finger |
| Why Not Now? (dash) | `Space` | Double-tap the arena, or the 🚀 button |
| Pause | `Esc` | ⏸ Pause button |

**Things to know**

- 🚀 **Why Not Now?** is your dash. It collects customers and is the only way to slam bugs. It starts at a 13s cooldown, and Feature Flags cuts that to 2s.
- 🐛 **Bugs** wander in from the edges. Without **Error Tracking**, touching one costs you 25% of your funding. With Error Tracking, bugs bounce off Max, and every bug slam sets off an area blast.
- 🌀 **Do More Weird:** every so often a viral post pops up with a funding bonus.
- 📈 **Product-Market Fit:** keep a long pickup streak going for a bonus and a short multiplier burst.
- 🧪 **Experiments (A/B)** gives pickups a chance at a 3x payout.
- The sidebar lists all 17 products. Each unlock raises your global multiplier.

---

## Run it locally

It is a single self-contained file, so there is no build step and no dependencies.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
# open index.html in your browser, or serve it:
python3 -m http.server 8000   # then visit http://localhost:8000
```

Without a PostHog token (see below) the game runs normally and sends nothing anywhere.

---

## PostHog setup

Analytics and feature flags are optional and **off until you add a project token**.

1. Create a PostHog project (a dedicated one for the game is recommended) and copy its **public project token** (`phc_…`).
2. In `index.html`, find `POSTHOG_CONFIG` and fill it in:

   ```js
   const POSTHOG_CONFIG = {
     apiKey: 'phc_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx',
     apiHost: 'https://us.i.posthog.com', // or 'https://eu.i.posthog.com'
     enableSessionReplay: false
   };
   ```

   Only ever use the public `phc_` token here. Never put a personal API key (`phx_…`) in this file, because everything in it is public.
3. Create these boolean feature flags (both default to off if they don't exist):

   | Flag | What it does |
   |---|---|
   | `auto_upgrade_rollout` | When on, the game buys the next affordable upgrade automatically. |
   | `use_fake_ceo_quotes` | When on, the "Do More Weird" popups use invented parody posts (marked **PARODY**) instead of the real ones. |

### Events sent

| Event | When |
|---|---|
| `$pageview` | Page load |
| `game_started` | A run begins |
| `product_upgrade_purchased` | Any upgrade bought (`product_id`, `product_name`, `cost_paid`, `trigger_source`) |
| `why_not_now_used` | First dash of each run only |
| `product_market_fit_achieved` | Capped at 3 per run |
| `ceo_viral_post_triggered` | A "Do More Weird" popup appears |
| `game_paused` / `game_resumed` | Pause menu |
| `game_quit_early` | Run quit from the pause menu |
| `million_customers_reached` | Win |
| `endless_mode_entered` | Continued after winning |
| `playtest_survey_opened` / `_dismissed` / `_submitted` | In-game feedback form (`survey_name`, `rating`, `comment`) |

Every event also carries `game_version`, `run_id`, elapsed time, customers, funding, upgrade count, and basic device context (viewport size, touch or keyboard).

### Privacy notes

- Session replay and autocapture are **off**, and PostHog's built-in surveys are disabled.
- `person_profiles` is set to `identified_only`, and the game never identifies anyone.
- When a token is set, PostHog stores a cookie or localStorage entry in the browser.
- The survey comment box is free text. Players should not enter personal information.
- Ad blockers will block PostHog requests. Those players' events (and flag values) won't arrive.

---

## Deploy on GitHub Pages

1. Keep `index.html` in the root of the repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute or two, the site is live at `https://<your-username>.github.io/<repo-name>/`.

---

## Project notes

- Single file: HTML, CSS, JavaScript and a canvas game loop, with no framework.
- Styling uses a **precompiled Tailwind CSS** build inlined in the file. If you add new Tailwind utility classes, regenerate that CSS block (the Tailwind Play CDN is intentionally not used).
- Debug helper: run `inspectHogTelemetry()` in the browser console to see the events the game has queued.
- Version: `beta-v12`.

## Credits

Built with AI assistance. Game design and direction by the repository owner.

## License

Choose a license and add a `LICENSE` file (MIT is a common choice for small projects), or remove this section.
