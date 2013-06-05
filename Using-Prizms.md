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
$ opt/prizms/bin/install.sh --me http://tw.rpi.edu/instances/TimLebo --my-email timrdf@gmail.com --proj-user iogds --repos
```

### What is next