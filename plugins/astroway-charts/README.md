# AstroWay Charts

Three skills for astrology in Claude. The positions come from a calculation on the AstroWay server, not from the model's memory, and Claude explains them.

| Skill | Ask, for example |
|---|---|
| **birth-chart** | "Read my birth chart: 15 May 1990, 14:30, Kyiv" |
| **best-places** | "Where in Spain or Portugal would my chart support my career?" |
| **moon-calendar** | "When is the Moon void of course next week?" or "Is Mercury retrograde in February?" |

## What the skills do

- Ask for a missing birth date, time or place instead of guessing it. If you do not know the time, the reading leaves out the ascendant and the houses and says so.
- Take the time zone of the birthplace on that date, summer time included.
- Use the edited AstroWay texts for planets in signs, and say which parts are Claude's own reading when no text exists in your language.
- Keep the answer to what the calculation returned, with degrees you can check.

## What the plugin connects to

One server, `https://mcp.astroway.info/mcp/core`, run by AstroWay. Claude asks you to sign in to an AstroWay account the first time. The free plan has 10,000 credits a month and needs no card. A birth chart with its texts takes about 40 credits, a list of places 50, a month of the Moon calendar 100.

The skills send that server what the question needs: the place name you typed, the birth date, time, time zone and coordinates, the area of life and countries you want compared, or the dates you ask about. They do not send people's names, and the plugin has no scripts, hooks or other connections. See the [privacy policy](https://api.astroway.info/en/privacy/) and the [terms](https://api.astroway.info/en/terms/).

Astrology is for reflection and entertainment. It is not medical, legal or financial advice.

## Install in Claude Code

```
/plugin install astroway-charts --marketplace astroway/agent-plugin
```

## If something goes wrong

- **Claude answers without calculating, or says the tools are missing.** The AstroWay server is not signed in. In Claude Code run `/mcp`, choose the server and sign in; on claude.ai open the connector's settings.
- **Claude says you are out of credits (`OUT_OF_CREDITS`).** The month's allowance is used up. Your balance and renewal day are in the [dashboard](https://api.astroway.info/dashboard/), or ask Claude for your AstroWay account status.
- **The ascendant differs from another program.** Compare the time zone offset Claude names with your birth record, then use the [chart check page](https://api.astroway.info/en/examples/check-chart/).
- **A place is not found.** The list has towns of 1,000 people or more. Name the nearest larger town, or give coordinates.

## Help

[Contact AstroWay](https://api.astroway.info/en/contact/). Building an app instead? The developer plugin is in the [same repository](https://github.com/astroway/agent-plugin).
