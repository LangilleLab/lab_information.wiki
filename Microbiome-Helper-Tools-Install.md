See the commands below for how to install the resources included with the Microbiome Helper VBox on a fresh Ubuntu 16.04.2 server. These commands will be updated over time as new resources are added.

Note that the versions aren't necessarily the most recent, but were when these commands were run.

This could be a useful resource to link to for users installing the microbiome helper tools themselves.

## PICRUSt (v1.1.1)

First installed required python packages with _pip_:

### h5py (v2.7.0) and numpy (v1.13.1)

Note that numpy is installed automatically with the below command.

`
pip install h5py
`

### Downloaded latest PICRUSt release, untar/gunzip, remove gzipped file, enter directory.

```
wget https://github.com/picrust/picrust/releases/download/1.1.1/picrust-1.1.1.tar.gz  
tar -zxvf picrust-1.1.1.tar.gz  
rm picrust-1.1.1.tar.gz  
cd picrust-1.1.1  
```

### Place pre-calculated files in picrust/data

At this stage one would usually download the pre-calculated files of interest from the [PICRUSt website](http://picrust.github.io/picrust/picrust_precalculated_files.html#id1) e.g. with _wget_. I had previously downloaded these files and placed them in our scratch data folder (which is specific to our server) so instead I created symbolic links to these files.

First I entered picrust/data:

`
cd picrust/data
`

Then made symbolic links to the pre-calculated tables of counts:
```
ln -s /scratch/db/picrust_precalculated_v1.1.1/13_5/16S_13_5_precalculated.tab.gz $PWD/16S_13_5_precalculated.tab.gz
ln -s /scratch/db/picrust_precalculated_v1.1.1/13_5/ko_13_5_precalculated.tab.gz $PWD/ko_13_5_precalculated.tab.gz
ln -s /scratch/db/picrust_precalculated_v1.1.1/13_5/cog_13_5_precalculated.tab.gz $PWD/cog_13_5_precalculated.tab.gz
ln -s /scratch/db/picrust_precalculated_v1.1.1/13_5/rfam_13_5_precalculated.tab.gz $PWD/rfam_13_5_precalculated.tab.gz
```

And also to the pre-calculated tables of variances so that confidence intervals can be calculated:

```
ln -s /scratch/db/picrust_precalculated_v1.1.1/13_5/variances/16S_13_5_precalculated_variances.tab.gz $PWD/16S_13_5_precalculated_variances.tab.gz
ln -s /scratch/db/picrust_precalculated_v1.1.1/13_5/variances/cog_13_5_precalculated_variances.tab.gz $PWD/cog_13_5_precalculated_variances.tab.gz
ln -s /scratch/db/picrust_precalculated_v1.1.1/13_5/variances/ko_13_5_precalculated_variances.tab.gz $PWD/ko_13_5_precalculated_variances.tab.gz
ln -s /scratch/db/picrust_precalculated_v1.1.1/13_5/variances/rfam_13_5_precalculated_variances.tab.gz $PWD/rfam_13_5_precalculated_variances.tab.gz
```

### Run pip to install PICRUSt

Finally to install PICRUSt I navigated to the folder containing setup.py and ran _pip install_.

```
cd ../..
pip install
```

### Other PICRUSt dependencies automatically installed:
* biom-format (v2.1.6)
* click (v6.7)
* cogent (v1.5.3)
* future (v0.16.0)
* scipy (v0.19.1)
* pandas (v.0.19.2)
* pyqi (v0.3.2)
* pytz (v2017)
* python_dateutil (v2.6.1)

## R (v3.4.1)
There are good instructions here for how to install R on ubuntu 16.04: https://www.digitalocean.com/community/tutorials/how-to-install-r-on-ubuntu-16-04-2

### Add external repository maintained by R community:

```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E298A3A825C0D65DFD57CBB651716619E084DAB9
sudo add-apt-repository 'deb [arch=amd64,i386] https://cran.rstudio.com/bin/linux/ubuntu xenial/'
sudo apt-get update
```

I was missing the add-apt-repository command and had to install _software-properties-common_ to fix this problem:

`
sudo apt-get install software-properties-common
`

### Install R with apt-get.

`
sudo apt-get install r-base
`

R packages can be installed within an R environment by starting the program with _sudo -i R_ so that they will be installed globally.

### Install ape (v4.1) in R

Start R environment as root and install.

```
sudo -i R
install.package("ape") # In R environment
```
