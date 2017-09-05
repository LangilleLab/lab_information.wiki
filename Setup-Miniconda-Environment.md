This page contains a quick example workflow for how to install Miniconda in your ```/home/$USER``` directory. Miniconda will install conda, Python, and their dependencies. Once this is installed you can quickly create conda environments, which will allow you to better manage which versions of packages are installed. Note that although conda is often thought of as a Python package manager it is actually able to manage which packages from any language are installed in an environment.

### Step 1: Download Miniconda
Fo to https://conda.io/miniconda.html and download the version that you need (likely Linux 64-bit Python 2.7). Note that Miniconda is the minimal version of Anaconda, which installs many packages that you may not find useful.

### Step 2: Run Installation Script
Move the ```sh``` script to the server where you want to install Miniconda and install by running:
```
bash Miniconda2-latest-Linux-x86_64.sh
```

You will then need to read and accept the license and then select where you want miniconda installed.

### Step 3: Add Miniconda binaries to your path (optional)
As mentioned above, Miniconda installs Python by default. If you would like to use this version of Python over the system-wide version then you can add the folder containing the binaries to the front of your $PATH variable. Note that if you add this folder to the beginning of your path then **you will no longer be using the system-wide Python by default**. 

Open your ```.profile``` file with a text editor like ```vim```.
```
vim $HOME/.profile
```

Add the path to the binaries to the list of folders to check that should look something like this:
```
PATH="$HOME/bin:$HOME/.local/bin:$PATH
```

### Usage Examples

To create a new conda environment you just need to use this command (which will install Python 2.7 only) named ```test```:
```
conda create --name test python=2.7 
```

Use this command to activate the environment:
```
source activate test
```

And this command to deactivate:

```
source deactivate
```

To remove an environment:
```
conda remove --name test --all
```
Once you're in an environment you can install packages either with ```conda``` or with ```pip```. 

### Additional Notes

* As mentioned above, Miniconda is a general package manager, not just for Python! For instance you can [install R packages in a conda environment easily as well](https://conda.io/docs/user-guide/tasks/use-r-with-conda.html).

* You can find an environment's installed programs and libraries where you installed Miniconda. For instance you can find Python packages here for the environment ```test:``` ```/path/to/miniconda2/envs/test/lib/python2.7/site-packages/```.

* You can create Python 3 environments even if you installed Miniconda 2. Miniconda 2 and 3 only differ by what Python version is installed in the "root" environment (i.e. with the initial install).