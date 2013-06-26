IOGDS was part of the [LOGD project](http://logd.tw.rpi.edu/), which used an early version of [Prizms](https://github.com/timrdf/prizms/wiki).

This page describes how this GitHub ports the metadata from the [LOGD SVN](https://scm.escience.rpi.edu/svn/public/logd-csv2rdf4lod/data/) into this Prizms-aware GitHub repo.

```
svn checkout https://scm.escience.rpi.edu/svn/public/logd-csv2rdf4lod/data/
```

Produces a 60 GB directory.

For a first cut, we'll assume the datasets named `catalog` provide most of the IOGDS data.

```
ls */catalog/version/*/manual/*csv

abertos-xunta-es/catalog/version/2012-Apr-06/manual/abertos.xunta.es.csv
africover-org/catalog/version/2011-Aug-31/manual/africover.org.csv
africover-org/catalog/version/2011-Dec-01/manual/africover.org.csv
africover-org/catalog/version/2011-May-11/manual/africover.org.csv
allerdale-gov-uk/catalog/version/2012-Mar-06/manual/allerdale.gov.uk.csv
cartolleida-paeria-es/catalog/version/2012-May-09/manual/cartolleida.paeria.es.csv
cat-open-org-nz/catalog/version/2011-Dec-02/manual/cat.open.org.nz.csv
cat-open-org-nz/catalog/version/2011-Jun-06/manual/cat.open.org.nz.csv
cat-open-org-nz/catalog/version/2011-Sep-14/manual/cat.open.org.nz.csv
catalog-opendata-in-th/catalog/version/2012-Jun-05/manual/catalog.opendata.in.th.csv
```

The path `abertos-xunta-es/catalog/version/2012-Apr-06/manual/abertos.xunta.es.csv` maps to the URL https://scm.escience.rpi.edu/svn/public/logd-csv2rdf4lod/data/source/abertos-xunta-es/catalog/version/2012-Apr-06/manual/abertos.xunta.es.csv.

```
ls */catalog/version/*/manual/*csv | awk '{print "https://scm.escience.rpi.edu/svn/public/logd-csv2rdf4lod/data/source/"$0}'
```

We also need the eparams.

[Automated creation of a new Versioned Dataset](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Automated-creation-of-a-new-Versioned-Dataset)

Implemented with [port-from-logds.sh](https://github.com/tetherless-world/iogds/blob/master/bin/port-from-logds.sh)