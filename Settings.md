The settings architecture is the same used by [pydfs-lineup-generator](https://github.com/DimaKudosh/pydfs-lineup-optimizer).

# BaseSettings 

The BaseSettings class defines the following properties. The labels and types may change, though, as I figure out the best way to port this to my project.

```
site = None  # type: str
sport = None  # type: str
budget = 0  # type: Optional[float]
positions = []  # type: List[LineupPosition]
max_from_one_team = None  # type: Optional[int]
min_teams = None  # type: Optional[int]
min_games = None  # type: Optional[int]
total_teams_exclude_positions = []  # type: List[str]
lineup_printer = LineupPrinter  # type: Type[BaseLineupPrinter]
extra_rules = []  # type: List[Type['OptimizerRule']]
csv_importer = None  # type: Type['CSVImporter']
csv_exporter = CSVLineupExporter  # type: Type[LineupExporter]
```

There is also one class method that counts the total number of players in a lineup
```
def get_total_players(cls) -> int:
    return len(cls.positions)
```

# Sites Registry

```
class SitesRegistry:
    SETTINGS_MAPPING = defaultdict(
        dict
    )  # type: DefaultDict[str, Dict[str, Type[BaseSettings]]]

    @classmethod
    def register_settings(cls, settings_cls: Type[BaseSettings]) -> Type[BaseSettings]:
        cls.SETTINGS_MAPPING[settings_cls.site][settings_cls.sport] = settings_cls
        return settings_cls

    @classmethod
    def get_settings(cls, site: str, sport: str) -> Type[BaseSettings]:
        try:
            return cls.SETTINGS_MAPPING[site][sport]
        except KeyError:
            raise NotImplementedError
```

This is a decorator that populates your site-specific settings with the correct sport. It seems pretty complicated for such a simple task, but there is likely a reason for it that I don't understand because I am only concerned about a single site and sport.

# Site-specific Settings

There is a directory for sites. Then each site has its own subdirectory (right now, I am only targeting DraftKings, so that is the only subdirectory). Then within each site's subdirectory, there are subdirectories for the game style. For DraftKings, there will be support for Classic, Captain Mode, and Tiers. So, for example, the settings code for Classic looks like this:

```
class DraftKingsClassicSettings(BaseSettings):
    site = Site.DRAFTKINGS
    budget = 50000
    csv_importer = None #DraftKingsCSVImporter


@SitesRegistry.register_settings
class DraftKingsFootballSettings(DraftKingsSettings):
    sport = Sport.FOOTBALL
    min_games = 2
    positions = [
        LineupPosition('QB', ('QB',)),
        LineupPosition('RB', ('RB',)),
        LineupPosition('RB', ('RB',)),
        LineupPosition('WR', ('WR',)),
        LineupPosition('WR', ('WR',)),
        LineupPosition('WR', ('WR',)),
        LineupPosition('TE', ('TE',)),
        LineupPosition('FLEX', ('WR', 'RB', 'TE')),
        LineupPosition('DST', ('DST',))
    ]
```

The first class is for all DraftKings classic contests. The second class is specific to DraftKings classic football contests.

TODO: add more here

# CSVImporter

Note that the CSVImporter is commented out. The import process needs to be rethought a bit. There are two csv files that you can get DraftKings -- DKSalaries.csv and DKEntries.csv. You may want to parse both of these files, but not to load players and optimize directly.

## DKSalaries.csv

The first csv file is a salary list (add link here to DKSalaries.csv in docs/) that has a player's fantasy points per game. You would never use this file directly to optimize your lineups because it does not contain a projection of what the player is going to score. You might use it for research -- what would happen if I just optimized on fantasy points per game -- but that is a marginal use case. The main uses for this file are draftkings IDs (if you want to generate a csv file to upload to DK), DraftKings salaries (if your projections are for season-long and don't already include salaries), or matchup data for filtering games that are not on the slate or for late swap. All that being said, we are unlikely to build lineups by loading a DK-supplied CSV salaries file and optimizing on past fantasy points per game.

## DKContests.csv

The second DK-supplied csv file (add link here to DKEntries.csv in docs/) is more useful. You get it by going to [Edit Entries](https://www.draftkings.com/entry/upload) and downloading entries. It is a hybrid contests and salaries file, so I'll discuss the structure and use of each separately.

### Contests (columns 1-13 of DKEntries.csv)

This part of the file looks like the text below. The header row has four fields for details about the contest (Entry ID, Name, Contest ID, Entry Fee) and nine fields for your player slots. Keep in mind there is a specific field for FLEX, so if you want to analyze ownership from this file, you will have to make sure to count your player used in FLEX as well.

```
Entry ID,Contest Name,Contest ID,Entry Fee,QB,RB,RB,WR,WR,WR,TE,FLEX,DST
2302161049,LOL 2020 by abitbedlam #7,94845901,$0,Drew Brees (15642193),Aaron Jones (15642250),Alvin Kamara (15642244),A.J. Green (15642542),Diontae Johnson (15642546),Tyler Lockett (15642470),Hunter Henry (15642764),Mike Davis (15642256),WAS Football Team (15642951)
```

### Salaries (columns 15-23 of DKEntries.csv, starting on row 8)

This part of the file looks like the text below, it should be the same as DKSalaries.csv. Rows 1-7 contain instructions that you don't want to parse. Row 8 has the headers (Position, Name + ID, Name, ID, Roster Position, Salary, Game Info, TeamAbbrev, AvgPointsPerGame). Rows 9-end contain the players. If you are going to be writing a CSV file to upload to DraftKings, you need to use the value from the Name+ID column or the ID column (you can't just use the player's name).

```
Name + ID,Name,ID,Roster Position,Salary,Game Info,TeamAbbrev,AvgPointsPerGame
Christian McCaffrey (15642242),Christian McCaffrey,15642242,RB/FLEX,8300,CAR@NO 10/25/2020 01:00PM ET,CAR,26.65
DeAndre Hopkins (15642450),DeAndre Hopkins,15642450,WR/FLEX,8200,SEA@ARI 10/25/2020 08:20PM ET,ARI,21.35
```

So, the concept of a CSVImporter needs to be split out into a couple of things:

(1) We need to be able to load projections from various sources into the optimizer.

(2) We may need to add DK playerIDs, salaries, and matchup data to our projections or we may modify the DK-supplied file and replace fppg with our own projections.

(3) We may need to parse DKContests.csv to analyze our current entries / contests or we might get the same information from DKSalaries.csv from this file.