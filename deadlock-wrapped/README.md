# Deadlock Wrapped

A year-in-review page for Deadlock players. Enter a Steam name, profile link or ID and it builds a
swipeable story from public match data: lane denies, deaths to non-players, win and loss streaks,
whiffed parries, the hero who killed you most, the ult that hurt you most, your most frequent teammate and
your Deadlock twin, the player most similar to you.

It is one static file, `index.html`, with no build step. Open it in a browser or host the folder on
any static host (GitHub Pages works). A result can be linked directly with `?id=<account id>&year=<year>`.

## Hosting

The page needs no server, build or API key: each visitor's browser calls the stats API directly, so any
free static host works. With GitHub Pages: create a public repository, upload `index.html`, then turn on
Pages under Settings, Pages, "Deploy from a branch". The site appears at
`https://<user>.github.io/<repository>/`.

## Finding a player

The search box accepts a Steam display name, a custom URL name (the part after `steamcommunity.com/id/`),
a profile link, a SteamID64 or an account ID. Display names go through `/v1/players/steam-search`.
Custom URL names are matched against stored profile URLs through `/v1/sql`, which is slow, limited to two
requests a minute per visitor and marked as deprecated by the API, so that part is best effort.

## Data

Everything comes from the community API at [deadlock-api.com](https://deadlock-api.com), called from the
browser. Only standard 6v6 ranked and unranked matches are counted.

| Stat | Source |
| --- | --- |
| Matches, hours, win rate, streaks, heroes, busiest day, longest sitting, favourite hour, longest match | `/v1/players/{id}/match-history` |
| Deaths and killers, time spent dead, fastest death, parries, accuracy, headshots, souls, go-to item, rank badges | `/v1/matches/metadata` (the player's own row) |
| Denies by lane opponents | Whole-match denies of the two enemies assigned to the same lane |
| Ult that hurt you most, your deadliest ability | Damage matrix entries to and from the player |
| Hero you killed most, hardest and easiest matchup, best ally hero | Death details and hero line-ups of every match |
| Most frequent teammate, most-met opponent | `/v1/players/{id}/mate-stats`, `/v1/players/{id}/enemy-stats` |
| Who solo-ulted you most | Full match records, see below |
| Deadlock twin | Similarity search, see below |

Sinner's Sacrifice timings are not in the match data, so that line from the original idea is replaced
by whiffed parries.

## Deadlock twin

The twin is the most similar player that can be found with a handful of requests:

1. Take the 600 players closest in number of matches on the same main hero
   (`/v1/analytics/scoreboards/players`, sorted by matches above and below the player's own count).
2. Fetch every hero they played that year (`/v1/players/hero-stats`) and score each one from 0 to 1:
   50% hero mix (the share of matches spent on the same heroes in the same proportions), 20% win rates on
   shared heroes, 15% kills, deaths and assists per match, 15% number of matches.
3. Look up country (Steam profile) and server region for the 40 best. Someone from another country, or
   another server region when a country is unknown, is preferred if they score within 5 points of the best.

It is the closest of that pool, not of every Deadlock player.

## Solo ults (deep scan)

Who solo-ulted the player is not a stored stat, so it is reconstructed from the full record
of every match (`/v1/matches/{id}/metadata`, about 0.26 MB each compressed). The damage matrix there is
sampled every 3 minutes and its lethal entries hold the damage a player took in the roughly 40 seconds
before each death, by dealer and source. A death that is the only one in its sample can therefore be
taken apart. It counts as a solo ult when:

- one enemy hero, the killer, dealt at least 90% of the hero damage in that window, and
- that hero's ultimate dealt part of it.

Deaths that share a sample with another death cannot be judged (roughly 4 in 10), and ultimates that
deal no damage never show up. The card states how many deaths it could judge.

The scan starts by itself as soon as the story is on screen and runs in the background: the card shows
its progress, and the result is added to the summary and the share image when it lands. It takes a few
seconds for a handful of matches and about a minute and a half for 600. It can be stopped from the card,
and it waits for a tap when the browser asks for reduced data use.

Fan project, not affiliated with Valve.
