# OpenSuse 13.2 installation

It is recommended that you create a new user for this project. If you have logged into a shell for the user under which this project is to run you can copy-paste all code boxes below and the program should run.

## Install dependencies

- Dependencies
  + sqlite
  + bzip2
  + xmlstarlet
  + mplayer
  + Perl DBIx
  + Perl Moose

```
sudo zypper in bzip2 sqlite3 xmlstarlet flvstreamer mplayer cpanm perl-DBD-SQlite perl-DBI perl-Class-Schema-Loader perl-Data-Dumper-Consise perl-DateTime-Format-Strptime perl-MooseX-NonMoose perl-MooseX-Declare perl-MooseX-MarkAsMethods
```
The above assumes `~/bin` exists and is in `$PATH`. If not the case you achieve it by the following command.
```
mkdir ~/bin ; echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc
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
sudo zypper in bzip2 sqlite3 xmlstarlet flvstreamer mplayer cpanm perl-DBD-SQlite perl-DBI perl-Class-Schema-Loader perl-Data-Dumper-Consise perl-DateTime-Format-Strptime perl-MooseX-NonMoose perl-MooseX-Declare perl-MooseX-MarkAsMethods
ln -s `which xmlstarlet` ~/bin/xml
mkdir ~/bin ; echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc
cd ~ ; mkdir --parent src MyLibrary/Configs .local/share/applications/mediathek
cd ~/src ; wget -qO- https://github.com/sboehringer/mediathek/archive/v1_0.tar.gz | tar xzf - ; mv mediathek-1_0 mediathek)
cd ~/src/mediathek ; cat > crontab.txt <<CRONTAB
PERL5LIB=$PERL5LIB:$HOME/src/mediathek:$HOME/bin
PATH=$PATH:$HOME/src/mediathek
0 4 * * *    $HOME/src/mediathek/mediathek-worker.pl --updatedb ; $HOME/src/mediathek/mediathek-worker.pl --autofetch
CRONTAB
crontab -l | cat - crontab.txt | crontab -
```
