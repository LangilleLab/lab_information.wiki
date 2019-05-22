**This page describes the steps taken to install other system-wide tools and packages. This page will likely need to be split up and will be updated often over time.**

## Basic Unix Packages

* `sudo apt install ncdu`
* `sudo apt-get install tmux`
* `sudo apt install emacs24-nox`
* `sudo apt-get install default-jre`
* `sudo apt-get install libcurl4-gnutls-dev`
* `sudo apt-get install pigz`
* Parallel (20170722)
    * `wget http://mirror.frgl.pw/gnu/parallel/parallel-latest.tar.bz2`
    * `tar xvjf parallel-latest.tar.bz2`
    * `./configure && make && sudo make install`
* `sudo apt-get install libxml2 libxml2-dev`
* `sudo apt install mercurial`
* `sudo apt-get install autotools-dev libtool flex bison cmake`
* `sudo apt-get install libboost-all-dev`
* `sudo apt-get install libgsl2 gsl-bin`
* `sudo apt install ecryptfs-utils` (allows encryption of directories)


## Programming

### datamash (v1.0.7)

`
sudo apt-get install datamash
`

### git (v2.7.4)

`
sudo apt-get install git
`

### libgl1-mesa-glx  

`
sudo apt-get install libgl1-mesa-glx
`

This also installed many other missing libraries that were dependencies:  
_libdrm-amdgpu1 libdrm-intel1 libdrm-nouveau2 libdrm-radeon1 libgl1-mesa-dri libgl1-mesa-glx libglapi-mesa libllvm3.8 libpciaccess0 libtxc-dxtn-s2tc0 libx11-xcb1 libxcb-dri2-0 libxcb-dri3-0 libxcb-glx0 libxcb-present0 libxcb-sync1 libxdamage1 libxfixes3 libxshmfence1 libxxf86vm1_

Note that this fixed an issue when scikit-bio was being imported:  
_ImportError: libGL.so.1: cannot open shared object file: No such file or directory_


### pip (v.9.0.1)

`
sudo apt install python-pip
`

Then ran below command to get latest version.  

`
pip install --upgrade pip
`
sudo apt-get install libfreetype6-dev
### Rstudio server


```
sudo apt-get install gdebi-core
wget https://download2.rstudio.org/rstudio-server-1.0.153-amd64.deb
sudo gdebi rstudio-server-1.0.153-amd64.deb
```

## Bioinformatic Packages

### seqtk
```
sudo apt install seqtk
```

### SRA Toolkit

We'll selectively install a couple of
[SRA Toolkit](http://ncbi.github.io/sra-tools/) commands (the rest will be
accessible from the `/usr/local/prg/sratoolkit.2.8.2-1-ubuntu64/bin/`, or
similar, directory):

```
curl -o /tmp/sratoolkit.tar.gz \
  -L http://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/2.8.2-1/sratoolkit.2.8.2-1-ubuntu64.tar.gz
sudo tar -xzf /tmp/sratoolkit.tar.gz -C /usr/local/prg/
sudo ln -s \
  /usr/local/prg/sratoolkit.2.8.2-1-ubuntu64/bin/{fastq-dump,prefetch} \
  /usr/local/bin/
rm /tmp/sratoolkit.tar.gz
```


## to get R package rgl working (requirement for iRF package)

```
sudo apt-get install xorg
sudo apt-get install libx11-dev
sudo apt-get install libglu1-mesa-dev
sudo apt-get install libfreetype6-dev
```

