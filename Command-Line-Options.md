# Command Line Options

TD functionality is broken up into "sub-commands". For instance, when we refer to the `run` command, we mean `trade.py run …`.

If you run `trade.py` without any commands, or ask for top-level help, it will give you a list of the sub-commands available. You can find out more details about a specific command, such as `local`, by typing:

    trade.py local --help

Each command has a number of optional and/or required arguments that can be specified.

Optional arguments are denoted by a keyword that starts with one or two dashes (`--from`, `-S`). The long form is clearer; the short form is quicker to type. Some short options are "stackable" count-style switches, for example `-vvv`, `-www`, and `-qq`.

Other options are "parameters" which take a value, for example `--from Sol` states the starting location for a command. You can usually write these as `--param value` or `--param=value`.

TD also accepts unambiguous abbreviations for commands and many long options, but the full option name is safer for documentation and scripts.

In the list below, you'll see `--detail` and `-v` listed together. This indicates that `-v` is the short form for `--detail`.

## Filing under D for Default

You can store preferred/default arguments/options in text files called "fromfiles". Each command automatically looks for a file called `.tdrc_<command>`; for example, the `run` command looks for `.tdrc_run`. TD checks the current directory first and then your home directory.

You can also provide your own fromfile explicitly by prefixing the filename with `+`.

## Basic Usage:

    trade.py command arguments

### Common Options:

These can be used with all TD commands.

     --help
     -h
       Show help for the selected command.

     --detail
     -v
       Increases the amount of detail shown in the output.
       Each use increases the detail level, e.g. `-vvv`.

     --quiet
     -q
       Reduces the amount of output shown.
       Each use increases the quiet level, e.g. `-qq`.
       NOTE: `--detail` and `--quiet` are mutually exclusive.

     --debug
     -w
       Gives additional diagnostic output while TD is running.
       Each use increases the debug level, e.g. `-www`.

     --color
     -c
       Enables colored output where supported.

     --link-ly N.NN
     -L N.NN
       DEFAULT: 64.0
       Sets the maximum lightyears between systems that TD treats as linked
       when it needs a default range.

### Sub Commands:

For additional help on a specific command, use:

    trade.py <command> --help

Current commands include:

    trade.py run …
      Calculates a trade run

    trade.py trade …
      Lists profitable trades between two stations

    trade.py buy …
      Finds places to buy a given item or ship

    trade.py sell …
      Finds places to sell a given item

    trade.py market …
      Summarizes the market at a specific station

    trade.py nav …
      Calculates a route between two systems

    trade.py local …
      Lists nearby systems and, optionally, stations

    trade.py olddata …
      Lists old station data

    trade.py rares …
      Helps to find rare items

    trade.py import …
      Imports price/station data, either from legacy `.prices` files or via plugins

    trade.py export …
      Exports data from the database to `.csv` files

    trade.py buildcache …
      Rebuilds the cache/database from source files

    trade.py update …
      Deprecated; no longer updates price data directly

    trade.py station …
      Deprecated; no longer edits station data directly

    trade.py shipvendor …
      Deprecated; no longer used. You can use the buy command instead.

### Advanced Commands:

    trade.py buildcache
      Rebuilds the cache/database from source files.
      Note: this command is now considered legacy/deprecated for most users.

    trade.py export …
      Exports data from the db to `.csv` files

## RUN sub-command:

This is TD's primary trade run calculator.

### Ship/Trade options:

     --capacity N
       Maximum cargo capacity.

     --credits N
       Starting credits, where N can be an exact number or can use a suffix
       such as `20k` for 20,000, `2.5m` for 2.5 million, or `1.25b`
       for 1.25 billion.
       e.g.
         --credits 20000
         --credits 20k
         --credits 15.2m

     --ly-per N.NN
       Maximum distance your ship can jump between systems at full capacity.
       e.g.
         --ly-per 19.1
         --ly-per 3

     --empty-ly N.NN
       DEFAULT: same as `--ly-per`
       Maximum jump range when empty.
       Used by `--start-jumps` and `--end-jumps`.

     --limit N
       Maximum number of units of any one cargo item to buy on a hop.
       If omitted, no extra per-item limit is applied.
       `0` means unlimited.
       e.g.
         --capacity 16 --limit 8

     --insurance N
       DEFAULT: 0
       How many credits to hold back for insurance purposes.
       e.g.
         --insurance 1000
         --insurance 5000
         --insurance 1.2m

     --margin N.NN
       DEFAULT: 0.00
       Reduces gains on each hop to provide a margin of error for
       market fluctuations.
       e.g.
         --margin 0      (no margin)
         --margin 0.01   (1% margin)

