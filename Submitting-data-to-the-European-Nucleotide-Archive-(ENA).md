There are clear instructions for how to upload data to ENA [here](http://ena-docs.readthedocs.io/en/latest/interactive.html).

For environmental/metagenomic data you can find the appropriate taxid you can use [here](http://www.ebi.ac.uk/ena/data/view/Taxon:408169) (e.g. the "human gut metagenome" is 408170 or "human saliva metagenome" is 1679718) by exploring the "Tax tree". (There are guidelines on the "Environmental" taxonomy [here](https://ena-docs.readthedocs.io/en/latest/faq/taxonomy.html).

Aspera is a fast way to upload data to ENA (see description [here](http://www.ebi.ac.uk/ena/submit/uploading-data-files#aspera)). Note that you will need to install this program for your **local** user by downloading it from [here](http://downloads.asperasoft.com/connect2/) (change the version to linux if you want to upload from Kronos or Vulcan).

You must do things in a particular order for ENA:
* First, you will need to create an account and then register a study.
* Next, you need to register your samples. It can be very picky about the fields, so I recommend using the "Download spreadsheet to register samples" option. For human-associated studies, you will want to pick "Environmental checklists" > "GSC MIxS human associated"/e.g. "GSC MIxS human oral".  You should copy all of your sample names into this sheet, and fill out the other data columns. For some of these, what you fill in will need to be in a specific format (you can see this in the fields that you can check/uncheck when downloading the spreadsheet). If you are giving a date range that "/" between the dates seems to work (e.g. "2009/2015"), but not a colon. You can also add additional metadata fields to this sheet. Save this and then click "Upload filled spreadsheet to register samples". 
* After this, you'll want to upload the files. You can see more information on this [here](https://ena-docs.readthedocs.io/en/latest/submit/fileprep/upload.html#using-aspera-ascp-command-line-program). But basically, you can install the Aspera CLI with conda: ```conda install hcc::aspera-cli```. And then you just need to upload your sequencing files, e.g.: ```ascp -QT -L- sequences_for_upload_Jan2024/* Webin-62113@webin.ebi.ac.uk:.``` (it will prompt you to enter your password). These will take a while to be fully visible, but you can check the "Run Files Report" page and filter to Active/Completed to see as files are added to the permanent archive. You can also use `lftp`, as described [here](https://ena-docs.readthedocs.io/en/latest/submit/fileprep/upload.html#using-aspera-ascp-command-line-program).
* Next, you'll want to get the read submission spreadsheet and fill this in. These fields should be fairly self-explanatory, but for some of them you will want to make sure that you are choosing from the allowed values. To do this, you will probably want to download the samples report, too, so that you can link your sample names ('alias') with the `ERSXXXXXXXX` names assigned. You will need to add in the md5sum's for each of your files. I have added a script at the bottom of this page that I used to do this as well as copying all sequence files that were actually used for a project to a new folder ready for upload.

Python script to get md5sum on a recursive basis. In this case, the forward and reverse reads are in `raw_data`, I have made a folder called `samples_for_upload` for the forward and reverse files to be added to, and I also needed to do an additional check because some samples were resequenced. 
```
import pandas as pd
import os
import hashlib

template = pd.read_csv('fastq2_template_1761314415065.tsv', sep='\t', header=1, index_col=3)
best_samples = []

for row in open('best_samples_list.txt', 'r'):
  best_samples.append(row.replace('\n', ''))
  
all_fastq_r1 = [f for f in os.listdir('raw_data') if 'R1' in f]
all_fastq_dict = {}

for fq in all_fastq_r1:
  all_fastq_dict[fq.split('_')[0]] = [fq, fq.replace('_R1', '_R2')]
  
count = 0
for row in template.index.values:
  for samp in best_samples:
    if row in samp:
      template.loc[row, 'forward_file_name'] = all_fastq_dict[samp][0]
      template.loc[row, 'reverse_file_name'] = all_fastq_dict[samp][1]
      os.system('cp raw_data/'+all_fastq_dict[samp][0]+' samples_for_upload/')
      os.system('cp raw_data/'+all_fastq_dict[samp][1]+' samples_for_upload/')
      md5_fwd = hashlib.md5(open('raw_data/'+all_fastq_dict[samp][0],'rb').read()).hexdigest()
      md5_rev = hashlib.md5(open('raw_data/'+all_fastq_dict[samp][1],'rb').read()).hexdigest()
      template.loc[row, 'forward_file_md5'] = md5_fwd
      template.loc[row, 'reverse_file_md5'] = md5_rev
      print(count, row, samp)
      count += 1
```