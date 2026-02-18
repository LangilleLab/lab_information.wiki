As of ~the end of 2025, Robyn has been setting up shared environments on both kronos and vulcan for all users. To start using these, all you need to do is run the following:
```
source /opt/anaconda3/bin/activate
conda init
```

And then close and reopen your shell (terminal). 

If you now run ```conda info --envs```, you should see a print out of all available environments in ```/opt/anaconda3/```. If you wish to see these before switching to this, you can just run ```ls /opt/anaconda3/envs/```.

If you have requests for environments/programs to be added please let Robyn know via Slack. 

You can see details of how these have been installed and what is included in each environment on the Microbiome Helper 2 page [here](https://github.com/LangilleLab/microbiome_helper/wiki/Microbiome-Helper-2-Setting-up-environments-for-analysis#setup-on-our-langille-lab-servers). 

For anyone not wanting to install new environments directly into the shared space you could easily still do this by just specifying an install location for your environment to be in your old conda area (for me this is ```/home/robyn/anaconda3/envs/```). This means that conda tracks the environment by its path and not by its name, e.g.:
```conda create --prefix ./path/to/your/env_name```.