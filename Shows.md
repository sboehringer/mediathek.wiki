Prepared searches working as of June 2015.

### Sendung mit der Maus

```
./mediathek-worker.pl --addsearch 'channel:ARD%;topic:%Maus%;title:!%Gebärdensprache%;duration:>10' --destination 'Sendung mit der Maus'
```

### GEO 360
Get both German and French version, get title from show homepage.

```
./mediathek-worker.pl --addsearch 'channel:ARTE%;title:360%;time:12:25:00' --destination Geo --urlextract '//w:h2[@class="text-thin mb-20"]'
```
Make sure you add the following line to the configuration file (see [Configuration](Configuration-file#complete-example)):
```
{
	/* other options */
	tidy-inline-tags = (section,pagemap,dataobject,attribute);
}
```
This declares tags used in the html that are not part of the html standard.

### Sandmännchen

```
./mediathek-worker.pl --addsearch 'channel:ARD;title:%Sandm%nnchen%;time:17:55:00' --destination Sandmännchen
```

### Tatort

```
./mediathek-worker.pl --addsearch 'channel:ARD;topic:%Tatort%;title:!%Hörfassung%;duration:>45' --destination Tatort
```