### Route options:

     --from <station or system>
     -f <station or system>
       Lets you specify the starting point.
       e.g.
         --from "Asellus Primus/Beagle 2"
         --from beagle2
         --from asellus

     --to <station or system>
     -t <station or system>
       Lets you specify the final destination.
       If you specify a station, the route must finish there.
       If you specify a system, TD will consider stations in that system.
       e.g.
         --to beagle2
         --to lhs64

     --towards <goal system>
     -T <goal system>
       Builds a route that continually reduces the distance from your origin
       towards the specified goal system.
       Requires `--from`.

     --loop
       Looks for routes that return to the starting station.

     --shorten
       Requires `--to`.
       Allows TD to return a shorter route than `--hops` if that route
       produces a better result.
       Cannot be used with `--loop`.

     --loop-interval N
     -li N
       Requires at least N hops before revisiting the same station.
       Minimum useful value is 2.
       If `--loop-interval` is greater than `--hops`, TD will effectively
       behave as though `--unique` were enabled.

     --via <station or system>
       Requires specified systems/stations to appear on the route.
       May be repeated, and comma-separated lists are also accepted.
       e.g.
         --via Enterprise
         --via Chango
         --via lave,leesti

     --hops N
       DEFAULT: 2
       Maximum number of hops (station-to-station cargo pickups).
       Mutually exclusive with `--direct`.

     --jumps-per N
       DEFAULT: 2
       Maximum number of system-to-system jumps allowed between stations.

     --direct
       Assumes the endpoints are reachable without worrying about the jump path.
       Mutually exclusive with `--hops`.
       Cannot be used with `--loop`.

     --start-jumps N
     -s N
       Considers stations within this many jumps of your origin.
       Requires `--from`.

     --end-jumps N
     -e N
       Considers stations within this many jumps of your destination.
       Requires `--to`.

### Filter options:

     --age N.NN
     --max-days-old N.NN
     -MD N.NN
       Filters out trade data older than the specified age in days.
       e.g.
         --max-days-old 7
         -MD=2

     --gain-per-ton credits
     --gpt credits
       Only consider trades which generate at least this much profit
       per ton of cargo.

     --max-gain-per-ton credits
     --mgpt credits
       DEFAULT: 0 (disabled)
       Sets an upper threshold on the maximum profit/ton that TD will believe.
       This is a way to ignore obviously bad data.
       e.g.
         --mgpt 2000
         --mgpt 2k

     --supply N
       Only consider purchases where the station has at least this many units
       in supply.

     --demand N
       Only consider sales where the station has at least this much demand.

     --pad-size SML?
     -p SML?
       Limit results to stations that match one of the specified pad sizes.
         --pad-size ML?
         -p ML?
         --pad-size ?
         --pad-size L

     --no-planet
       Require stations to be in space.

     --planetary YN?
       Limit results to stations matching the specified planetary attribute.
         --planetary Y?
         --planetary N

     --fleet-carrier YN?
     --fc YN?
       Limit results to stations matching the specified fleet-carrier attribute.
         --fc Y?
         --fc N

     --odyssey YN?
     --od YN?
       Limit results to stations matching the specified odyssey attribute.
         --od Y?
         --od N

     --black-market
     --bm
       Only consider stations known to have a black market.

     --ls-penalty N.NN
     --lsp N.NN
       DEFAULT: 12.5
       Applies a percentage penalty for station distance from star,
       helping TD prefer shorter supercruise legs.
       `0` disables this feature.

     --ls-max N
       DEFAULT: 0
       Filter stations by distance from star.
       Stations with a known distance above this value are excluded.
       `0` disables this filter.
       e.g.
         --ls-max 10000

     --avoid ITEM/SYSTEM/STATION
       Excludes matching items, systems, or stations from consideration.
       May be repeated and/or given as comma-separated lists.
       e.g.
         --avoid Gold
         --avoid Aulin
         --avoid Enterprise
         --avoid gold,aulin,enterprise

     --unique
       Only show routes which do not visit any station twice.

     --prune-score N.NN
       DEFAULT: 0
       From the configured prune hop onward, only keep routes that are
       within this percentage of the current best route's score.
       `0` disables pruning.

     --prune-hops N
       DEFAULT: 3
       Controls which hop `--prune-score` starts applying from.

