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

https://github.com/tetherless-world/iogds/tree/master/data/source

http://logd.tw.rpi.edu/lab/project/logd_internaltional_ogd_catalog/procedure_crawling_converting

https://github.com/timrdf/csv2rdf4lod-automation/wiki/Automated-creation-of-a-new-Versioned-Dataset

### What is next