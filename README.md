# Inclusive Toy Finder

A Streamlit app that suggests toys based on a child's age, interests, skills to
support, and sensory and accessibility needs. Each idea links straight to a store
that sells it.

Live demo: https://toyrecommender.streamlit.app/

## How it works

1. **Screening.** Each of the 89 toy ideas in the catalog is tagged with an age
   range, typical price, noise level, flashing lights, small parts, how much hand
   control and mobility it takes, and whether it depends on sight or hearing. A toy
   that conflicts with the child's profile is removed by a hard rule, so a toy with
   flashing lights never reaches a light-sensitive child.
2. **Ranking.** Remaining toys are scored on matched interests and skills plus
   need-specific fit (easy-grip pieces, toys you can explore by touch). Every
   interest and skill the parent picks is represented when a toy fits it, and each
   card explains why it was chosen.
3. **Live listings.** For each pick, the app searches Google Shopping through
   SerpAPI and rechecks every listing. It has to be the right kind of toy, new
   rather than secondhand, sensibly priced, labeled for the child's age, and free
   of features that conflict with the child's needs. The best-rated listing is
   shown, with a button that goes straight to a store selling it. A toy with no
   listing that passes is swapped for the next best toy, so every card is a real
   product.
4. **Plain-language intake (optional).** With an Anthropic API key, parents can
   describe their child in a sentence. Claude fills in the form, which stays
   visible and editable. The rules above still decide what's shown.

## Keeping the results accurate

Every tag on a catalog entry must be true of *any* product of that kind. When a
claim depends on the product, like a peg puzzle with vehicle pictures, it's a
**theme**: the app searches for that version and only shows a listing whose title
proves it. Each entry also lists words a listing must include (like "wood" for a
wooden train set) and words that rule it out (like "ride-on" for toy cars).

To add a toy, copy an entry in part 1 of `toys.py` and follow the same rules.

## Design and accessibility

- Headings use Fredoka. Body text uses Atkinson Hyperlegible Next, which the
  Braille Institute designed for readers with low vision.
- The app has light and dark themes. Every text color meets WCAG AA contrast in both.
- Nothing flashes or animates, since many users have sensory sensitivities.
- The interface uses native Streamlit components, so it works with keyboards and
  screen readers, and every product photo has alt text.

## What's in this repo

| File | What it's for |
| --- | --- |
| `toys.py` | The whole app, in four labeled parts: toy catalog, rules and ranking, outside services, and the interface |
| `requirements.txt` | The packages Streamlit installs. The app works on Streamlit 1.50 and up, and uses the newer card grid on 1.67 and up |
| `.streamlit/config.toml` | The app's colors, fonts, and shapes |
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

A new search usually uses 12 SerpAPI searches: one per toy card to find listings,
and one more per card to find the direct store link. If a toy has no listing that
passes the checks, the next best toy takes its place, which can use up to 6 more.
Results are reused for 12 hours, so repeating a search in that window is free.

## Keeping the app awake

Free Streamlit apps go to sleep after 12 hours without visitors. The workflow in
`.github/workflows/` opens the app every 3 hours and clicks the wake button if it
fell asleep.

GitHub pauses scheduled workflows in public repos after 60 days without a commit.
To warn you first, the workflow fails on purpose after 50 days, which makes GitHub
email you. Committing anything, even a small README edit, resets the clock.
