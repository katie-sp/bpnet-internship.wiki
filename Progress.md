* Modified DataLoader from Alex's code to use multiple workers - drastically cut down time spent training/evaluation BPNet models ([notebook](https://github.com/katie-sp/bpnet-internship/blob/ae856bae349563f9644e8439836769b9f78a1260/train_model_modified_dataloader.ipynb))\
![Data loading time for original and modified code](https://github.com/katie-sp/bpnet-internship/blob/eee9f03ad4176150be426e20f96a2c4cde6bc482/wiki-images/dataloading_times.png)
* Created a multi-task DataLoader and evaluated it on SPI1 and GATA2 data by training on various permutations of train, val, and test data for both single- and multi-task models. See **multitask_profile_model_example** folder and, specifically, [this Jupyter notebook](https://github.com/katie-sp/bpnet-internship/blob/d03d24a91fe3481c194f19b42e3864fcf820ed49/multitask_profile_model_example/performance_evaluation.ipynb)
* Verified code works in three ways:
  1. Calculated various [metrics](https://docs.google.com/spreadsheets/d/1BXC8yY809Zoo6NIPjypzYnx0Rv2m0Gq8Ni-azA7H0M4/edit?usp=sharing) and confirmed similarity between single- and multi-task code
  2. Plotted true vs predicted [profiles](https://docs.google.com/document/d/19mcSTNfLnifzSDvpdVqZNuh4C46ma9FdeRdtKBrhXV4/edit)
  3. Computed and [visualized](https://docs.google.com/document/d/1D4rh1AwU0LDUqoQqoCiZKGF6g_NckDsJRid0UL3caaU/edit?usp=sharing) importance scores with DeepSHAP and verified that I see expected motifs for GATA2 and SPI1 (roughly GATAA and GGAAGTG, respectively)
* Processed CTCF and FOSL2 ChIP-seq and CUT&RUN BAM files to BigWigs and plotted fragment length for CUT&RUN data
* Trained single-task models on CTCF and FOSL2 ChIP-seq data with good [metrics](INSERT LINK), nice true vs pred [profile examples](INSERT LINK), and great TF-MoDISco [motif results](INSERT LINK)
  