### Other options:

     --summary
       Uses a more compact summary layout for route instructions.

     --progress
     -P
       Shows progress updates as TD calculates the route.

     --show-jumps
     -J
       Shows the jumps between each hop.

     --routes N
       DEFAULT: 1
       Shows the top N completed routes.

     --max-routes N
       DEFAULT: 0
       Caps how many partial routes are kept after each hop.
       `0` means no extra cap.

     --checklist
       Walks you through the purchases, sales and jumps of the chosen route.
       Note: this is intended for a single selected route.

     --x52-pro
       Enables experimental X52 Pro MFD output for checklist mode.

### Examples:

    trade.py run --from "andere/kummer city" --credits 5k --capacity 8 --ly-per 8.56
    trade.py run --from iBootis --to LiuBese --capacity 128 --credits 5m --ly-per 18 --hops 4
    trade.py run --from iBootis --loop --capacity 128 --credits 5m --ly-per 18 --hops 4
    trade.py run --from lave --to leesti --capacity 96 --credits 2m --ly-per 20 --show-jumps --progress

## TRADE sub-command:

Lists profitable trades between two stations.

Specify `-v`, `-vv`, or higher for more detail.

### Options:

    origin
      Station you are purchasing from.

    dest
      Station you are selling to.

    --gain-per-ton credits
    --gpt credits
      Specify the minimum profit per ton.

    --limit N
    -n N
      Limit output to the first N rows.

    --fill
    -f
      Uses current ship cargo capacity from game data to show the
      maximum profit for a full hold.

    --load
      Uses current free cargo space from game data.

    --full-load
      Uses full cargo capacity from game data, ignoring current occupancy.

    --supply N
    -S N
      Requires at least this many units available at the seller.

    --demand N
    -D N
      Requires at least this many units of demand at the buyer.

    --reverse
    -r
      Swaps origin and destination.

    --detail
    -v
      Once: adds source/destination age columns.
      Twice (or more): also adds supply and demand columns.

### Notes:

    The `trade` command also understands the following journal-driven shortcuts
    when game data is available:

      ~
        Your current docked station

      ~/<station>
        Your current system plus the specified station

      ~@/<station>
        Your current nav-target system plus the specified station

### Examples:

    trade.py trade "sol/daedalus" "groom/frank"
    trade.py trade "sol/daedalus" "groom/frank" -v
    trade.py trade "sol/daedalus" "groom/frank" -vv
    trade.py trade --reverse "sol/daedalus" "groom/frank"
    trade.py trade --fill "sol/daedalus" "groom/frank"

## UPDATE sub-command:

This command is deprecated.

It no longer edits station price lists and no longer modifies the database directly. It is retained only as a compatibility stub and will print a deprecation banner when run.

Use one of these instead:

    trade.py import -P spansh
    trade.py import -P eddblink

Solo/offline players should use the TradeDangerous DB-Update plugin for EDMC.

## IMPORT sub-command and plugins:

This command provides two broad import paths:

- a legacy `.prices` importer, and
- plugin-based importers such as `spansh` and `eddblink`.

**The recommended and supported method to populate your database is via plugins.**

The legacy `.prices` path is deprecated, but still available for compatibility.

### Import Mode (legacy default):

- Replaces station price data for each station included in the imported file.
- Items are removed from a station when there is an explicit `0 0` entry, or when they are absent from that station's imported data.

### Merge Mode (`--merge-import`):

- Only imports entries that are newer than the local data.
- Items are only removed when there is an explicit newer `0 0` entry.

### Plugins:

TD also supports "import plugins". These can fetch data from external sources and populate the local database. Current built-in examples include:

    trade.py import -P spansh
    trade.py import -P eddblink

Plugin-specific options are passed with `-O`. Use `-O help` for a plugin's own help.

