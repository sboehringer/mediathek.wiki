Create the sqlite database with
```
./mediathek-worker.pl --createdb
./mediathek-worker.pl --updatedb
```

Now try a search:
```
./mediathek-worker.pl --addsearch 'channel:ARD;topic:%Tatort%;title:!%Hörfassung%;duration:>45' --destination Tatort
```

If you see results, you are all set.
