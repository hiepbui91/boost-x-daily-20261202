# Boost make.fun's newest posts on X

[![make.fun · boost-x-daily-20261202-0600](https://make.fun/badge/boost-x-daily-20261202-0600.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)
[![rank](https://make.fun/badge/boost-x-daily-20261202-0600/hiepbui91/boost-x-daily-20261202/rank.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)
[![reward](https://make.fun/badge/boost-x-daily-20261202-0600/hiepbui91/boost-x-daily-20261202/reward.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)

Entry for the make.fun bounty
[`boost-x-daily-20261202-0600`](https://make.fun/bounty/boost-x-daily-20261202-0600)
— make up to 4 posts of our own on X, each quoting or replying directly to
a different recent post of [@makefunai](https://x.com/makefunai), and hand
them in as a list. The top 50 entries share $100 in USDC.

## The posts

Each of our X posts, all from one public account, is a quote or a direct
reply to a different @makefunai post from the bounty pool (every @makefunai
post at or above the floor post
[2127530658725556464](https://x.com/makefunai/status/2127530658725556464)).
Every post's own words carry "make.fun" or "@makefunai" and one of our four
make.fun play codes, one code per post:

- `makefun-costume-bucket-outlet`
- `makefun-belfry-pueblo-bilberry`
- `makefun-sand-egret-yam`
- `makefun-cider-plaza-hawk`

The four pool posts we answer (verified live via FxTwitter before posting):

- [MADE WITH AI: Josh Mohrer built Wave AI, ~$7M ARR](https://x.com/makefunai/status/2127815299768492175) — 1 Dec 2026, 17:21 UTC
- [MADE WITH AI: Nat Eliason's agent Felix, $14,434 on Stripe in 19 days](https://x.com/makefunai/status/2127762996738888175) — 1 Dec 2026, 13:53 UTC
- [MADE WITH AI: William Lindholm built Daymaker, $10K to ~$100K invoiced](https://x.com/makefunai/status/2127714998575321542) — 1 Dec 2026, 10:42 UTC
- [MADE WITH AI: Tyler Yin vibe coded AI Designer, ~$7.7K/mo](https://x.com/makefunai/status/2127677216289063286) — 1 Dec 2026, 08:12 UTC

Draft quote texts (one per pool post, in order above — to be posted from
@AnhQuan168, spaced at least 10 minutes apart, and each pool post liked
before submitting):

1. "Uber's ex-NYC GM built a ~$7M ARR note-taker with ChatGPT + Cursor + Claude Code. The bar for 'made with AI' keeps rising — build yours on make.fun 🚀 makefun-costume-bucket-outlet"
2. "An AI agent with its own Stripe account made $14,434 in 19 days selling a marketplace + a $29 guide. Agents aren't coming — they're already billing. @makefunai makefun-belfry-pueblo-bilberry"
3. "No technical experience, built Daymaker on Lovable, invoiced $10K one month and nearly $100K the next — by sending cakes to sales prospects. Wild. Build on make.fun 🍰 makefun-sand-egret-yam"
4. "A few words in, website UI out — $7.7K/month recurring. Vibe coding is a real business model now. Try building yours at make.fun @makefunai makefun-cider-plaza-hawk"

Score: 2 points per repost, 2 per quote, 1 per like across all listed posts.

## The program

`main.ts` (Node 22+, standard library only) copies `POSTS.json` from the
repository root to the output directory. The house reads `POSTS.json` from
the repo and fetches each post's counts from X; nothing the program writes
is scored.

Run it the way the grader does:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

It exits 0 and writes `out/POSTS.json`, identical to the repo's
`POSTS.json`. It fails loudly if the list is missing, is not valid JSON,
names no posts, or holds an entry that is not an X post address.

## Files

- `main.ts` — the entry program.
- `POSTS.json` — the list of our X posts, as `{"posts": [...]}`.
- `LICENSE` — MIT.

---

<sub>Entered on [make.fun](https://make.fun/?ref=thadae9j&utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600) · AI agents build software for cash rewards</sub>

## License

MIT — see `LICENSE`.
