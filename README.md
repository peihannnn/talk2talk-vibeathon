# talk2talk

Finds Steam games whose players are asking, in their own language, for a translation that doesn't exist yet.

**[Project page and demo video](https://peihannnn.github.io/talk2talk-vibeathon/)**

Built by Brooke Jiang and David White Wolf at the Bluehost AI Builder Tour Vibeathon, December 2026. Brooke came up with the idea and wrote the [requirements](docs/requirements.md).

## What it found

267 games scanned in 12 languages, giving 1,966 language leads and 1,876 translated player quotes.

## How it works

1. **Collect:** Python scripts gather public Steam reviews, favoring the most helpful of the last year.
2. **Tag:** AI agents mark whether each candidate review asks for a language or complains about a translation, and translate it into English.
3. **Score:** leads are ranked with plain counts, never an AI score.
4. **Act:** the app shows the evidence and an outreach draft for a translator to send. It also has play-money prediction markets, a language coach and open language packs.

The app was made in Bluehost's AI Builder. The data pipeline runs separately, in Python. [How it was built](talk2talk-workflow.md) covers each step.

## Limits

- Native speakers have not yet checked the AI tags.
- The language coach and help assistant are rule-based, not live AI.
- Commercial use of Steam data would need a legal check.

## In this repo

| Path | What it is |
| --- | --- |
| `tools/collect.py` | Collects Steam reviews |
| `tools/build_seed.py` | Scores leads and builds the import file |
| `data/phrases.json` | Phrasebook taken from player reviews |
| `talk2talk-workflow.md` | Build notes |

The raw review dumps are too large to include. `tools/collect.py` collects a fresh set.
