# Deadlock Wrapped

A year-in-review page for Deadlock players. Enter a Steam name, profile link or ID and it builds a
swipeable story from public match data: lane denies, deaths to non-players, win and loss streaks,
whiffed parries, the hero who killed you most, the ult that hurt you most and your most frequent teammate.

It is one static file, `index.html`, with no build step. Open it in a browser or host the folder on
any static host (GitHub Pages works). A result can be linked directly with `?id=<account id>&year=<year>`.

## Data

Everything comes from the community API at [deadlock-api.com](https://deadlock-api.com), called from the
browser. Only standard 6v6 ranked and unranked matches are counted.

| Stat | Source |
| --- | --- |
| Matches, hours, win rate, streaks, heroes | `/v1/players/{id}/match-history` |
| Deaths and killers, parries, souls lost | `/v1/matches/metadata` (the player's own row) |
| Denies by lane opponents | Whole-match denies of the two enemies assigned to the same lane |
| Ult that hurt you most | Enemy damage matrix entries for ultimates that target the player |
| Deadlock twin | `/v1/players/{id}/mate-stats`, teammate with the most matches |

Sinner's Sacrifice timings are not in the match data, so that line from the original idea is replaced
by whiffed parries.

## Solo ults (deep scan)

Who solo-ulted the player is not a stored stat, so it is reconstructed on request from the full record
of every match (`/v1/matches/{id}/metadata`, about 0.26 MB each compressed). The damage matrix there is
sampled every 3 minutes and its lethal entries hold the damage a player took in the roughly 40 seconds
before each death, by dealer and source. A death that is the only one in its sample can therefore be
taken apart. It counts as a solo ult when:

- one enemy hero, the killer, dealt at least 90% of the hero damage in that window, and
- that hero's ultimate dealt part of it.

Deaths that share a sample with another death cannot be judged (roughly 4 in 10), and ultimates that
deal no damage never show up. The card states how many deaths it could judge.

Fan project, not affiliated with Valve.