### Options:

    trade.py import
        [-q | -v] [--ignore-unknown] [--reset-all | --merge-import]
        [filename | --url URL | -P <plugin> -O <options>]

    filename
      Specifies the name of the file to load.
      e.g.
        import.prices

    --url URL
      Specifies a URL to download and import.
      If `filename` is also given, TD uses it as the saved filename.

    --download
      Downloads the file and stops without importing it.

#### ".prices" import mode options:

    --ignore-unknown
    -i
      Unknown systems, stations and items are reported as warnings and skipped.
      Unknown stations may be created locally as placeholders.

    --merge-import
    -M
      Merge imported data with existing data instead of replacing station data.

    --reset-all
      Clears existing price data before importing.

#### Plugin options:

    --plug <plugin>
    -P <plugin>
      Specifies a plugin to use instead of the legacy `.prices` importer.
      e.g.
        -P spansh
        -P eddblink

    --option <option>
    --option <option1>,<option2>,...<optionN>
    -O <option>,...
      Passes options through to a plugin.
      e.g.
        -O all,skipvend
        -O help

## MARKET sub-command:

Lists items bought and/or sold at a given station.

### Options:

    station
      Name of the station to list, e.g. "paes/ramon" or "ramoncity".

    --buying
    -B
      List only items bought by the station (listed as `SELL` in-game).

    --selling
    -S
      List only items sold by the station (listed as `BUY` in-game).

    --detail
    -v
      Adds more columns.
      At higher detail levels TD also includes averages, age, category
      headings, and additional demand information where relevant.

### Examples:

    trade.py market ramoncity
    trade.py market --buying ramoncity
    trade.py market --selling ramoncity
    trade.py market ramoncity -v
    trade.py market ramoncity -vv

## NAV sub-command:

Provides route details between two systems without considering trade profitability.

    trade.py nav [-q | -v] [--ly-per N.NN] from to
                 [--avoid SYSTEM] [--via PLACE[,PLACE,...]]
                 [--stations] [--refuel-jumps N]
                 [--pad-size SML?]
                 [--no-planet | --planetary YN?]
                 [--fleet-carrier YN?] [--odyssey YN?]

### Options:

    --ly-per N.NN
      Constrains jumps to a maximum lightyear distance.

    --avoid SYSTEM
      Produces a route that does not pass through the specified system.
      Use system names here.

    --via PLACE[,PLACE,...]
      Require specified systems/stations to be en-route, in order.

    --stations
    -S
      Lists stations at each stop.

    --refuel-jumps N
      Require a station after this many jumps.

    --pad-size SML?
    -p SML?
      Filters which stations are shown/used when station details are included.

    --no-planet
      Require stations to be in space.

    --planetary YN?
      Limit station details to the specified planetary attribute.

    --fleet-carrier YN?
    --fc YN?
      Limit station details to the specified fleet-carrier attribute.

    --odyssey YN?
    --od YN?
      Limit station details to the specified odyssey attribute.

    from
      Name of the starting system, or a station in that system.

    to
      Name of the destination system, or a station in that system.

### Examples:

    trade.py nav mok/be v7/me --ly-per 8.56
    trade.py nav mok/be v7/me --ly-per 8.56 -vv --stations
    trade.py nav lave leesti --ly-per 12 --via diso
    trade.py nav lave leesti --ly-per 12 --refuel-jumps 2

## LOCAL sub-command:

Lists local systems and, with detail enabled, stations near a given system.

    trade.py local [-q | -v] [--ly N.NN] system

### Options:

    --ly N.NN
      Constrains local systems to a maximum lightyear distance.

    --pad-size SML?
    -p SML?
      Limit stations to those matching one of the specified pad sizes.

    --no-planet
      Require stations to be in space.

    --planetary YN?
      Limit stations to the specified planetary attribute.

    --fleet-carrier YN?
    --fc YN?
      Limit stations to the specified fleet-carrier attribute.

    --odyssey YN?
    --od YN?
      Limit stations to the specified odyssey attribute.

    --stations
      Limit results to systems which have at least one matching station.

    --trading
      Limit stations to those which have markets or trade data.

    --age N.NN
    --max-days-old N.NN
    -MD N.NN
      Limit stations to those with trade data no older than the specified age.

    --shipyard
      Limit stations to those known to have a shipyard.

    --black-market
    --bm
      Limit stations to those known to have a black market.

    --outfitting
      Limit stations to those known to have outfitting.

    --rearm
      Limit stations to those known to sell munitions.

    --refuel
      Limit stations to those known to sell fuel.

    --repair
      Limit stations to those known to offer repairs.

    -v
      Show stations and their distance from star.

    -vv
      Also include item counts where available.

    system
      Name of the system, or a station in the system.

