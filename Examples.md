### Autofetch Examples

#### Fetch by time
```
mediathek-worker.pl --addsearch 'channel:ARD;title:%Sandm%nnchen%;time:17:55:00' --destination Sandmännchen
```

### Gather information from show URL
Sometimes title/topic in the database does not contain a meaningful title. Opten ```--extract``` allows to to scan the homepage of a program using an XPATH expression the value of which is added to the filename. The following example is for the program "Geo 360" from ARTE.

```
mediathek-worker.pl --addsearch 'channel:ARTE%;title:360%;time:12:25:00' --destination Geo --urlextract '//w:h2[@class="text-thin mb-20"]'
```

You can assume that the W3C prefix has been abbreviated as `w`, above in `w:h2`.
