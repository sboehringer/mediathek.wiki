The following options are available to `mediathek-worker.pl`

### `--addsearch QUERY`: Add a search query to the database

Takes a search query (see `--search`) and stores it in the database. Subsequent calls to `--autofetch` will execute the search and download results. If `--destination` is used that subfolder will be associated with the search. `--addsearch` prints a list with all stored queries after the database operation. Executing `--addsearch` without a search query can be used to list all stored queries.

### `--autofetch`: Execute queries and download corresponding shows

Execute all queries added with `--addsearch` and download corresponding shows.

### `--createdb`: Create database

A `sqlite3` database is created at the location `~/.local/share/applications/mediathek`. Also controllable by [environment](Environment).

### `--config`: Path configuration file

`mediathek-worker.pl` uses a configuration file to modify its behavior. By default the location is `~/MyLibrary/Configs/mediathek.cfg`. The command line options `--config path` allows to specify an alternative location.

### `--deletesearch search-id`: Delete search-query from database.

The `search-id` can be retrieved from the first column printed by `--addsearch`. Call `--addsearch` without argument to get a list of all search queries.


### `--destination folder`: Specify download folder

Names of downloaded files are auto-generated. This specifies the folder within the video library (as specified in the configuration) into which to download.

### `--itemTable`: Search output formatting

When searching with `--search`, information about channel, date and title is displayed in a 80 column format. To change column width and/or display different columns, new formats can be defined in the [configuration file](Configuration File#output-table-formatting). Such a format can be selected with `--itemTable format` for format name `format`.

### `--search search-string`: Search for shows

`search-string` is of the form: `field:value` where several pairs can be combined with `;` like so: `field1:value1;field2:value2;...`. For combined pairs all values have to match.
`field` can be `title`, `topic`, `channel`, `time`, `duration`.

* `value` can be prefixed with `!` for negation.
* `title`, `topic`, `channel` are matched with an SQL-like statement, i.e. `%` can be used to wildcard (`%` matches any sequence of zero or more characters). These fields are always matched to the full value, i.e. a substring has to be matched with `%substring%`.
* `duration`  can be prefixed with `>` for greater equal comparison
* `time` matches time of day in the form `HH:MM:SS`, e.g. `12:15:00` matches shows screening at fifteen over noon.

### `--updatedb`: Update database

Downloads a fresh list of shows and updates the database. The standard installation runs the script daily with this option.

### `--urlextract xpath-expression`: extract information from show homepage and integrate into filename

When downloading a show, the homepage of the show is downloaded as well and an xpath-expression is run on the page. To make pages amenable to parsing they are first piped through the `tidy` utility. Parsing is done using `xmlstarlet` ([[example|Examples: urlextract]]).
