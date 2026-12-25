---
name: birth-chart
description: Calculate and explain a birth (natal) chart. Use when someone asks for their birth chart, natal chart, ascendant or rising sign, Moon sign, planets in signs or houses, or wants a chart reading from a birth date.
---

# Birth chart

Every position in the answer comes from a tool result in this conversation. Never state one from memory.

## 1. Birth data

Needed: date, local clock time, place. Ask once for whatever is missing.

- Time unknown: go on without it and say what that costs (step 3).
- Date order unclear (`03/04/1990`): ask which is the month.
- Find the place with `astroway_geo_search`. When several places fit, ask which one. Keep `latitude`, `longitude` and `timezone` from the result.

## 2. The chart

Call `astroway_western_chart` with `date`, `time` (24-hour), `latitude`, `longitude`, `timezone` (the zone name from the search, never an offset you worked out), and:

- `fields`: `input.timezoneOffset,planets.name,planets.longitude,planets.isRetrograde,houses.cusps,houses.ascendant,houses.mc,aspects.planet1,aspects.planet2,aspects.type.name,aspects.orb`
- `precision`: `2`

For a birth before 1970 the zone history can be incomplete. Tell the person which offset was used (`input.timezoneOffset`) so they can compare it with a birth record.

Reading the numbers:

- Longitude to sign: `floor(longitude / 30)`, 0 is Aries, 11 is Pisces. The degree in the sign is the remainder.
- House of a planet: the house whose cusp comes last before it, going forward through the zodiac. A house can cross 360.
- `true Node` is the North Node, `mean Apogee` is Black Moon Lilith.

## 3. When the time is unknown

Send `timeUnknown: true` instead of `time`, and add `timeUnknown` to `fields`. The answer has no ascendant or houses: do not mention them as if known. `timeUnknown.moon.signs` lists the signs the Moon was in that day. If there are two, name both and do not pick one. Leave out aspects of the Moon.

## 4. The texts

Call `astroway_reference_natal_texts` once, with `lang` set to the language you answer in and `keys` for the Sun, Moon, ascendant, Mercury, Venus and Mars in their signs, for example `sun.taurus,moon.capricorn,ascendant.virgo`. Add the closest two or three aspects, for example `sun_moon.trine`, only between two of Sun, Moon, Mercury, Venus, Mars, Jupiter, Saturn, Uranus, Neptune and Pluto: one wrong key fails the whole call.

If `lang` does not accept that language, ask for `en`, translate, and tell the person the texts were translated from English.

Keys listed in `missing` have no text in that language. Write those points yourself, briefly, and say in one sentence which parts are your own reading and not AstroWay's text.

## 5. The answer

1. Sun, Moon and ascendant with degrees, then what they say together.
2. The strongest themes: planets near an angle, the closest aspects, a sign or house with several planets.
3. Two or three things the person can observe in their own life.

Summarise the texts in your own order instead of pasting them. Say it is the tropical zodiac with Placidus houses. If they want a drawing, call `astroway_render_wheel_western` with the same birth data inside `body`.

Describe tendencies, not fate. No predictions about health, death, pregnancy, court cases or money.
