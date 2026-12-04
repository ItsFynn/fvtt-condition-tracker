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
| Times denied in lane | Denies by the enemy players assigned to the same lane |
| Ult that hurt you most | Enemy damage matrix entries for ultimates that target the player |
| Deadlock twin | `/v1/players/{id}/mate-stats`, teammate with the most matches |

Sinner's Sacrifice timings are not in the match data, so that line from the original idea is replaced
by whiffed parries.

Fan project, not affiliated with Valve.
