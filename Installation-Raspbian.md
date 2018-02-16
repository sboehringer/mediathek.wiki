# Raspberry Pi installation

It is recommended that you create a new user for this project. If you have logged into a shell for the user under which this project is to run you can copy-paste all code boxes below and the program should run.

## Install dependencies

- Dependencies
  + sqlite
  + bzip2
  + xmlstarlet
  + flvstreamer
  + mplayer
  + Perl DBIx
  + Perl Moose
  + cpanm
  + youtube-dl

```
sudo aptitude install sqlite3 libclass-dbi-sqlite-perl bzip2 xmlstarlet flvstreamer libdbi-perl libdbix-class-schema-loader-perl libmoosex-nonmoose-perl libmoosex-declare-perl libmoosex-markasmethods-perl libposix-strptime-perl libdata-dump-perl mplayer cpanm youtube-dl
ln -s `which xmlstarlet` ~/bin/xml
```
The above assumes `~/bin` exists and is in `$PATH`. If not the case you achieve it by the following command.
```
mkdir ~/bin ; echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc
```

Newer versions require a perl-package not available through the repository. You need to install it using `cpanm`. You should install it locally for the mediathek user.

```
cpanm DBIx::Class::DynamicSubclass
```


## Install mediathek project

Get the latest stable version (this assumes you install into directory `~/src`; otherwise adapt pathes below) after creating folders (path layout follows opensuse/KDE conventions).
```
cd ~ ; mkdir --parent src MyLibrary/Configs .local/share/applications/mediathek
cd ~/src ; wget -qO- https://github.com/sboehringer/mediathek/archive/v1_0.tar.gz | tar xzf - ; mv mediathek-1_0 mediathek)
```


## Crontab scheduling

Automatically refresh the database and download automatically every day using crontab.
```
cd ~/src/mediathek ; cat > crontab.txt <<CRONTAB
PERL5LIB=$PERL5LIB:$HOME/src/mediathek:$HOME/bin
PATH=$PATH:$HOME/src/mediathek
0 4 * * *    $HOME/src/mediathek/mediathek-worker.pl --updatedb ; $HOME/src/mediathek/mediathek-worker.pl --autofetch
CRONTAB
crontab -l | cat - crontab.txt | crontab -
```

## Full autoinstall

Log into the user that should run the project. Copy-paste the following code (sudo permissions required). After that `cd ~/src/mediathek` to use the project.

```
sudo aptitude install sqlite3 libclass-dbi-sqlite-perl bzip2 xmlstarlet flvstreamer libdbi-perl libdbix-class-schema-loader-perl libmoosex-nonmoose-perl libmoosex-declare-perl libmoosex-markasmethods-perl libposix-strptime-perl libdata-dump-perl mplayer cpanm youtube-dl
cpanm DBIx::Class::DynamicSubclass
mkdir ~/bin ; echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc
ln -s `which xmlstarlet` ~/bin/xml
cd ~ ; mkdir --parent src MyLibrary/Configs .local/share/applications/mediathek
cd ~/src ; wget -qO- https://github.com/sboehringer/mediathek/archive/v1_0.tar.gz | tar xzf - ; mv mediathek-1_0 mediathek)
cd ~/src/mediathek ; cat > crontab.txt <<CRONTAB
PERL5LIB=$PERL5LIB:$HOME/src/mediathek:$HOME/bin
PATH=$PATH:$HOME/src/mediathek
0 4 * * *    $HOME/src/mediathek/mediathek-worker.pl --updatedb ; $HOME/src/mediathek/mediathek-worker.pl --autofetch
CRONTAB
crontab -l | cat - crontab.txt | crontab -
```