### Examples:

    trade.py local mokosh --ly 6
    trade.py local mokosh --ly 6 -v
    trade.py local LAVE --trading --ly 4 -vv
    trade.py local lave --ly 10 --black-market --shipyard

## STATION sub-command:

This command is deprecated.

It no longer adds, removes, updates, or queries station records directly. It is retained only as a compatibility stub and will print a deprecation banner when run.

For current workflows, use read-only commands such as:

    trade.py local <system> -v
    trade.py market <station>

For updating station data, use import plugins such as:

    trade.py import -P spansh
    trade.py import -P eddblink

## BUY sub-command:

Finds stations that are selling a named list of items or ships.

You can search for multiple items/categories, or multiple ships, but not both types in the same command.

    trade.py buy
        [-q | -v] [--supply N] [--limit N]
        [--near PLACE] [--ly N.NN] [--avoid PLACES]
        [--age N.NN]
        [--pad-size SML?] [--black-market | --bm]
        [--no-planet | --planetary YN?]
        [--fleet-carrier YN?] [--odyssey YN?]
        [--one-stop | --price-sort | --units-sort]
        [--gt N] [--lt N] [--ls-max N]
        category|item [category|item ...]
        ship [ship ...]

### Options:

    --supply N
    --quantity N
      Show stations known to have at least this much supply.

    --limit N
      Limit how many results are shown.

    --near system
    --near station
      Only consider stations within reach of the specified place.

    --ly N.N
      Sets the range of `--near` (requires `--near`).

    --avoid <system|station>[,<system|station>,...]
      Do not show entries for the specified systems/stations.

    --age N.NN
    --max-days-old N.NN
    -MD N.NN
      Limit results to data no older than the specified age.

    --no-planet
      Require stations to be in space.

    --planetary YN?
      Limit results to the specified planetary attribute.

    --fleet-carrier YN?
    --fc YN?
      Limit results to the specified fleet-carrier attribute.

    --odyssey YN?
    --od YN?
      Limit results to the specified odyssey attribute.

    --black-market
    --bm
      Only consider stations known to have a black market.

    --pad-size SML?
    -p SML?
      Limit results to stations matching one of the specified pad sizes.

    --one-stop
    -1
      When multiple items/ships are listed, only list stations that carry all
      of them.

    --lt credits
    --gt credits
      Specify min (`--gt`) and max (`--lt`) credit cost for items.

    --price-sort
    -P
      With `--near`, sort by price rather than distance.

    --units-sort
    -S
      Sort by available units first and then price.

    --ls-max N
      Only consider stations up to this many ls from their star.

### Examples:

    trade.py buy --near achenar food
    trade.py buy --near achenar foodcart
    trade.py buy asp
    trade.py buy --near achenar food,clothing,scrap --one-stop
    trade.py buy --near achenar type6,type7 -1

## SELL sub-command:

Looks for stations buying the specified item.

    trade.py sell
        [-q | -v] [--demand N] [--limit N]
        [--near PLACE] [--ly-per N] [--avoid PLACES]
        [--age N.NN]
        [--pad-size SML?] [--black-market | --bm]
        [--no-planet | --planetary YN?]
        [--fleet-carrier YN?] [--odyssey YN?]
        [--lt N] [--gt N] [--price-sort]
        item

### Options:

    --demand N
    --quantity N
      Requires at least this much known demand.

    --limit N
      Limit how many results are shown.

    --near system
    --near station
      Only considers stations within reach of the specified place.

    --ly-per N.N
      Sets the range of `--near`.

    --avoid <system|station>[,<system|station>,...]
      Do not show entries for the specified systems/stations.

    --age N.NN
    --max-days-old N.NN
    -MD N.NN
      Limit results to data no older than the specified age.

    --black-market
    --bm
      Only consider stations known to have a black market.

    --pad-size SML?
    -p SML?
      Limit results to stations that match one of the specified pad sizes.

    --no-planet
      Require stations to be in space.

    --planetary YN?
      Limit results to the specified planetary attribute.

    --fleet-carrier YN?
    --fc YN?
      Limit results to the specified fleet-carrier attribute.

    --odyssey YN?
    --od YN?
      Limit results to the specified odyssey attribute.

    --lt credits
    --gt credits
      Specify min (`--gt`) and max (`--lt`) prices.

    --price-sort
    -P
      With `--near`, sort by price rather than distance.

