# Raspberry Pi installation

## Install dependencies

- Dependencies
  + sqlite
	sudo aptitude install sqlite3 libclass-dbi-sqlite-perl
  + bzip2
	sudo aptitude install bzip2
  + xmlstarlet
	sudo aptitude install xmlstarlet
  + flvstreamer
	sudo aptitude install flvstreamer
  + mplayer
	sudo aptitude install mplayer
  + Perl DBIx
	sudo aptitude install libdbi-perl libdbix-class-schema-loader-perl
  + Perl Moose
	sudo aptitude install libmoosex-nonmoose-perl libmoosex-declare-perl libmoosex-markasmethods-perl libposix-strptime-perl libdata-dump-perl

In one go:
	sudo aptitude install sqlite3 libclass-dbi-sqlite-perl bzip2 xmlstarlet flvstreamer libdbi-perl libdbix-class-schema-loader-perl libmoosex-nonmoose-perl libmoosex-declare-perl libmoosex-markasmethods-perl libposix-strptime-perl libdata-dump-perl mplayer

## Install mediathek project

Get the latest stable version (this assumes you install into directory `~/src`; otherwise adapt pathes below). It is recommended that you create a new user for this project.
```
cd ~/src ; wget -qO- https://github.com/sboehringer/mediathek/archive/v1_0.tar.gz | tar xzf - ; mv mediathek-1_0 mediathek
```

Install into ~/src
	# assume ~/bin exists and is in $PATH
	# you may add the following line to ~/.bashrc
	# export PATH=$HOME/bin:$PATH
	( cd ~ ; mkdir --parent src MyLibrary/Configs .local/share/applications/mediathek ; ln -s `which xmlstarlet` ~/bin/xml ; cd src ; git clone git://github.com/sboehringer/mediathek.git )
	# install crontab
	cd ~/src/mediathek ; cat > crontab.txt <<CRONTAB
PERL5LIB=$PERL5LIB:$HOME/src/mediathek:$HOME/bin
PATH=$PATH:$HOME/src/mediathek
0 4 * * *    $HOME/src/mediathek/mediathek-worker.pl --updatedb ; $HOME/src/mediathek/mediathek-worker.pl --autofetch
CRONTAB
	crontab -l | cat - crontab.txt | crontab -
