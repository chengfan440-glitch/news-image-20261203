[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/chengfan440-glitch/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/chengfan440-glitch/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

# The World in One Page — 3 December 2026

Entry for the make.fun bounty
**[news-image-20261203 — Sum up 3 December's world news in one image](https://make.fun/bounty/news-image-20261203)**.

One image that sums up the world news of **Thursday 3 December 2026**:
a newspaper front page — masthead with the date, six featured stories
with a headline, a one-sentence summary and a pictogram drawn in code,
and 24 more stories in a world-in-brief grid. **30 stories, 22 countries,
5 continents.** Every story was cross-checked against reporting published
on 3 December 2026; events that happened on 1–2 December are dated as
such in the text and are not presented as 3 December events.

## The six featured stories

1. **Ukraine (lead)** — Third day of strikes hits a Kyiv shopping mall:
   5 killed, 26 hurt (Kyiv Post / Kyiv City Military Administration,
   updated through the morning). The day before, 24 people were killed
   across Ukraine and the German embassy was damaged (Reuters, AP).
2. **China** — Kim Jong Un ends his first state visit to China (1–3 Dec):
   tea with Xi Jinping at Zhongnanhai and a trip to Tianjin
   (KCNA via Korea JoongAng Daily, Yonhap, CNN).
3. **Climate** — November averaged 2.05°C above pre-industrial levels,
   the first month ever past +2.0°C (Copernicus preliminary data, via
   AFP / CNN / Carbon Brief).
4. **Space** — NASA's Europa Clipper swings past Earth at 20:14 UTC,
   about 3,200 km up, for a gravity assist on its way to Jupiter (NASA).
5. **USA** — Warren Buffett dies at 96. He died on Tuesday 1 December,
   Berkshire Hathaway announced (CNN, Reuters, Berkshire Hathaway).
6. **USA** — Nvidia chief Jensen Huang testifies before the Senate
   Banking Committee at 10 a.m. on AI chips reaching China
   (Al Jazeera, AFP, NPR).

## The 24 stories in brief

Mauritania — boat from Senegal capsizes, 100+ feared dead (IOM, 2 Dec);
Lebanon — UN report (1 Dec) finds war crimes likely on both sides;
Gaza — storm floods 20,000 tents, a boy aged 5 drowns; Saudi Arabia —
Houthi missile debris hits a Riyadh tower, 4 hurt; Sudan — UAE quits
the Sudan peace Quad; DR Congo — Kabila rebels take Luvungi, pause
near Uvira; Norway — Nobel Peace Prize chair ousted, a first in
125 years; Spain — PP wins the 29 Nov vote, Vox kingmaker, Sanchez
quits as party leader; South Korea — top court upholds ex-first lady
Kim Keon Hee's 5-year term; Malaysia — ex-PM Muhyiddin cleared of
sedition; Indonesia — state firms to fall from 1,000 to 70 by 2027;
India — US trade talks end on a "positive" note; Serbia — Russian-owned
NIS seeks a US sanctions waiver; NATO — Rubio warns the Ukraine war may
"metastasize"; Arabian Sea — EU boards shadow-fleet tanker Soufia 1,
a first there; USA — Supreme Court split on AR-15 bans, ruling due in
2027; Trump secures his 300th judge; House votes to force release of
more Epstein files; Fort Hood gunman's execution set for 5 December;
private hiring misses forecasts, Fed hike odds at 91%; markets — yen
nears 161 per dollar, Asia stocks rise a 6th day; Gaza peace — Israel
OKs a pilot foreign force, troops may enter in January; sport —
Haaland's 100th home goal as Man City beat Leeds 2-0; Abhishek Sharma
hits 140 off 52 as Punjab–Mumbai set a T20 record of 582 runs.

## Verification notes (what changed vs the first version)

- **Kyiv death toll corrected.** The first version said "21 killed in
  Kyiv". That conflated two different days. The verified figures are:
  **24 killed across Ukraine on 2 December** (Interior Ministry, via
  AP/Reuters; 10 of them in Kyiv) and **5 killed, 26 injured in Kyiv
  on the morning of 3 December** (Kyiv Post, updated 12:29 Kyiv time;
  earlier updates said 4 killed). The "24" in rival entries is the
  2 December nationwide toll, not the 3 December toll — the image
  now keeps the two days apart.
- **"Clipper" is Europa Clipper**, NASA's spacecraft, not an asteroid:
  Earth flyby on 3 December at 20:14 UTC, about 3,200 km above Earth,
  west of Africa, gravity assist towards Jupiter (arrival 2030).
- **Mauritania toll kept cautious.** IOM (2 Dec) says "more than 100
  feared dead"; some later counts run higher and the total was still
  being verified, so the image says "100+ feared dead", not a precise
  number.
- **Dropped as unverified for 3 December:** the earlier version's
  "Pentagon: China tested a space weapon", "Papua New Guinea rejects
  Bougainville independence" and "Nepal confirms 3,915 flood dead"
  could not be tied to 3 December reporting and were removed.
- **South Sudan aid-convoy story dropped:** the ambush that killed
  five aid workers happened on 29–30 June 2026, not in December.

## News sources

Reuters, BBC, AP, AFP, Al Jazeera, CNN, Copernicus Climate Change
Service, NASA, IOM, UN Human Rights Office, Yonhap — all stories were
reported on 3 December 2026 and cross-checked across at least two
outlets. No story was invented; figures use the most widely reported
numbers of the day, and where the toll was still moving the wording
says so ("feared dead", "at least").

## How it is made

- `draw.py` — draws `entry.png` (1024×1024, Pillow) from scratch:
  rectangles, polygons, ellipses and system fonts only. No AI-generated
  images, no photographs, no external assets, no network. Deterministic:
  running it twice produces byte-identical output. Text overflow is a
  hard error in the script (wrapped lines are asserted to fit), so no
  label can silently clip or overlap.
- `main.ts` — the entry program (Node 22, standard library only). It
  copies the committed `entry.png` to `/output/entry.png` and checks
  the gate limits (PNG, ≤ 1 MiB, ≤ 1024×1024) on stderr.

## Run it

```sh
# Regenerate the image (needs Pillow, e.g. pip install pillow)
python3 draw.py

# Run the entry program as the grader does
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# -> out/entry.png, 1024x1024 PNG
```

## License

MIT — see `LICENSE`.
