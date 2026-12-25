---
name: moon-calendar
description: Look up Moon phases, the Moon's sign, void-of-course Moon, retrogrades, eclipses and planetary hours for real dates. Use when someone asks about the Moon today or in a month, whether Mercury or another planet is retrograde, when an eclipse falls, or asks for a good day by the Moon.
---

# Moon and planet calendar

Dates and times come from a tool result in this conversation, never from memory.

## 1. Place in time

Know today's date and the person's time zone before calling. If the zone is not known, ask for their city, or answer in UTC and say so.

**Times in results that end in `Z` are UTC. Convert them to the person's zone before you name a day or an hour:** a full Moon at 23:30 UTC falls on the next day in Kyiv.

## 2. Which tool

| Question | Tool | Input |
|---|---|---|
| Moon phase and sign at a moment | `astroway_calendar_moon_phase` | `date`, `time`, `timezone`, `latitude`, `longitude` |
| A whole month: phases, sign changes, void of course | `astroway_calendar_lunar_calendar` | `year`, `month`, `timezone` |
| Void-of-course Moon in the next days | `astroway_calendar_moon_voc` | `date`, `time`, `timezone`, `rangeDays` |
| Retrogrades | `astroway_calendar_retrograde_periods` | `startDate`, `endDate`, `planetIds`: 2 Mercury, 3 Venus, 4 Mars, 5 Jupiter, 6 Saturn, 7 Uranus, 8 Neptune, 9 Pluto |
| Eclipses | `astroway_calendar_eclipses` | `year` |
| Planetary hours of a day | `astroway_calendar_planetary_hours` | `date`, `latitude`, `longitude`, `timezone` |

Get coordinates and the zone of a city from `astroway_geo_search`. For a few days use `astroway_calendar_moon_voc`; the whole month costs ten times more.

**Retrogrades:** the answer lists only periods whose first station falls inside the range, so one that began earlier is missing without a warning. Always set `startDate` seven months before the first day the person asks about, and `endDate` one month after the last, then keep the periods that overlap their dates. "Is Mercury retrograde in March?" starts in August of the year before.

**Planetary hours:** a day's list runs from its sunrise to the next sunrise, and hours after midnight are numbered above 24 (27.0 is 03:00 of the next date). For a time before sunrise ask for the previous date and add 24 to the clock time.

**A month of the Moon calendar** is a long answer: ask once and reuse it.

## 3. The answer

Lead with the date and local time asked for. Signs are given as an index: 0 is Aries, 11 is Pisces. For a retrograde give both stations, and the shadow dates only if asked.

For "a good day for ..." list the days that fit the usual rules (waxing Moon to begin, waning to finish, not while the Moon is void of course), and say these are traditional rules. Do not time surgery, medical treatment, trades or court cases by the Moon.
