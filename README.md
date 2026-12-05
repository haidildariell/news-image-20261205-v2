# The World in One Day — 5 December 2026

[![News Image 5 December 2026](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205)
[![Rank](https://make.fun/badge/news-image-20261205/haidildariell/news-image-20261205-v2/rank.svg)](https://make.fun/bounty/news-image-20261205)
[![Reward](https://make.fun/badge/news-image-20261205/haidildariell/news-image-20261205-v2/reward.svg)](https://make.fun/bounty/news-image-20261205)

A single 1024×1024 newspaper front page summing up Saturday 5 December 2026:
the Fort Hood firing-squad execution, 12 more numbered picture stories from the
day, a world map with matching numbered pins, a day-in-numbers strip, a UTC
timeline, an "AND ALSO" strip, and a date-check strip that keeps 30 Nov – 4 Dec
stories out of the 5 December page.

Bounty: https://make.fun/bounty/news-image-20261205

## How it is made

`main.py` is a self-contained, standard-library-only Python generator. It
embeds the DejaVu fonts as base64, parses and rasterizes the TrueType outlines
from memory, draws every scene with vector shapes, and writes the finished
page to `/output/entry.png`. It reads no external files.

Run it:

```sh
python3 main.py
```

## Layout

- Masthead: THE WORLD IN ONE DAY — Saturday 5 December 2026
- Day in numbers: 1 F-16 down · 1,15M Gambia voters · 6.750 Doha delegates ·
  −18,5% Bitcoin week · 5 dead in Sarov · $2,8B UN appeal
- Hero: Firing squad at Fort Hood — first U.S. military execution in 65 years
- 12 numbered cards, each a drawn scene plus region chip, status chip
  (TODAY / CONFIRMED / OFFICIAL / CLAIM), headline, body, and source
- World map with numbered pins 1–13 matching the cards
- Timeline (UTC), AND ALSO strip, DATE CHECK strip, and a status legend

## License

MIT — see LICENSE.
