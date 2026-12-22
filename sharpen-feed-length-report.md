# Sharpen Feed: length, puzzled vs skipped

Data: Mixpanel prod project 3465776, 20 to 21 Dec 2026 (the Feed tab's first two days).
Sample: 15 users, 54 tab opens, 411 cards shown. Treat everything as directional.

Note: there is no fixed "feed length" setting in the app (`SharpenConfig` has only enabled, default difficulty, difficulty toggle, allowed games). "Length" here means how many cards a person goes through per visit.

## Headline

People skip far more than they puzzle. Of 411 cards shown, 39 were solved (9.5%) and 364 were left unsolved (88.6%). The other 8 were the card on screen when the data was cut.

The feed is used as a scroll, not a puzzle set. The median skipped card gets 2 seconds of attention. A solved card takes a median of 34 seconds.

## Visit length

| Measure | Value |
|---|---|
| Sessions ended | 42 (of 54 tab opens; the rest had no end event) |
| Median cards seen per visit | 1 |
| Average cards seen per visit | 6.0 |
| Visits that saw exactly 1 card | 26 of 42 (62%) |
| Median visit duration | 9.5 s |
| Average visit duration | 64 s |

The distribution is two groups: a big group that glances at one card and leaves, and a small group that goes deep (sessions of 16, 18, 20, 37 and 42 cards).

By visit length:

| Cards in visit | Cards seen | Solved | Solve rate |
|---|---|---|---|
| 1 | 26 | 0 | 0% |
| 2 to 5 | 25 | 6 | 24% |
| 11 or more | 200 | 17 | 8.5% |

Short browsing visits solve the most. Long visits are mostly swiping: 184 skips against 17 solves. (Solved counts here come from session-end events, so they are lower than the 39 total.)

By user: 8 of 15 users saw 16 or more cards in the window. Heavy users produce most of the volume, so card-level numbers mostly describe them.

## Where people drop within a visit

| Card position | Shown | Solved | Skipped |
|---|---|---|---|
| 1st | 76 | 9 | 64 |
| 2nd | 52 | 6 | 45 |
| 3rd | 27 | 4 | 23 |
| 4th | 21 | 3 | 16 |
| 5th | 28 | 4 | 24 |
| 6th | 26 | 3 | 23 |
| 7th and later | 181 | 10 | 169 |

The first card is solved 12% of the time, later cards 5 to 15%. So there is no strong fatigue curve. Roughly 1 in 3 visits ends on the first card, and the rest keep swiping.

## Difficulty

| Difficulty | Shown | Solved | Solve rate |
|---|---|---|---|
| Low | 133 | 12 | 9.0% |
| Medium | 259 | 27 | 10.4% |
| High | 19 | 0 | 0% |

Easy is not solved more than Medium, so skipping is not about being too hard. Difficulty was changed 18 times in 30 days, and hints were used twice.

## Games

Best solve rates (small numbers): Arrows 5 of 13 (38%), Math Pairs 5 of 14 (36%), Binairo 4 of 15 (27%), Mini Sudoku 4 of 21 (19%).

Never solved despite being shown: Minesweeper (28), Tango (19), Word Search (16), Nonogram (16), Number Alchemy (7).

Odd one: Bounded was shown 61 times, about 3 to 4 times any other game, and solved once. It looks over-represented in the draw and is probably dragging the solve rate down. Worth checking the card picker.

## What this suggests

1. The pain is not feed length, it is that the first card does not hook. Test a shorter, easier opener (Math Pairs, Arrows, Binairo) before anything else.
2. Check why Bounded appears so often.
3. Consider dropping or demoting games with zero solves (Minesweeper, Tango, Word Search, Nonogram) from `allowed_games` until they are tuned for a one-card-at-a-time feed.
4. Wait for about a week of data before changing anything. Today's counts are one or two users per game.
5. To measure "length" properly, add a `feed_length` or card-cap property if you plan to test a fixed number of cards. Nothing tracks that today.

## Caveats

- Two days, 15 users, mostly a few heavy ones.
- "Skipped" means a card was left unsolved, so a swipe-away after 0 seconds counts the same as giving up after a minute. The dwell time (median 2 s, 75th percentile 12 s) separates them.
- 12 of 54 tab opens have no session-end event, so session figures slightly undercount.
