The following options are available to `mediathek-worker.pl`

### `--createdb`: Create database

A `sqlite3` database is created at the location `~/.local/share/applications/mediathek`. Also controllable by [environment](Environment).

### `--config`: Path configuration file

`mediathek-worker.pl` uses a configuration file to modify its behavior. By default the location is `~/MyLibrary/Configs/mediathek.cfg`. The command line options `--config path` allows to specify an alternative location.

### `--destination folder`: Specify download folder

Names of downloaded files are auto-generated. This option overwrites the download directory from the configuration.

### `--itemTable`: Search output formatting

When searching with `--search`, information about channel, date and title is displayed in a 80 column format. To change column width and/or display different columns, new formats can be defined in the [configuration file](Configuration File#output-table-formatting). Such a format can be selected with `--itemTable format` for format name `format`.

### `--updatedb`: Update database

Downloads a fresh list of shows and updates the database. The standard installation runs the script daily with this option.

### `--urlextract xpath-expression`: extract information from show homepage and integrate into filenmae

When downloading a show, the homepage of the show is downloaded as well an xpath-expression is run on the page. To make pages amenable to parsing they are first piped through the `tidy` utility. Parsing is done using `xmlstarlet` ([[example|Examples: urlextract]]).