### Examples:

    trade.py sell gold
    trade.py sell gold --near sol --ly-per 20
    trade.py sell gold --near sol --ly-per 20 --price-sort
    trade.py sell gold --black-market

## OLDDATA sub-command:

Lists stations with the oldest known market data.

    trade.py olddata
        [--limit N]
        [--near PLACE] [--ly N.NN] [--route]
        [--min-age N.NN]
        [--pad-size SML?]
        [--no-planet | --planetary YN?]
        [--fleet-carrier YN?] [--odyssey YN?]
        [--ls-max N]

### Options:

    --limit N
      Maximum number of results to show.

    --near system
    --near station
      Limit results to stations within reach of the specified place.

    --ly N.NN
      Sets the range of `--near`.

    --route
      Requires `--near`.
      Reorders the result set into a shortest-path style route.

    --min-age N.NN
      Only show data at least this many days old.

    --pad-size SML?
    -p SML?
      Limit results to stations matching one of the specified pad sizes.

    --no-planet
      Require stations to be in space.

    --planetary YN?
      Limit results to the specified planetary attribute.

    --fleet-carrier YN?
    --fc YN?
      Limit results to the specified fleet-carrier attribute.

    --odyssey YN?
    --od YN?
      Limit results to the specified odyssey attribute.

    --ls-max N
      Only consider stations up to this many ls from their star.

### Examples:

    trade.py olddata
    trade.py olddata --limit 50
    trade.py olddata --near sol --ly 30
    trade.py olddata --near sol --ly 30 --route
    trade.py olddata --min-age 14

## EXPORT sub-command:

This command generates the CSV data files of the current database. By default it exports all tables except the price table and writes them to the data directory.

**CAUTION:** If you have changed any CSV file and did not rebuild the database first, those changes may be overwritten. Use the `buildcache` command first if you need to regenerate the database from CSV/SQL sources.

    trade.py export [--path PATH] [--tables TABLE[,TABLE,…] | --all-tables] [--delete-empty]

### Options:

    --path PATH
      Specify the save location of the CSV files.
      Defaults to the data directory.

    --tables TABLE[,TABLE,…]
    -T TABLE[,TABLE,…]
      Specify a comma-separated list of table names to export.

    --all-tables
      Include the price tables in the export.

    --delete-empty
      Delete CSV files without content.

### Examples:

    trade.py export --path misc
    trade.py export -T System,Station
    trade.py export --all-tables

## RARES sub-command:

Looks for known rare items within range of a specified system.

Note that the real command name is `rares`.

    trade.py rares <system> [--ly N.NN] [--limit N] [--price-sort] [--reverse]

### Options:

     <system>
       System to center the search on.

     --ly N.NN
       DEFAULT: 180
       Maximum distance to search from the center system.
       `--ly 0` disables the range limit.

     --limit N
       Maximum number of results to show.

     --reverse
     -r
       Reverse the result order.

     --away N.NN
     --from SYSTEM1 --from SYSTEM2 … --from SYSTEMN
       Limits results to systems that are at least a given distance away
       from one or more additional systems.
       e.g.
         trade.py rares --ly 160 sol -r --away 140 --from lave
         trade.py rares --ly 160 sol -r --away 140 --from lave --from xihe

     --pad-size SML?
     -p SML?
       Limit results to stations that match one of the specified pad sizes.

     --no-planet
       Require stations to be in space.

     --planetary YN?
       Limit results to the specified planetary attribute.

     --fleet-carrier YN?
     --fc YN?
       Limit results to the specified fleet-carrier attribute.

     --odyssey YN?
     --od YN?
       Limit results to the specified odyssey attribute.

     --legal
     --illegal
       Only list items known to be legal or illegal.

     --price-sort
     -P
       Sort by price rather than proximity.

### Examples:

    trade.py rares sol --ly 10
    trade.py rares neto --ly 50 --price-sort --limit 5
    trade.py rares bast --ly 180 -r --limit 4
