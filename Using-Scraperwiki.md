* Get URL from the java code (since that's the only way they kept track of it) -- e.g. [HTML2CSV.java#L641](https://github.com/tetherless-world/iogds/blob/master/data/source/data-gouv-fr/catalog/src/HTML2CSV.java#L641) shows http://www.data.gouv.fr/content/search?SearchText=%23all&Type=data
* See example at https://scraperwiki.com/scrapers/set-game/edit/

```
html = scraperwiki.scrape('http://www.setgame.com/puzzle/set.htm')
```

Then we can point to the CSV access URL for the scraped data.

```
cr-dcat-retrieval-url.sh 'https://api.scraperwiki.com/api/1.0/datastore/sqlite?format=csv&name=set-game&query=select+*+from+`swdata`&apikey='
```