# Built Twice

> *"Every construction project reports percent complete. Almost none report percent original."*

An interactive dashboard that replays the two construction campaigns of Luxembourg's Gëlle Fra, the Monument du Souvenir on Place de la Constitution, week by week.

### ▶ [Open the live dashboard](https://khadijatheanalyst.github.io/built-twice/)

Drag the scrubber, or press **Run the full take** to watch both builds end to end.

[![The dashboard at the end of the 1984 to 1985 rebuild](docs/preview.png)](https://khadijatheanalyst.github.io/built-twice/)

---

## Project Overview

| Attribute | Detail |
|-----------|--------|
| **Subject** | Monument du Souvenir (Gëlle Fra), Luxembourg City |
| **Type** | Concept dashboard, illustrative data |
| **Built with** | HTML, CSS, vanilla JavaScript, hand drawn SVG |
| **Dependencies** | None |
| **Timeline modelled** | 155 weeks across two campaigns, 62 years apart |
| **Live page** | [khadijatheanalyst.github.io/built-twice](https://khadijatheanalyst.github.io/built-twice/) |

---

## Personal Context

I walk past this monument most weeks. I knew the outline of its history: put up in 1923, torn down under the occupation in 1940, missing for forty years, back on the obelisk in 1985.

What I had never thought about is how much of what I am actually looking at was made in the 1980s.

At work I keep seeing "percent complete" treated as if it answered the question. It rarely does. A project can finish and still hand over something fairly different from what was specified. This monument makes that visible in a way a spreadsheet never does.

---

## Key Numbers

| Metric | 1921 to 1923 | 1984 to 1985 |
|--------|---------:|---------:|
| Weeks on site | 125 | 30 |
| Complete at handover | 100% | 100% |
| **Original 1923 material** | **100%** | **39%** |
| Gap | 0 points | **61 points** |

The statue came back. The monument did not.

---

## How It Works

One scrubber spans both construction campaigns:

**Act I, 125 weeks, 1921 to 1923.** The obelisk rises in 18 granite courses, the capital goes on, the figure is set and then gilded. The two curves on the chart sit exactly on top of each other, because everything going up is the original.

**21 October 1940.** A hard cut. The figure is pulled down, striking her head on the ground.

**Act II, 30 weeks, 1984 to 1985.** The base and shaft go back up in new stone, the feet are recast, the head is repaired. Only in the last weeks does the original figure return. The curves separate and finish 61 points apart.

The elevation drawing is to scale, roughly 21 m of obelisk under a 3 m figure, and it renders 1923 and 1984 material in different fills. The rebuilt monument is visibly two toned.

There is also a **Run the full take** button, which plays the whole sequence with a three second hold at each end. That one is for screen recording.

---

## The Model

Each element carries a share of the whole monument. After the rebuild, "original" means 1923 material still standing.

| Code | Element | Share | After 1985 |
|:----:|---------|------:|------------|
| `GF` | Figure, body | 26% | original |
| `SH` | Obelisk shaft | 32% | rebuilt |
| `BS` | Base and steps | 12% | rebuilt |
| `HD` | Head and neck | 7% | original, repaired |
| `LW` | Laurel wreath | 6% | original |
| `BF` | Bronze figures (2) | 6% | per the 1920 plan |
| `CP` | Capital | 5% | rebuilt |
| `FT` | Feet | 4% | recast |
| `IN` | Inscription | 2% | recarved |

Original material after 1985 = 26 + 7 + 6 = **39%**.

---

## Documented vs Illustrative

This matters, so it gets its own section.

**Documented**, from the sources listed below:

* Claus Cito wins the design competition in 1920. His plan is a 3 m figure on a 20 m obelisk, with two bronze figures at the base
* The monument is unveiled on Place de la Constitution in 1923
* It is dismantled under the occupation. On 21 October 1940 the figure falls and the neck and feet are damaged
* In 1980 two officials of the City of Luxembourg find the statue beneath the stands of the old municipal stadium
* Reconstruction from the original pieces begins late in 1984
* The figure returns to the obelisk in May 1985 and is reinaugurated on 23 June, National Day, before Grand Duke Jean
* The feet had to be rebuilt, and the inclination of the head differs from the original
* In 2010 the statue travels to the Luxembourg Pavilion at the Shanghai World Expo

**Illustrative**, generated for this project:

* The 125 week and 30 week programmes, and every weekly progress curve. No public week level schedule of either campaign exists
* The element shares in the table above. These are my own apportionment of the monument by element

The 39% follows from those shares. Change them and the number changes. What does not change is that it sits far below 100, which is the point of the piece.

**This is not an official project or conservation report.** The dashboard says so too, in its "The record" tab, along with the places where sources disagree.

### Sources

* [luxembourg.public.lu, Gëlle Fra](https://luxembourg.public.lu/en/society-and-culture/history/gelle-fra-hallmark-society-luxembourgish-history.html)
* [Gëlle Fra, Wikipedia](https://en.wikipedia.org/wiki/G%C3%ABlle_Fra)
* [luxembourg-city.com, Gëlle Fra memorial](https://www.luxembourg-city.com/en/place/monument/gelle-fra-memorial)
* [memotransfront.uni-saarland.de (PDF)](https://www.memotransfront.uni-saarland.de/pdf/gelle_fra.pdf)

Sources disagree on several dates. The fall is given as 20 or 21 October 1940, and the unveiling as May 1923, with 27 May cited by some. The dashboard reports the disagreement rather than picking a side.

---

## Repository Structure

```
built-twice/
│
├── index.html          # The whole dashboard: layout, model, SVG charts
├── docs/
│   ├── preview.png     # Header image for this README
│   └── write-up.md     # The story behind the project, as published
├── LICENSE
└── README.md
```

A screen recording of the full replay is attached to the [latest release](https://github.com/KhadijaTheAnalyst/built-twice/releases/latest), rather than committed here, so the repository stays small.

---

## Running It

No build step, no package manager, no server needed.

```bash
open index.html
```

Or serve it locally:

```bash
python -m http.server 8000
```

The only external requests are the Google Fonts stylesheets for Cinzel, IBM Plex Sans and IBM Plex Mono. Everything else, including the charts and the monument elevation, is drawn from the model at render time.

To publish it: **Settings → Pages → Deploy from a branch → main / root**.

---

## Built With

Plain HTML, CSS and JavaScript. No framework and no charting library. The century chart and the scale elevation are both generated SVG.

Built with AI assistance, as part of the AI Academy programme at the Digital Learning Hub.

---

## Licence

MIT. See [LICENSE](LICENSE).
