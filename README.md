# Sancera: MCP server for official Swedish, Nordic and European statistics

[![Sancera MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/ai.sancera/sancera/badges/score.svg)](https://glama.ai/mcp/connectors/ai.sancera/sancera)

Ask Claude, ChatGPT or Cursor for official statistics from Sweden, the Nordics and the EU. Sancera connects your assistant to 100+ official sources such as Statistics Sweden (SCB), Sveriges Riksbank, Eurostat and the European Central Bank. It fetches the figures from the original source when you ask, and can calculate with them: a change over time, a ranking, a comparison between countries. Data answers come with a link to the source, and figures can be exported to Excel or CSV.

[Get started](https://sancera.ai/en/docs) · [All sources](https://sancera.ai/en/sources) · [See examples](https://sancera.ai/en/examples)

## Try a comparison

> Which had higher inflation last year, Sweden or Finland? Use Eurostat's HICP for both countries. Show the annual average rate of change, the gap in percentage points and a link to the original table.

Then ask a follow-up.

> Add Denmark and Norway. Show each year from 2021 to 2025 and export the underlying data to Excel.

Using the same measure across countries makes the comparison easier to check. The source links and the Excel or CSV export let you inspect the figures and reuse them in your own analysis.

## More than macro

> Which 10 Swedish municipalities have the highest median income? Rank them and export all 290 to Excel.

> Compare the policy rates in Sweden, Norway, Denmark and the euro area since 2024.

Sancera also covers company registers, municipal key figures, energy, public procurement and legislation.

## Connect your assistant

Sancera is a remote MCP server. Nothing is installed locally.

- **Claude:** add Sancera from the [connector directory](https://claude.ai/directory/sancera).
- **ChatGPT:** add the [Sancera app](https://chatgpt.com/plugins/plugin_asdk_app_6ad7b6a4bbf08191881bd57add29d189).
- **Cursor and other MCP clients:** add `https://mcp.sancera.ai/mcp` as a remote server and sign in.

The [setup guide](https://sancera.ai/en/docs) has the steps for each assistant. The free plan includes 25 data requests per day.

## SCB MCP server for ChatGPT, Claude and Cursor

Looking for an SCB MCP server? Sancera gives your assistant Statistics Sweden's tables, together with the Riksbank, Eurostat, the ECB and 100+ other official sources, through one connection. A few of the most used are listed here. Each page lists what you can ask and shows example answers.

| Source | What it covers |
|---|---|
| [SCB (Statistics Sweden)](https://sancera.ai/en/sources/scb) | Inflation, population, national accounts, labour market |
| [Riksbanken](https://sancera.ai/en/sources/riksbanken) | Policy rate, market rates, exchange rates |
| [Eurostat](https://sancera.ai/en/sources/eurostat) | Comparable statistics for EU member states |
| [ECB](https://sancera.ai/en/sources/ecb) | Euro area policy rates and reference exchange rates |
| [Kolada](https://sancera.ai/en/sources/kolada) | Key figures for Swedish municipalities and regions |
| [Bolagsverket](https://sancera.ai/en/sources/bolagsverket) | Swedish company register |
| [SSB (Statistics Norway)](https://sancera.ai/en/sources/ssb) | Population, economy and labour market in Norway |
| [Statistics Denmark](https://sancera.ai/en/sources/danmarks-statistik) | Official statistics for Denmark |

[See all sources](https://sancera.ai/en/sources)

## About this repository

This repository contains documentation and examples. The server code is not here.

Sancera is an independent service. It is not affiliated with SCB, Riksbanken or any other source listed here. The figures come from each publisher's own open data and are passed on as published. What Sancera calculates from them, such as a change or a ranking, is derived from those figures.

Sancera is listed among the reuse examples on [Sweden's data portal](https://www.dataportal.se/exempel-pa-ateranvandning/officiell-statistik-i-din-ai-assistent-med-kallor-och-export-till-excel).

Questions: [hello@sancera.ai](mailto:hello@sancera.ai)

## På svenska

[Sancera](https://sancera.ai/sv) ger din AI-assistent tillgång till officiell statistik från 100+ källor. Siffrorna hämtas från originalkällan, med källhänvisning och export till Excel eller CSV.

> Jämför styrräntan hos Riksbanken och Norges Bank sedan januari 2024. Visa varje ändring sida vid sida, exportera till Excel och länka till båda källorna.

[Kom igång](https://sancera.ai/sv/docs) · [Alla källor](https://sancera.ai/sv/kallor) · [Exempel](https://sancera.ai/sv/exempel)
