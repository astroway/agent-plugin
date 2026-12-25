---
name: best-places
description: Find places that suit a birth chart with astrocartography. Use when someone asks where to live, move, work, study or travel by astrology, asks about astrocartography or relocation, or wants to compare cities for their chart.
---

# Best places for a chart

Every city, distance and score comes from a tool result in this conversation.

## 1. What is needed

- Birth date, local clock time and place. The time is essential here: the lines move about one degree of longitude every four minutes. If the time is unknown, say this method cannot be used and offer a birth chart instead.
- What the place is for: career, love, home, study, adventure and so on.
- Any limits: countries, city size.

Find the birthplace with `astroway_geo_search` and keep its `latitude`, `longitude` and `timezone`. When several places fit, ask which one.

## 2. The list

If the purpose does not clearly match an area, read the 19 areas with `astroway_geo_acg_categories` (free) and use its `id`. Names and descriptions can come back in Ukrainian: translate them.

Call `astroway_geo_acg_best_places` with everything inside `body`: `date`, `time`, `timezone`, `latitude`, `longitude`, `category`, `limit` (8 is enough), and when asked `countries` (two-letter codes) and `minPopulation`. Set `excludeNoTravel` to `true` unless the person asked about a specific country it would remove.

## 3. One city in detail

For a city the person is considering, call `astroway_geo_relocation` with `body.natal` (the birth data) and `body.target` (`latitude`, `longitude` of the city from `astroway_geo_search`). Next to `body` send `fields`: `natal.houses.ascendant,natal.houses.cusps,relocated.houses.ascendant,relocated.houses.mc,relocated.houses.cusps,natal.planets.name,natal.planets.longitude` and `precision`: `2`. The planets keep their longitudes; only the houses change. A planet's house is the one whose cusp comes last before it, going forward through the zodiac, across 360 if needed. Compare the new ascendant and the houses of the planets with the birth chart.

## 4. The answer

For each of the first three to five cities: which line runs near it, how far in kilometres, and what that line is said to support. Name challenging lines too. `supportive` and `challenging` are separate totals: a strong place can be a demanding one.

Say how the list was limited. Small towns can come first because the ranking looks at distance to the lines, not at jobs, cost or safety; offer a higher `minPopulation`. A move also depends on visas, work and people: the chart is one view, not a decision. Do not promise results and give no medical, safety, legal or financial advice, also when the area is health.
