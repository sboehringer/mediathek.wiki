Welcome to the mediathek wiki!

# Managing your Videolibrary

Download destination can be configured by the config file `~/MyLibrary/Configs/mediathek.cfg` (in Property-List format) as follows:
--
`{`
`         videolibrary = /home/pingu/Videos/Mediathek;`
`}`
--
(without the dashes) you can configure where to save the files.
Using
mediathek-worker.pl --updatesearch 1 --destination somedir
on an existing search or adding --destination to --autfetch puts downloaded files into that subfolder in the videolibrary.

# Troubleshooting

This package has not been packaged yet and you are responsible for intstalling software dependencies. The installation has been tested on the following distributions.

* Raspbian (as of 2014/04)
* Opensuse 12.3


