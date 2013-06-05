### What is first

* https://github.com/timrdf/prizms/wiki/Installing-Prizms

### What we will cover

How to recreate IOGDS application using Prizms.

### Let's get to it

#### The VM

Port 2254 [on aquarius](http://tw.rpi.edu/web/inside/machine/aquarius#iogds)

#### Prizms install command

```
$ sudo apt-get install curl
$ cd; bash < <(curl -sL http://purl.org/twc/install/prizms | grep -v "^#..bin/bash$")
$ opt/prizms/bin/install.sh --help
$ opt/prizms/bin/install.sh --me http://tw.rpi.edu/instances/TimLebo --my-email timrdf@gmail.com --proj-user iogds --repos git@github.com:tetherless-world/iogds.git --upstream-ckan --our-base-uri http://iogds.tw.rpi.edu --our-source-id iogds --our-datahub-id iogds
```

A second developing user runs:
```
$ cd; bash < <(curl -sL http://purl.org/twc/install/prizms | grep -v "^#..bin/bash$")
$ opt/prizms/bin/install.sh --me http://tw.rpi.edu/instances/NidhiRastogi --proj-user iogds --repos git@github.com:tetherless-world/iogds.git --upstream-ckan --our-base-uri http://iogds.tw.rpi.edu --our-source-id iogds --our-datahub-id iogds
```

The site appears at http://iogds.tw.rpi.edu

#### Setting up the datasets

The data root is version controlled at https://github.com/tetherless-world/iogds/tree/master/data/source

The notes for how it was done before are at http://logd.tw.rpi.edu/lab/project/logd_internaltional_ogd_catalog/procedure_crawling_converting

We'd like to use/develop the conventions for automatic dataset production that are described at https://github.com/timrdf/csv2rdf4lod-automation/wiki/Automated-creation-of-a-new-Versioned-Dataset


Name/situate the dataset into the conversion root by choosing the source and dataset identifiers:

```
$ mkdir source/data-gouv-fr/catalog; cd source/data-gouv-fr/catalog
```

Note down the access metadata (i.e., the URL to obtain the data):

```
$ cr-dcat-retrieval-url.sh <html-file-to-scrape-url>
$ cat access.ttl
...
   dcat:downloadURL <html-file-to-scrape-url>;
...
```

Commit that to GitHub (since it's worthwhile on its own):

```
$ git add -f access.ttl
$ git commit -m 'added access metadata for data-gouv-fr'
$ git push
```

Appears at [data/source/data-gouv-fr/catalog/access.ttl](https://github.com/tetherless-world/iogds/blob/master/data/source/data-gouv-fr/catalog/access.ttl)

Situate the dataset-specific source code to prepare (i.e. scrape) the HTML listing into CSV:

```
$ mkdir src
$ curl https://scm.escience.rpi.edu/svn/public/logd-csv2rdf4lod/data/source/data-gouv-fr/catalog/version/2011-Dec-17/manual/src/data_gouv_fr.java > src/HTML2CSV.java
$ git add -f src/HTML2CSV.java
$ git commit -m 'source code to scrape data-gouv-fr'
$ git push
```

Appears at [data/source/data-gouv-fr/catalog/src/HTML2CSV.java](https://github.com/tetherless-world/iogds/blob/master/data/source/data-gouv-fr/catalog/src/HTML2CSV.java)

TODO: Get HTML2CSV to accept file path for HTML file to parse, write to given file path name.

TODO: Create preparation trigger to encapsulate java invocation.

TODO: commit all to GitHub and have iogds user trigger on all of it to retrieve, prepare, convert, and publish automatically.
### What is next