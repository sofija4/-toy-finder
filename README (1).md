# Inclusive Toy Finder

A Streamlit app that suggests toys based on a child's age, budget, interests,
developmental goals, and sensory and accessibility needs, then shows live prices
with a button that goes straight to the store selling each toy.

Live demo: https://toyrecommender.streamlit.app/

## How it works

1. **Screening.** Each of the 85 toy types in the catalog is tagged with an age
   range, typical price, noise level, flashing lights, small parts, how much hand
   control and mobility it takes, and whether it depends on sight or hearing. A toy
   that conflicts with the child's profile is removed by a hard rule, so a toy with
   flashing lights never reaches a light-sensitive child.
2. **Ranking.** Remaining toys are scored on matched interests and goals plus
   need-specific fit (easy-grip pieces, touch-friendly toys). Every interest and goal
   the parent picks is represented when a toy fits it, and each result explains why
   it was chosen.
3. **Live listings.** For the top picks, the app searches Google Shopping through
   SerpAPI and rechecks every listing's title and price against the same rules
   (budget, age labels, light-up or electronic features, unsafe items like water
   beads). It then looks up which stores sell the best-rated listing and links
   straight to the store's own page.
4. **Plain-language intake (optional).** With an Anthropic API key, parents can
   describe their child in a sentence. Claude converts it into the form's filters,
   which stay visible and editable. The rules above still decide what's shown.

## What's in this repo

| File | What it's for |
| --- | --- |
| `toys.py` | The whole app, in four labeled parts: toy catalog, rules and ranking, outside services, and the interface |
| `requirements.txt` | The two packages Streamlit installs |
| `.streamlit/config.toml` | The app's colors and font |
| `.gitignore` | Keeps API keys and local clutter out of GitHub |
| `.github/workflows/` | The keep-awake workflow (see below) |

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Add your keys to `.streamlit/secrets.toml`. This file is gitignored, so it never
gets uploaded:

```toml
SERPAPI_KEY = "your-serpapi-key"
ANTHROPIC_API_KEY = "your-anthropic-key"   # optional: enables the describe-your-child box
```

On Streamlit Community Cloud, set these in the app's **Settings → Secrets** instead.

## Run

```bash
streamlit run toys.py
```

## SerpAPI usage

A new search uses up to 12 SerpAPI searches: one per toy card to find listings,
and one more per card to find the direct store link. Results are reused for 12
hours, so repeating a search in that window is free.

## Keeping the app awake

Free Streamlit apps go to sleep after 12 hours without visitors. The workflow in
`.github/workflows/` opens the app every 3 hours and clicks the wake button if it
fell asleep.

GitHub pauses scheduled workflows in public repos after 60 days without a commit.
To warn you first, the workflow fails on purpose after 50 days, which makes GitHub
email you. Committing anything, even a small README edit, resets the clock.
