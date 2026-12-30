# Football Knowledge Graph

**~30K nodes. ~59K edges. 90 years of FIFA World Cup history -- tournaments, teams, players, goals, bookings, substitutions, penalty kicks, stadiums, managers and referees.**

> Part of the **Samyama** ecosystem — loaded into and queried via the graph engine at [samyama-ai/samyama-graph](https://github.com/samyama-ai/samyama-graph).
> This repo holds the loader and source-data specifics for the KG.

<a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache_2.0-blue" alt="License"></a>
<a href="https://huggingface.co/datasets/VaidhyaMegha/football-kg"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20dataset-VaidhyaMegha%2Ffootball--kg-yellow" alt="HuggingFace dataset"></a>

**The built graph is published as a dataset** -- you do not have to run the ETL to get it:
**[huggingface.co/datasets/VaidhyaMegha/football-kg](https://huggingface.co/datasets/VaidhyaMegha/football-kg)**
(`v1.0`, PDDL). It ships the node and edge CSVs plus `football.sgsnap`. This repository holds
the **code**; that dataset holds the **data**; the snapshot is the **graph**.

```python
from datasets import load_dataset
players = load_dataset("VaidhyaMegha/football-kg", "player", revision="v1.0")
```

> That release is a **subset** of the schema below -- 16,150 nodes and 12,384 edges across
> 8 node labels and 8 edge types, without Referee, Booking, Substitution, PenaltyKick or the
> `PLAYED_FOR` squad edges. See the dataset card's Limitations section.

---

We loaded tournaments, teams, players and goals from DataHub's World Cup datasets, then asked:

> *"Who has scored the most World Cup goals of all time?"*

```cypher
MATCH (g:Goal)-[:SCORED_BY]->(p:Player)
WHERE g.own_goal = false
WITH p, count(g) AS goals
WHERE goals >= 14
RETURN CASE WHEN p.given_name = 'not applicable' THEN p.family_name
            ELSE p.given_name + ' ' + p.family_name END AS player,
       goals
ORDER BY goals DESC, player
```

| player | goals |
|---|---|
| **Marta** | **17** |
| Miroslav Klose | 16 |
| Ronaldo | 15 |
| Abby Wambach | 14 |
| Birgit Prinz | 14 |
| Gerd Müller | 14 |

The published graph holds the men's and the women's World Cups, so Marta leads.
Players carry `given_name` and `family_name`; a player known by one name has
`given_name` set to `not applicable`.

**Flat stat tables give you a leaderboard. A graph gives you connections** -- champion succession, manager lineages, goal-scoring paths across 90 years of World Cup history. Powered by [Samyama Graph](https://github.com/samyama-ai/samyama-graph).

---

## Documentation

New here? Start with the guides:

| Guide | What it covers |
|-------|----------------|
| **[GETTING_STARTED.md](GETTING_STARTED.md)** | prerequisites (Python ≥ 3.10) · install · run the engine (Docker) · load the graph · first query |
| **[docs/QUERYING.md](docs/QUERYING.md)** | ask questions via **MCP (Claude)**, the **HTTP API**, or the **Samyama CLI** |
| [docs/100-queries.md](docs/100-queries.md) | 100 example Cypher queries |

---

## Schema

<!-- schema:begin -->
<!-- samyama schema football.sgsnap | Samyama Graph v1.20.0 | sha256 090ebc8ec6232ceaee18834527b80b46c9e1a260601d1ff034dbd2130d1b519c | 2026-12-24 -->
```mermaid
graph LR
    Country["Country<br/>31"]
    Goal["Goal<br/>3637"]
    Manager["Manager<br/>475"]
    Match["Match<br/>1248"]
    Player["Player<br/>10401"]
    Stadium["Stadium<br/>240"]
    Team["Team<br/>88"]
    Tournament["Tournament<br/>30"]
    Goal -->|"SCORED_BY (3637)"| Player
    Goal -->|"SCORED_IN (3637)"| Match
    Match -->|"AWAY_TEAM (1248)"| Team
    Match -->|"HOME_TEAM (1248)"| Team
    Match -->|"IN_TOURNAMENT (1248)"| Tournament
    Match -->|"PLAYED_AT (1248)"| Stadium
    Team -->|"FROM (88)"| Country
    Tournament -->|"HOSTED_BY (30)"| Country
```
<!-- schema:end -->

**12 node labels** -- Player (10,401), Manager (475), Referee (493), Goal (3,637), Booking (3,178), Substitution (10,222), PenaltyKick (396), Stadium (240), Team (88), Match (1,248), Country (110), Tournament (30)

**19 edge types** -- IN_TOURNAMENT, HOME_TEAM, AWAY_TEAM, PLAYED_AT, HOSTED_BY, WON_BY, FINISHED, IN_GROUP, PLAYED_FOR, SCORED_IN, SCORED_BY, FOR_TEAM, IN_MATCH, BOOKED, INVOLVES, TAKEN_BY, FROM

| Node label | Key properties |
|------------|----------------|
| Player | player_id, name, family_name, given_name, birth_date, female, position, count_tournaments |
| Manager | manager_id, name, family_name, given_name, female, country |
| Referee | referee_id, name, family_name, given_name, female, country, confederation |
| Goal | goal_id, minute, minute_stoppage, own_goal, penalty, period |
| Booking | booking_id, minute, period, yellow_card, red_card, second_yellow_card, sending_off |
| Substitution | substitution_id, minute, period, going_off, coming_on |
| PenaltyKick | penalty_kick_id, converted |
| Stadium | stadium_id, name, city, country, capacity |
| Team | team_id, name, code, confederation, confederation_code, region, mens_team, womens_team |
| Match | match_id, name, date, time, stage, group_name, home_score, away_score, result, extra_time, penalty_shootout |
| Country | name |
| Tournament | tournament_id, name, year, start_date, end_date, host_country, winner, host_won, count_teams |

`PLAYED_FOR` carries per-tournament context (`tournament_id`, `position`, `shirt_number`) since a player's squad role can change across World Cups. `FINISHED` and `IN_GROUP` carry standings data (`position`, `points`, `wins`, etc.) on the edge itself, same pattern as cricket-kg's `WON` edge.

**Data source** -- [DataHub World Cup Datasets](https://datahub.io/collections/football) (PDDL): `tournaments.csv`, `teams.csv`, `stadiums.csv`, `matches.csv`, `players.csv`, `squads.csv`, `goals.csv`, `managers.csv`, and optionally `referees.csv`, `bookings.csv`, `substitutions.csv`, `penalty_kicks.csv`, `tournament_standings.csv`, `group_standings.csv`

## Quick Start

**Full walkthrough → [GETTING_STARTED.md](GETTING_STARTED.md)** (prerequisites, Docker, loading, querying).

Fastest path — run the engine and import the published snapshot into the `football` tenant
(needs **Python ≥ 3.10** for the tooling and **Docker** for the engine):

```bash
pip install -r requirements.txt
docker run --rm -p 8080:8080 -p 6379:6379 public.ecr.aws/f9f6l5u4/samyama-graph:1.1.0

curl -LO https://github.com/samyama-ai/samyama-graph/releases/download/kg-snapshots-v8/football.sgsnap  # ~0.4 MB
curl -X POST http://localhost:8080/api/tenants -H 'Content-Type: application/json' -d '{"id":"football","name":"Football KG"}'
curl -X POST http://localhost:8080/api/tenants/football/snapshot/import -F "file=@football.sgsnap"
```

Prefer to build from the DataHub CSVs instead of the snapshot? See
[GETTING_STARTED.md](GETTING_STARTED.md) §4B. To query it (Claude / HTTP / CLI), see
[docs/QUERYING.md](docs/QUERYING.md).

## Example Queries

Each was run on Samyama Graph v1.20.0 against the published `football.sgsnap`
(`kg-snapshots-v8`, the file the Quick Start imports: 16,150 nodes, 12,384
edges). Ties are kept with a threshold rather than cut by `LIMIT`, and every
`ORDER BY` ends on a name.

**Which teams have won the most World Cups (men's and women's)?** The published
snapshot has no `WON_BY` edge, so this reads the tournament's `winner`.
Germany and West Germany are separate, as in the source data.

```cypher
MATCH (t:Tournament)
WITH t.winner AS winner, count(t) AS titles
WHERE titles >= 3
RETURN winner, titles
ORDER BY titles DESC, winner
```

| winner | titles |
|---|---|
| Brazil | 5 |
| Italy | 4 |
| United States | 4 |
| Argentina | 3 |
| Germany | 3 |
| West Germany | 3 |

**Which stadiums have hosted the most World Cup matches?**

```cypher
MATCH (m:Match)-[:PLAYED_AT]->(s:Stadium)
WITH s, count(m) AS matches
WHERE matches >= 14
RETURN s.name AS stadium, s.city AS city, matches
ORDER BY matches DESC, stadium
```

| stadium | city | matches |
|---|---|---|
| Estadio Azteca | Mexico City | 19 |
| Parc des Princes | Paris | 16 |
| Estádio do Maracanã | Rio de Janeiro | 15 |
| Estadio Jalisco | Guadalajara | 14 |
| Waldstadion | Frankfurt | 14 |

**Which World Cups had the most goals?** Two hops: goal → match → tournament.
Own goals are included.

```cypher
MATCH (g:Goal)-[:SCORED_IN]->(:Match)-[:IN_TOURNAMENT]->(t:Tournament)
WITH t, count(g) AS goals
WHERE goals >= 161
RETURN t.name AS tournament, goals
ORDER BY goals DESC, tournament
```

| tournament | goals |
|---|---|
| 2022 FIFA Men's World Cup | 172 |
| 1998 FIFA Men's World Cup | 171 |
| 2014 FIFA Men's World Cup | 171 |
| 2018 FIFA Men's World Cup | 169 |
| 2002 FIFA Men's World Cup | 161 |

**Which countries have hosted more than one World Cup?**

```cypher
MATCH (t:Tournament)-[:HOSTED_BY]->(c:Country)
WITH c, count(t) AS tournaments
WHERE tournaments >= 2
RETURN c.name AS host, tournaments
ORDER BY tournaments DESC, host
```

| host | tournaments |
|---|---|
| France | 3 |
| United States | 3 |
| Brazil | 2 |
| China | 2 |
| Germany | 2 |
| Italy | 2 |
| Mexico | 2 |
| Sweden | 2 |

See the full **[100-query showcase](docs/100-queries.md)** -- from single-table aggregations to network intelligence that SQL cannot express.

## MCP Server

```bash
python -m mcp_server.server --max-tournaments 5                          # embedded, quick test
python -m mcp_server.server --url http://localhost:8080 --graph football # against a running Samyama server
python -m mcp_server.server --list-tools                                 # see all auto-generated + custom tools
```

Register it with Claude and ask questions in natural language — see **[docs/QUERYING.md](docs/QUERYING.md)**.

## Links

| | |
|---|---|
| **Published dataset** | **[huggingface.co/datasets/VaidhyaMegha/football-kg](https://huggingface.co/datasets/VaidhyaMegha/football-kg)** |
| Samyama Graph | [github.com/samyama-ai/samyama-graph](https://github.com/samyama-ai/samyama-graph) |
| The Book | [samyama-ai.github.io/samyama-graph-book](https://samyama-ai.github.io/samyama-graph-book/) |
| DataHub World Cup Datasets | [datahub.io/collections/football](https://datahub.io/collections/football) |
| Contact | [samyama.dev/contact](https://samyama.dev/contact) |

## Provenance

- **Upstream source:** the CSVs the loader reads (`etl/loader.py`) are the tables of
  **[The Fjelstul World Cup Database](https://github.com/jfjelstul/worldcup)** by Joshua C.
  Fjelstul, as republished by DataHub at
  [datahub.io/football/worldcup](https://datahub.io/football/worldcup). The file names
  (`tournaments.csv`, `squads.csv`, `bookings.csv`, `penalty_kicks.csv`,
  `tournament_standings.csv`, ...), the `not applicable` placeholder and the counts all match
  that database: 30 tournaments (22 men's, 1930–2022; 8 women's, 1991–2019), 1,248 matches and
  3,637 goals, as DataHub's
  [World Cup database page](https://datahub.io/commons/world-cup-database) describes it and as
  the Schema section above counts it.
- **What was taken:** the eight required and up to six optional tables listed under
  *Data source* above, loaded as-is into 12 node labels and 19 edge types.
- **Version and date:** not recorded in this repository. The upstream database's own
  citation is "The Fjelstul World Cup Database v.1.2.0", July 19, 2023, and DataHub notes it
  does not yet cover the 2023 women's or 2026 men's tournaments, which agrees with the 30
  tournaments here.
- **Derived from it:** the snapshot `football.sgsnap` (release `kg-snapshots-v8`, 16,150 nodes,
  12,384 edges) and the [published dataset](https://huggingface.co/datasets/VaidhyaMegha/football-kg)
  (`v1.0`), both a subset of the schema.

## Licence analysis

| Part | Licence | Redistribution | Commercial use | Attribution | Share-alike |
|---|---|---|---|---|---|
| Code in this repository | Apache-2.0 ([`LICENSE`](LICENSE)) | allowed | allowed | keep the licence and notices | no |
| Upstream data, as stated by its publishers on 2026-12-29 | **CC BY-SA 4.0** ([Fjelstul repository](https://github.com/jfjelstul/worldcup); [DataHub](https://datahub.io/football/worldcup); [licence text](https://creativecommons.org/licenses/by-sa/4.0/)) | allowed | allowed | required: credit Joshua C. Fjelstul, Ph.D., "© 2023 Joshua C. Fjelstul, Ph.D.", link the licence and the repository, and say what was changed | yes: adaptations must be shared under CC BY-SA 4.0 |

**This disagrees with what the repository said before.** The loader's docstring, this README
and the published dataset's card all name the data licence as **PDDL**, citing
[datahub.io/collections/football](https://datahub.io/collections/football). That collection
page, read on 2026-12-29, states no licence for its World Cup entries, and the DataHub pages
that carry these files state CC BY-SA 4.0, taken from the Fjelstul database. No PDDL statement
for these files was found. If CC BY-SA 4.0 is right, the snapshot and the published dataset are
adaptations, and would need the attribution above and to be shared under CC BY-SA 4.0 rather
than PDDL. That is for the repository owner to confirm before the dataset is redistributed
further.

## License

Apache 2.0 covers the **code** in this repository. The **data** is a separate matter: it comes
from the DataHub World Cup Datasets under **PDDL** (Open Data Commons Public Domain Dedication
and License), and PDDL -- not Apache 2.0 -- is what governs the
[published dataset](https://huggingface.co/datasets/VaidhyaMegha/football-kg) and any
redistribution of it. *See the Licence analysis above: the upstream pages checked on
2026-12-29 state CC BY-SA 4.0 for these files, not PDDL.*
