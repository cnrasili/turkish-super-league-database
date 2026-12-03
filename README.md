# Turkish Süper Lig Database

A relational database for the clubs, players, matches and match events of the 2025-2026 Turkish Süper Lig season, built from the submitted proposal and EER diagram. Everything runs in Microsoft SQL Server through SQL scripts; there is no user interface.

## Model

Eighteen relations, mapped from the EER diagram:

| Area | Relations |
|---|---|
| People | `person` with its disjoint subclasses `player`, `coach`, `referee` |
| Clubs | `club`, `club_colour`, `stadium` |
| Season | `season`, `season_club` |
| Engagements | `contract`, `coaching` |
| Matches | `match`, `appearance` |
| Events | `match_event` with its disjoint subtypes `goal`, `card`, `substitution`, plus `event_player` |

`match_event` is a weak entity identified by `match_id` and `event_no`. A match stores only its season, home club, away club, referee and week; the score is derived from the goal events rather than stored. Integrity is enforced with 22 foreign keys, 8 check constraints, 10 triggers and the `dbo.assert_match_event_subtypes_complete` procedure.

## Reports

Four views answer the questions in the proposal:

| View | Output |
|---|---|
| `vw_league_table` | League table, 3/1/0, ties broken by head-to-head results per TFF Futbol Müsabaka Talimatı art. 9 |
| `vw_top_scorers` | Goals per player, excluding own goals |
| `vw_cards_by_club` | Yellow and red cards per club |
| `vw_player_club_history` | Clubs a player has been contracted to |

## Loaded Data

| | |
|---|---:|
| Clubs / stadiums | 18 / 17 |
| People (players / coaches / referees) | 681 (617 / 35 / 29) |
| Contracts / coaching periods | 608 / 42 |
| Matches | 306 |
| Appearances | 9,434 |
| Match events | 4,942 |
| Goals / cards / substitutions | 812 / 1,428 / 2,702 |

## Setup

The ten scripts in `sql/` are load stages, not one file per table: the schema in `01-schema.sql` creates all 18 tables, and the later scripts fill them. They must be run one after another in file-name order, because each depends on the rows the previous ones inserted.

**In SQL Server Management Studio.** Open `sql/01-schema.sql`, press F5, then do the same for `02` through `10`. Nothing has to be prepared first: `01-schema.sql` creates the database `TurkishSuperLeague2526` if it does not exist, and every script starts with `USE TurkishSuperLeague2526`, so the database selected in the toolbar does not matter. The ten files may all be open at once, but they have to be executed in order; running them at the same time, or out of order, does not work.

To load into a differently named database, change the name in the `CREATE DATABASE` line of `01-schema.sql` and in the `USE` line at the top of each script.

| File | Loads |
|---|---|
| `01-schema.sql` | The 18 tables, their keys and check constraints |
| `02-integrity.sql` | 10 triggers and the subtype assertion procedure |
| `03-reference-data.sql` | Season, 18 clubs, club colours and stadiums |
| `04-players.sql` | 617 player profiles and 608 contracts |
| `05-staff.sql` | 35 coaches, 42 coaching periods, 29 referees |
| `06-matches.sql` | The 306 fixtures |
| `07-appearances.sql` | The 9,434 lineup entries |
| `08-goals-cards.sql` | 812 goals and 1,428 cards |
| `09-substitutions.sql` | 2,702 substitutions |
| `10-reports.sql` | The four report views |

Every data script checks its prerequisites and raises an error rather than loading out of sequence, so a mistake stops the load instead of producing partial data. A script that has already run refuses to run a second time, so the load cannot be duplicated by accident.

**Checking the load.** After `10-reports.sql`, this returns no error and the counts below:

```sql
EXEC dbo.assert_match_event_subtypes_complete;

SELECT (SELECT COUNT(*) FROM dbo.[match])        AS matches,       -- 306
       (SELECT COUNT(*) FROM dbo.match_event)    AS match_events,  -- 4942
       (SELECT COUNT(*) FROM dbo.goal)           AS goals,         -- 812
       (SELECT COUNT(*) FROM dbo.card)           AS cards,         -- 1428
       (SELECT COUNT(*) FROM dbo.substitution)   AS substitutions, -- 2702
       (SELECT COUNT(*) FROM dbo.appearance)     AS appearances;   -- 9434

SELECT * FROM dbo.vw_league_table ORDER BY league_position;
SELECT TOP 10 * FROM dbo.vw_top_scorers ORDER BY goals DESC, player_name;
SELECT * FROM dbo.vw_cards_by_club ORDER BY club_name, colour;
SELECT TOP 10 * FROM dbo.vw_player_club_history ORDER BY player_name;
```

**Seeing a trigger reject bad data.** The statement below tries to record a goal for a player who is not in that match's lineup. It must fail with `An event participant must appear in the same match lineup.` and leave the database unchanged.

```sql
BEGIN TRANSACTION;
INSERT INTO dbo.match_event (match_id, event_no, minute) VALUES (1, 999, 10);
INSERT INTO dbo.event_player (match_id, event_no, player_id, [role]) VALUES (1, 999, 1, 'scorer_home');
ROLLBACK TRANSACTION;
```

Base tables have no guaranteed row order, so use `ORDER BY` in queries.

## Validation

The full set was executed against SQL Server 2022 and the result checked against TFF records:

- Every match event has exactly one goal, card or substitution subtype.
- All 306 computed scores match the linked TFF match-detail pages.
- Per-match, per-club yellow and red card counts match TFF for all 306 fixtures.
- Each of the 2,702 non-starter appearances pairs with exactly one substitution.
- Every goal and substitution participant appears in that match's lineup. Card participants are exempt: TFF records 17 cards shown to substitutes who never entered the field.
- 250 substitutions are flagged as injury-related, audited in both directions against match reports.

Against the proposal's Table 1, all 18 relations, their primary keys and their foreign keys match, with one deliberate difference: the home and away sides of `match` reference `season_club (season_id, club_id)` instead of `season` and `club` separately, which enforces declaratively that both clubs take part in that season.

## Sources

TFF is the primary source for seasons, clubs, fixtures, results, match sheets and competition rules. Transfermarkt and match reports from club sites and sports media supply what TFF does not publish, above all the cause of a substitution. The owner's squad screenshots were used for roster selection and positions.

Each script header carries the source links for the fixtures it covers. The per-script provenance notes and the injury-cause audit table are kept locally and excluded from version control.

## Layout

- `sql/`: ten numbered scripts, from schema to report views
- `230303012_ASILIOGLU_EER.pdf`: the EER diagram the schema was mapped from (submission package)
- `230303012_ASILIOGLU.pdf`: the project report (submission package)

Working notes kept during research are excluded from version control and are not part of the submission.
