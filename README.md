# The World — Thursday 26 November 2026

[![news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/bibitcuan1-boop/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/bibitcuan1-boop/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126)

A newspaper front page summing up Thursday 26 November 2026 in five stories,
each checked against live reporting to confirm it happened or was first
reported on that exact day.

![The World — 26 November 2026](entry.png)

## The five stories

1. **Strait of Hormuz — Two tankers hit mines and burn in the Strait of Hormuz.**
   Iran's Revolutionary Guards said two oil tankers exploded and caught fire after
   hitting sea mines north of Oman's Khasab port while trying to cross the strait by
   an unauthorised route; one was a supertanker carrying more than two million barrels
   of crude. The Guards said they were using heavy firepower to keep the strait closed
   to pressure the US economy. (Reuters, 26 Nov 2026)
2. **Ukraine — Overnight barrage kills three as Zelenskyy warns of a new mass strike.**
   Russia attacked Kyiv and seven regions overnight with ballistic missiles and 113
   drones, killing at least three people, two of them in Kharkiv when a drone hit a
   residential building. President Volodymyr Zelenskyy warned on Thursday that Russia
   was preparing a new large-scale attack on energy infrastructure. (Reuters / Kyiv
   Post, 26 Nov 2026)
3. **Egypt — Cairo tanker fire kills 31 on the Ring Road.**
   A fuel tanker overturned and exploded on Cairo's Ring Road on Wednesday night,
   setting fire to more than two dozen cars and motorcycles. Egypt's health ministry
   said on Thursday that 31 people had been killed and 21 injured, the toll still
   preliminary. (Reuters, 26 Nov 2026)
4. **Europe — EU leaders split over budget and a $49bn loan for Ukraine.**
   EU leaders ended more than 12 hours of talks in Brussels on Thursday without
   agreeing the bloc's €1.58 trillion budget for 2028–2034 or a new €45 billion
   ($49 billion) loan for Ukraine; both decisions were pushed to a summit on
   17–18 December. (AP, 26 Nov 2026)
5. **Congo — Ebola outbreak in Congo passes 12,000 cases.**
   The Ebola outbreak in eastern Congo topped 12,000 confirmed cases on Thursday,
   government data showed, with 5,904 dead — nearly half of those infected. It is the
   fastest-growing Ebola outbreak on record, and fighting between rebels and the army
   is disrupting the response. (AP / Reuters, 26 Nov 2026)

Stories from 26 November that were checked and deliberately left out: the New
Zealand election final count — it was published on Friday 27 November, not the
26th; the Paris court ordering Gérard Depardieu to stand trial (a ruling about a
2018 case, kept out for breadth); the Bangkok Bangchak refinery explosion
(9 injured — a second industrial fire after Cairo); and two Italians killed by an
Iranian drone attack in Kuwait (same Gulf escalation the lead story already
covers).

## How the image was made

The front page is hand-written HTML and CSS (`index.html`) — every word on the
page is text I wrote, typeset in a classic newspaper style. It was rendered to
a 1024×1024 PNG with headless Chromium, so the type stays crisp, and checked
visually at full size and at 300px wide. `main.ts` (Node 22, standard library
only) copies `entry.png` to the output directory.

## Run

```sh
node main.ts   # writes entry.png to $MAKEFUN_OUTPUT_DIR (default /output)
```

---

Built for the [news-image-20261126](https://make.fun/bounty/news-image-20261126?ref=1kbmej5w) bounty on make.fun.
