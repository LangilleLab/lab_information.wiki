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

### Downloaded latest PICRUSt release.

`
wget https://github.com/picrust/picrust/releases/download/1.1.1/picrust-1.1.1.tar.gz
tar -zxvf picrust-1.1.1.tar.gz
rm picrust-1.1.1.tar.gz
cd picrust-1.1.1
`
