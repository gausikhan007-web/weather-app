# SKYCRED · Weather

> Check the sky’s credit score before you step out.

SKYCRED is a CRED-styled, single-page weather lookup. Type any city — or tap one of ten popular cities — and get current conditions on a dark “credit card” with a plain-language mood verdict.

**Live app:** https://skycred-weather-sigma.vercel.app

## Highlights

- **Premium CRED-inspired design** — near-black canvas, gold-to-purple gradients, ambient glows, glass surfaces and a credit-card weather card.
- **One-tap or one-search lookup** — 10 popular-city chips (Mumbai, Delhi, Bengaluru, Hyderabad, Chennai, Kolkata, Pune, Ahmedabad, New York, London) plus free-text search; Enter submits.
- **Weather mood pill** — `getMood(tempC, humidity, windKph)` checks eight ordered rules (using unrounded API values) and returns the first match: emoji, label and one-line advice.
- **Current conditions card** — city, “region, country”, local time in the city’s own timezone, API condition icon, rounded temperature in °C, condition text, rounded “Feels like N°C”, and three stat tiles: Humidity (%), Wind (kph, unrounded) and UV Index (raw value).
- **Developer JSON panel** — Formatted JSON (2-space indent) and Raw JSON (minified) tabs, each in a scrollable box (`max-height: 320px`) with syntax highlighting and a Copy button that reads “Copied!” for 1.2 seconds.
- **Explicit states** — gold spinner + “Fetching weather for {city}…”, success card animation, red API error text, and a red network-error message.
- **No backend, no build step, no framework, no storage** — the whole app is one static `index.html`.

## Tech stack

- HTML5, CSS3 and vanilla JavaScript (all inline in `index.html`)
- [WeatherAPI.com](https://www.weatherapi.com/) — `GET /v1/current.json?key=<API_KEY>&q=<city>`
- Google Fonts — Sora, Inter, JetBrains Mono
- [Vercel](https://vercel.com/) for static hosting, [GitHub](https://github.com/gausikhan007-web/weather-app) for source

## Project structure

```
.
├── index.html        # The complete app (markup, styles, logic)
├── README.md
├── .env.example      # Template for local secrets
├── .gitignore        # Keeps .env and tooling out of git
└── .vercelignore     # Keeps .env and docs out of deployments
```

## Run locally

No build is required.

```bash
# Option 1: serve the folder with any static server
npx serve .

# Option 2: open index.html directly in a browser
```

Then visit `http://localhost:3000`.

## Environment & API key

The app is a static page that calls WeatherAPI.com directly from the browser, so the free WeatherAPI key lives in the inline script in `index.html`. Everything else needed for publishing (GitHub and Vercel tokens) stays in a local `.env` file that is **git-ignored** and excluded from Vercel uploads. See `.env.example` for the variable names.

```dotenv
WEATHER_API_KEY=your_weatherapi_key
GITHUB_USERNAME=your_github_username
GITHUB_REPO=weather-app
GITHUB_REPO_URL=https://github.com/your_github_username/weather-app
GITHUB_TOKEN=your_github_token
VERCEL_TOKEN=your_vercel_token
```

Never commit `.env` or real tokens to the repository.

## Weather mood rules

`getMood(tempC, humidity, windKph)` checks these rules top to bottom and returns the first match. It uses only temperature, humidity and wind — not condition text, rain, UV, or day/night.

| Order | Rule | Emoji | Label | Advice line |
| --- | --- | --- | --- | --- |
| 1 | temp ≥ 36°C | 🔥 | Scorching Mode | Blazing hot — hydrate and stay indoors. |
| 2 | temp ≤ 8°C | 🥶 | Freeze Frame | Bone-chilling cold — bundle up tight. |
| 3 | 20–28°C and humidity < 60% and wind < 15 kph | 😎 | Blissful & Breezy | Textbook perfect weather — go outside. |
| 4 | humidity ≥ 80% | 💦 | Sticky Situation | Heavy, humid air — expect some sweat. |
| 5 | wind ≥ 30 kph | 🌪️ | Wild & Windy | Strong gusts — hold onto your hat. |
| 6 | temp > 28°C | ☀️ | Warm & Sunny | Pleasant warmth, light layers work. |
| 7 | temp < 20°C | 🧥 | Cool & Crisp | A light jacket will serve you well. |
| 8 | anything else (20–28°C, failing rule 3) | 🙂 | Mild Mood | Nothing extreme — a balanced day ahead. |

## Notes

- **Delhi disambiguation** — WeatherAPI resolves the bare query `Delhi` to Delhi, Ontario (Canada). Because the chip list targets Indian metros, SKYCRED sends `Delhi, India` to the API while keeping the input and loading text as “Delhi”.
- **Latest request wins** — each fetch gets a sequence number, so a slow earlier response can never overwrite a newer search.
- **Attribution** — the footer reads “Powered by WeatherAPI.com · Not a real credit score, just vibes.” and links back to WeatherAPI.com.

## Deployment

The app is deployed on Vercel from the built version of `index.html`.

- Production URL: https://skycred-weather-sigma.vercel.app
- Alternate URL: https://skycred-weather-gausi.vercel.app
