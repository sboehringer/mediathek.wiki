The following options are available to `mediathek-worker.pl`

## General options

`mediathek-worker.pl` uses a configuration file to modify its behavior. By default the location is `~/MyLibrary/Configs/mediathek.cfg`. The command line options `--config path` allows to specify an alternative location.

## Table formatting: `--itemTable format`

When searching `--search` information about channel, date and title is displayed in a 80 column format. To change column width and/or display different columns, new formats can be defined in the [configuration file](Configuration File#Output table formatting). Such a format can be selected with `--itemTable format` for format name `format`.
