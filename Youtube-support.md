Through the `--type` option, automatic downloads from youtube are supported. `youtube-dl` must be installed for this to work.

In your search use either the youtube channel identifier such as `UCtXKDgv1AVoG88PLl8nGXmw` for google tech talks, or a URL without `youtube.com` such as for a playing list (including the / at the beginning). By default channel scraping is non-aggressive in that each call to `--autofetch` only downloads 10 Videos.

```
./mediathek-worker.pl --type youtube --fetch 'channel:UCtXKDgv1AVoG88PLl8nGXmw'
```

Search tag `title` applies as usual, e.g.

```
./mediathek-worker.pl --type youtube --fetch 'channel:UCtXKDgv1AVoG88PLl8nGXmw;title:%cloud%'
```

No other tags are supported. Extraction relies on `youtube-dl` and e.g. duration is not available. Using `--addsearch` will download new videos with every call to `--autofetch`. If you run `--autofetch` as a cron-job, you can use this method to gradually scrape a channel.

