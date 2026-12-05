# Telegram Finance Channel Scraper — Markets & Investing News

Monitor Telegram finance channels with no login — market news, bonds, broker recaps, investing feeds and finance policy through the public web preview. The default pack ships 10 channels, each verified at build time as served by the preview and actively posting; swap in your own list any time.

Monitor public Telegram finance & markets channels through the **no-login web preview** — no Telegram account, no login, no session strings, no proxy setup. Built for people who track the markets on Telegram: traders and analysts, investors, finance-news watchers, and newsletter writers who need to know **what changed since yesterday**, not just download an archive once.

**Run it on Apify:** https://apify.com/apitory/telegram-finance-channel-scraper

## Quickstart

```json
{
  "channels": ["banksta", "investfuture", "bcs_express"],
  "maxPostsPerChannel": 3
}
```

The default input is the verified 10-channel pack below (cap 200 per channel). For scheduled monitoring, set **Only posts since** to yesterday's date so each run returns only what is new.

## The default finance pack

The Actor ships prefilled with **10 public finance channels**, every one verified at build time (2026-12-05) on two checks: the web preview is served, **and the channel is actually posting** (newest post no older than ~26 hours — a monitor pack of dormant channels would be useless):

| Channel | Outlet | Language | Subscribers |
|---|---|---|---|
| `banksta` | Banksta — finance news | RU | 441K |
| `investfuture` | InvestFuture — investing & personal finance | RU | 184K |
| `bcs_express` | BCS Express — broker market recaps | RU | 55.8K |
| `prime1` | Prime — finance news (Prime agency) | RU | 43.8K |
| `cbonds` | Cbonds — bonds & analytics | RU | 34.8K |
| `frank_media` | Frank Media — finance news | RU | 32.3K |
| `investingcom_news` | Investing.com news (unofficial mirror) | RU | — |
| `fxpro` | FxPro — markets analysis | EN | 7.45K |
| `freedom_finance` | Freedom Finance — market commentary | RU | 5.18K |
| `minfin` | MinFin — official finance-policy channel | RU | 49.4K |

Replace or extend the list with any public channels you track — market wires, broker feeds, investing channels, finance-policy sources.

**Why some famous names are NOT in the pack** (all checked at build time): Bloomberg, Reuters, CNBC, MarketWatch, the Financial Times, the Wall Street Journal, Forbes, Morningstar, Barron's, The Economist, Yahoo Finance, Zero Hedge, Forex Factory, Stocktwits, Benzinga, MarketBeat, TradingView, Kitco, the Federal Reserve, Nasdaq, NYSE, Dow Jones, S&P 500 and most official brand and exchange channels (Goldman Sachs, Morgan Stanley, BlackRock, Vanguard, Fidelity, Schwab, Robinhood, Interactive Brokers, eToro, Webull, Saxo Bank, XTB, AvaTrade, Pepperstone, Admiral Markets, Plus500, Tinkoff, Sberbank, Alfa-Bank, VTB, Finam, MOEX, the Central Bank of Russia) serve **no public web preview**, so no no-login tool can read them. A few famous-looking usernames are **squatted, repurposed or for sale** — `seekingalpha` (16 subscribers, username-for-sale ads only) and `thestreet` (10 subscribers, same pattern) are not the real outlets; `investingcom` is a "username for sale" notice; `investing` is listed for $65,000; `stocks` (132K) is crypto news mixed with casino ads, not a markets wire; `moex_news` is a general-news aggregator despite its name. And several once-real channels are **dormant** — Bloomberg last posted September 2026, `tradingview` June 2025, `finviz` February 2019, `fintwit` January 2022, `economy` November 2026 (Persian-language, repurposed), `fxstreet` November 2026 (betting spam). The pack above contains only channels whose identity and activity were verified from their actual posts.

## Monitoring workflow

1. **Schedule it.** Run the Actor on a schedule (e.g. hourly or daily) from the Apify Console.
2. **Set the rolling window.** Put yesterday's date in **Only posts since** — each run then returns only what is new since the last cycle. The per-channel cap (default 200) is a safety net, applied *after* counting.
3. **Read the statuses.** Every channel that could not be served comes back as a named status item (`itemType: "channel_status"`) — for a monitor, a channel going silent or disabling its preview is itself a signal, and it is **never charged**.
4. **Rank by views.** Each post carries its view count at pull time, so you can sort a day's output by what actually travelled. Market-moving stories (Banksta, Prime, BCS Express) and investing explainers (InvestFuture) are the highest-signal items in this pack — filter by channel to watch one wire alone.

For a one-off archive backfill instead, clear the date window and set the cap to 0 — the walk goes back to post 1 of each channel.

## What you get per post

`channelUsername`, `channelTitle`, `subscribers`, `postId`, `postUrl`, `dateISO`, `text` (plain), `textHtml`, `views`, `forwards` (always `null` — the web preview does not display forward counts, and we never invent data), `mediaType` (photo / video / document / poll / none; media files themselves are not downloaded). A run summary (posts available vs returned per channel, pages fetched, failed requests) is stored in the Key-Value store under `OUTPUT` — never as a dataset item, so you are never charged for it.

## Use cases

