# Case for the Canopy

A road is being built through Shah Alam Community Forest in Selangor, Malaysia. In this browser game you walk that forest, collect real plant records as evidence, and defend them at a hearing where a developer tears apart your weakest card first.

The forest, the road and every plant in the game are real. The developer, the hearing and the claims are fictional, and they don't represent any real person, company or government body.

**[Play it in your browser](https://case-for-the-canopy.vercel.app).** No download or account needed, and it works on phones too.

![The hearing: the grades are revealed and the yellow creeper turns out to be a trap](docs/hearing.jpg)

## How it plays

**Walk the forest.** The map is drawn from OpenStreetMap, so the trails, streams, forest boundary and the road under construction ([way 1352630127](https://www.openstreetmap.org/way/1352630127)) all sit where they do in real life. Every marker is a real plant record, placed where someone recorded it: 65 records of 39 species, all within a kilometre of the road.

![Walking the forest, with the road cutting through it](docs/walk.jpg)

**Read the evidence.** Walk up to a plant and its evidence card opens, with photos, a map of where else it grows in Peninsular Malaysia, whether it's native, and a published source for what it does in the forest. The card never tells you how strong the evidence is. You judge that from the clues, and you can only keep six cards.

**Defend it at the hearing.** The developer makes three claims, and each needs specific proof:

| The developer says | You need to show |
|---|---|
| "It's scrub, and a road through scrub harms nothing." | Tall trees forming a canopy, and the shade plants beneath them |
| "Name one thing here worth stopping a road for." | A rare plant |
| "Whatever happens inside this forest stays inside it." | Plants that hold the soil, and plants that grow in wet ground |

When you present, the grades are revealed and the developer attacks your weakest card, then the next weakest, until one holds. Weak cards break, cost you credibility and leave your case file for good. Hit zero credibility and the panel stops listening.

**Print the brief.** Win all three hearings and you can print an A4 brief that cites every plant back to its record and source, so anyone can check the case for themselves.

**Learn as you go.** The first time you play, four short notes walk you through the goal, finding plants, reading the clues and building your case, with one more at your first hearing. Each shows only once. The full tutorial is the Field guide: open it from "How to play" on the title screen, the Field guide button in the forest or at the hearing, or the pause menu (Esc). It covers the goal, keyboard and touch controls, grading, the clues on every card, the hearing, the case board and credibility, and the game pauses while it's open.

## What the terms mean

- **GBIF** (Global Biodiversity Information Facility) is an open, international database of where plants and animals have been seen, pooled from museums, universities and citizen scientists on apps like iNaturalist. Each record is one species, at one place, on one date, with an ID anyone can look up.
- **Kew** is the Royal Botanic Gardens, Kew. Its World Checklist of Vascular Plants lists where each plant species is native, which is how the game decides whether a plant belongs in Malaysia.
- **Native** plants grow here naturally. **Introduced** ones were brought in by people, and **invasive** ones are introduced plants that spread and push out the native forest.
- **Location accuracy** is how far a record's pin could be from where the plant was. The best records here are accurate to a few metres, while one fern's pin could be 31 km out, which makes it useless as proof of anything near the road.

## How a card is graded

No AI decides a grade. Fixed rules in [`src/rules.js`](src/rules.js) do, and `npm test` checks them.

| Grade | Rule | At the hearing |
|---|---|---|
| Observed | Native, with a published role, a photo, a location accurate to 100 m or better, and within 250 m of the road | Holds |
| Cited | The same, but farther than 250 m from the road or without a usable photo | Holds |
| Inferred | No published role, or a location too rough to trust | Breaks |
| Trap | Invasive, introduced or planted, so it says nothing about the native forest | Breaks |

The current data has 5 Observed, 12 Cited, 31 Inferred and 17 Trap records. Native status comes from Kew's data for Malaya. Roles come from Malaysian sources first, such as MyBIS, FRIM, the Sarawak Forest Department and Malaysian university journals, and a plant only counts as rare if a Malaysian source calls it threatened or endemic.

## How Graphify is used

[Graphify](https://graphify.com/) turns a folder of files into a knowledge graph. The game uses it in two ways.

**The case graph powers the hints.** [`scripts/build-casefile.mjs`](scripts/build-casefile.mjs) writes 57 linked Markdown notes into [`casefile/`](casefile/): one per species, one per kind of evidence, one per claim and one for the forest. Graphify turns them into a graph of 57 nodes and 60 edges, exported to [`data/graph.json`](data/graph.json). The game reads that graph for:

- the case board, which follows each claim to the evidence it needs and the plants that give it, then marks those plants in the forest;
- the "Connected evidence" section on every card;
- the field notes at each hearing.

Graphify marks every edge it builds from written notes as inferred, so the game treats the graph as a hint, never as proof. Grades are kept out of the notes on purpose, so a hint can't give one away. Explore it at [/case-graph.html](https://case-for-the-canopy.vercel.app/case-graph.html).

**The code graph maps the game itself.** Graphify run over `src/` gives 146 nodes and 337 edges in 9 clusters, committed in [`docs/graphify-out/`](docs/graphify-out/) with its report and an interactive `graph.html`.

One thing worth knowing if you try this: I first linked the notes with `[[wikilinks]]`, and Graphify picked up 26 of 50 links. Relative Markdown links got all 52.

Graphify uses Gemini to read the notes. That's the only AI in the project, it only runs when the graph is rebuilt, and nothing calls an AI model while you play.

## Run it locally

```bash
git clone https://github.com/CoolerGit/case-for-the-canopy.git
cd case-for-the-canopy
npm install
npm run dev      # http://localhost:5173
npm test         # grading and hearing rules
```

The game needs no keys. Only rebuilding the case graph does:

```bash
uv tool install "graphifyy[gemini]"
cp .env.example .env    # add GEMINI_API_KEY from https://aistudio.google.com/apikey
npm run build:graph
```

`npm run build:data` rebuilds the plant data from GBIF, Kew and the role sources.

## About the data

The plant records are a saved GBIF snapshot from 25 December 2026, labelled on screen. They're saved rather than fetched live because every record needs its native status, source and grade checked before it can be played. The main photo for each record ships with the game, the gallery photos load from GBIF, and every card credits its photographer and licence.

## Credits

Plant records from [GBIF](https://www.gbif.org/) contributors, mostly iNaturalist observers. Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors. Native status from the [World Checklist of Vascular Plants](https://powo.science.kew.org/), Royal Botanic Gardens, Kew. Fonts: Chillax and Gambetta from [Fontshare](https://www.fontshare.com/).

Built solo for [CrackleHacks 2026](https://cracklehacks.devpost.com/) by [CoolerDude](https://github.com/CoolerGit).
