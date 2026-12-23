# AI video generator prices

What a finished **1-minute Short** and a **10-minute video** cost on 47 AI video generators and on Wyrlo AI, each on its entry plan, in US dollars before tax, cheapest first. Read by Wyrlo AI's team on each tool's own pricing page in December 2026; updated 23 December 2026.

The same table, with what each tool is and the questions it answers, is on wyrlo.com: **[The cheapest AI video generator](https://wyrlo.com/compare/cheapest-ai-video-generator)**.

## The file

[`ai-video-generator-prices.csv`](ai-video-generator-prices.csv): 79 rows, one for each tool and video (42 Shorts, 37 ten-minute videos; a tool whose pages price only one of the two appears once). UTF-8, comma-separated, a header row.

| Column | What it holds |
| --- | --- |
| `video` | `1-minute Short` or `10-minute video` |
| `rank` | Its place in that list, cheapest first |
| `tool` | The tool's name |
| `ours` | `true` for Wyrlo AI, which we make (two rows a list: stock footage, and an AI image in every scene) |
| `kind` | What kind of tool it is |
| `made_of` | What the video is made of on that plan: stock footage, AI images, AI clips, moving images or a presenter |
| `plan` | The plan the figure is on, with its price |
| `cost_usd` | Dollars for that one video, before tax |
| `the_sum` | How the figure was worked out from the plan |
| `checked` | When the tool's pricing page was read |
| `source` | The tool's pricing page |
| `wyrlo_page` | Its comparison page on wyrlo.com, where there is one |

## How the figures were worked out

- **Where they come from:** each tool's own pricing page, read in December 2026, before tax, in US dollars. A yearly-only price is said as yearly; a price in rupees is converted at about ₹88 to $1, and the row says so.
- **Which plan:** the cheapest paid plan that makes the video; for a 10-minute video, the cheapest that makes one.
- **Like for like:** what each video is made of is named beside its price, since stock footage, AI images, AI clips, moving images and a presenter cost differently.
- **Wyrlo AI's figures:** the credits each video uses in the app's default mixes, at $1 for 1,000 credits ([pricing](https://wyrlo.com/pricing)). Wyrlo AI is ours, so weigh its rows accordingly: it is not the cheapest outright (9 tools make a Short for less, 3 a 10-minute video).

Tools whose pages don't state enough to price one video (prices only after sign-up, credits by the second with no rate for a whole video) are left out.

## Use and credit

Licensed under [CC BY 4.0](LICENSE): free to copy, share and adapt, commercially too, with credit. Cite it as:

> Wyrlo AI (2026). AI video generator prices: a 1-minute Short and a 10-minute video, updated 23 December 2026. https://wyrlo.com/compare/cheapest-ai-video-generator. CC BY 4.0.

GitHub's "Cite this repository" button gives the same from [`CITATION.cff`](CITATION.cff).

## Updates

Prices change often: each row says when it was read, so check a tool's own page before you decide. The table is read again from time to time; the newest copy is always the one on [wyrlo.com](https://wyrlo.com/compare/cheapest-ai-video-generator), with the CSV at https://wyrlo.com/data/ai-video-generator-prices.csv. A price that has changed can be reported through an issue here.

Made by [Wyrlo AI](https://wyrlo.com), an AI video studio for YouTube channels and businesses.