- **Market-news monitoring** — market moves, central-bank and policy news as they post (Banksta, Prime, Frank Media).
- **Broker-recap tracking** — daily trading summaries and market outlooks (BCS Express, Freedom Finance).
- **Bonds & rates watch** — ratings, issuance and analytics (Cbonds).
- **Investing feeds** — personal-finance and investing explainers (InvestFuture).
- **Finance-policy watch** — official fiscal-policy announcements (MinFin).
- **Newsletter and research feeds** — the markets cycle on Telegram, structured.
- **Alerting pipelines** — schedule runs and diff for genuinely new posts.

## Sample output

One real record from this Actor's verification run (2026-12-05, Banksta on the Kazakh regulators backing Freedom Holding amid the SEC suit; `textHtml` omitted here for brevity — it is included in the dataset):

```json
{
  "itemType": "post",
  "channelUsername": "banksta",
  "channelTitle": "Банкста",
  "subscribers": 441000,
  "postId": 106936,
  "postUrl": "https://t.me/banksta/106936",
  "dateISO": "2026-12-05T14:24:01+00:00",
  "text": "Казахстанские финансовые регуляторы поддержали Freedom Holding Corp. Тимура Турлова и обратились к клиентам в связи с иском SEC.\n\n“Казахстанские компании группы Freedom не являются ответчиками по иску SEC к Freedom Holding Corp. Все они работают в штатном режиме и выполняют нормативы”, – сказано в совместном заявлении Агентства по регуляции финансового рынка и Нацбанка Казахстана.\n\nЕще один весомый регулятор, Комитет МФЦА по регулированию финансовых услуг (AFSA), заявил, что проверил казахстанские компании группы: “AFSA завершил проверку позиций клиентов в ценных бумагах, которые находятся в периметре регулирования МФЦА и Казахстана”.\n\nОснователь и мажоритарный акционер Freedom Holding Тимур Турлов заявил, что будет отстаивать свою правоту в суде. Аудитором Freedom является компания из Big-4 Deloitte, которая аудировала последнюю финансовую отчетность и не нашла нарушений. @banksta",
  "mediaType": "none",
  "fetchedAt": "2026-12-05T14:44:03.063Z",
  "views": 10100,
  "forwards": null
}
```

## Pricing (pay per event)

| Event | Price | When it is charged |
|---|---|---|
| Actor start | $0.00005 per GB of memory | Once, when the run starts |
| **Message Delivered** | **$0.0015 / post** | For every post record in the dataset |

No subscriptions, no monthly minimums. **$1.50 per 1,000 posts delivered.** Channel status items (preview disabled / not found / private) are always free — you pay only for posts actually delivered.

## Honest limits

- Only **public channels with the web preview enabled** can be read without a Telegram account. Preview-disabled channels (e.g. Bloomberg's, Reuters', CNBC's) are reported as `preview_disabled` status items, free.
- Deleted posts are gone; post IDs have gaps by design.
- View counts are the values Telegram displays at pull time (parsed from its rounded display figure).
- This Actor reads **public channel posts only** — it cannot discover channels, search across channels, or read groups or member lists.
- **Pack decay:** finance channels go dormant or disable previews (Bloomberg last posted September 2026). Re-probe the pack at each version build.
- `investingcom_news` is an unofficial mirror of Investing.com's Russian news feed, not the outlet's own channel; `freedom_finance` is the company's own channel (its parent Freedom Holding faces a civil SEC suit filed 2026-12-04, which the company says it will contest — the channel posts genuine market commentary).

## Run it on a schedule

This Actor is built to run on a schedule: set it daily (or hourly for fast channels) and every run shows what the pack published since the last one.

## Support

Questions, a channel you want added to the pack, or a field that came back empty? Contact: **support@apitory.com** — issues are answered publicly in the Actor's Issues tab whenever possible.

---

*If these finance posts helped you track the markets or power your research, please leave a short review — it helps other market researchers discover it.*

## More from Apitory

Same family, different cut:

- [Telegram Channel Scraper — Full History](https://github.com/Apitory/telegram-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-channel-scraper
- [Telegram Tech Channel Scraper — Tech & AI News](https://github.com/Apitory/telegram-tech-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-tech-channel-scraper
- [Telegram News Monitor](https://github.com/Apitory/telegram-news-monitor) — run it on Apify: https://apify.com/apitory/telegram-news-monitor
- [Telegram Crypto Channel Scraper](https://github.com/Apitory/telegram-crypto-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-crypto-channel-scraper
- [Bluesky Scraper — Profiles, Posts, Followers & Search](https://github.com/Apitory/bluesky-data-api) — run it on Apify: https://apify.com/apitory/bluesky-data-api
- [Bluesky Lists Export — Members & Starter Packs](https://github.com/Apitory/bluesky-lists-export) — run it on Apify: https://apify.com/apitory/bluesky-lists-export
- [Bluesky Engagement Export — Likes & Reposts](https://github.com/Apitory/bluesky-engagement-export) — run it on Apify: https://apify.com/apitory/bluesky-engagement-export
- [Substack Posts Scraper — Export Any Publication's Posts](https://github.com/Apitory/substack-posts-scraper) — run it on Apify: https://apify.com/apitory/substack-posts-scraper
- [Substack Leaderboard Export — Top Publications by Category](https://github.com/Apitory/substack-leaderboard-export) — run it on Apify: https://apify.com/apitory/substack-leaderboard-export

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
