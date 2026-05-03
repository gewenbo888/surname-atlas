# Surname Atlas · 中华姓氏图谱

A data-driven graph system of Chinese surnames. The bigger sibling of [Ge Clan Atlas](https://ge.psyverse.fun) — covers ~6,000 surnames at scale, with the top 30 in detail.

## Modules

1. **Surname Database** — top 30 surnames with character, pinyin, English, population %, origin pathway, era of first record, mother clan, top provinces; searchable + sortable
2. **Population Distribution Map** — interactive SVG of mainland China, click any of 12 top surnames to see weighted province heat-points
3. **Migration Flow System** — 5 great migration waves (Han diffusion, An Lushan southern crossing, Northern Song collapse, Hongwu repopulation, Manchu sinicization), each with arrow visualization, narrative, and population stats
4. **Surname Network Graph** — 8 ancient mother-clans (姬 姜 嬴 子 姚 妫 妘 祁) at the center, 30 surname nodes orbiting in their lineage groups, click any node for ancestry detail
5. **Historical Timeline** — 8 anchor events from Western Zhou clan-naming to demographic transition, with per-event impact list
6. **Regional Culture Layer** — 5 macro-regions (North China, Yangtze Delta, Lingnan, Fujian/Hokkien, Northeast) with top surnames + dialect group + naming customs
7. **Comparison Engine** — pick any 2 surnames, side-by-side across 9 axes including same-mother-clan detection
8. **Exploration Mode** — free-form search by character, pinyin, region, or era; results as cards
9. **Future Projection** — mainland baseline (2030/2050/2080/2100) and diaspora projection scenarios for surname concentration

## Features

- **Bilingual EN ↔ 中文** instant toggle, localStorage-persisted
- **Cross-module navigation** — clicking a surname in database/explore jumps to distribution; clicking a node in the network graph shows ancestry detail
- **Evidence-grounded** — population data references 2020 PRC census + Yuan Yida surname surveys; migration accounts cite documented history
- **Classical aesthetic** — Noto Serif SC + EB Garamond + JetBrains Mono on ink/gold/cinnabar palette

## Stack

Plain HTML + CSS + vanilla JS — single-file, zero build, Vercel static hosting.

## Links

- **Live:** [surnames.psyverse.fun](https://surnames.psyverse.fun)
- **Vercel:** [surname-atlas.vercel.app](https://surname-atlas.vercel.app)
- **GitHub:** [github.com/gewenbo888/surname-atlas](https://github.com/gewenbo888/surname-atlas)

## About

Part of the [Psyverse](https://psyverse.fun) portfolio by [Gewenbo](https://psyverse.fun) (戈文波) — instruments for thinking at planetary scale.
