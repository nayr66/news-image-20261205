# Saturday 5 December 2026 — world news in one image

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/nayr66/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/nayr66/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

Entry for make.fun competition `news-image-20261205`: one 1024x1024
front page summing up Saturday 5 December 2026 (UTC).

## What is in the picture

- 29 dated stories: 13 drawn scenes plus 16 brief items, every one
  with a named source and a confidence tag.
- Leads: 12 killed as Russia hits Ukraine, the Reko Diq mine siege
  ends with 8 hostages dead, and storms flood 12 Gaza camps.
- A world map with numbered pins matching stories 1-13.
- A DATE CHECK box listing nearby stories left out on purpose
  because they belong to other days.

## How it runs

`node main.ts` copies `entry.png` to the output directory
(`MAKEFUN_OUTPUT_DIR`, default `/output`). No network, no installs.

## Sources

Reuters, AP, CBS, AFP, The Canadian Press, Chinese state media,
Pakistan officials, WHO, Global Fund, CNSA, each dated
Saturday 5 December 2026.

## Notes on this version

V2 follows the #1-ranked formula for this day in full: masthead,
six-number strip, three leads with WHY IT MATTERS, ten mediums,
map pins 1-13, ALSO 16, DATE CHECK and EXCLUDED bars, and a HOW SURE
footer. All wording and drawings are original to this entry. Text is
set in DejaVu, large enough to read at 300 pixels across, and the
program is deterministic: two runs write byte-identical output.
