General discussion topics from meetings w/ Alex before June 17:
* ChIP-seq/ChIP-nexus, read alignment, and bias
* File formats, e.g. BigWig, BED, FASTA
* Jittering and reverse complement augmentation
* Positive vs negative strands and their importance (or lack thereof) in the context of BPNet

**July 2 Zoom meeting**:
* Clarified how statuses work (in the context of profile_performance script for multi-task performance evaluation)
* Looked at the metrics I found for single-task and multi-task training on SPI1 and GATA2 ([metrics spreadsheet](https://docs.google.com/spreadsheets/d/1BXC8yY809Zoo6NIPjypzYnx0Rv2m0Gq8Ni-azA7H0M4/edit?usp=sharing))
  * Alex found this interesting - I need to check my code to make sure the metrics are correct, and I can do this by training a model on GATA2 and one on SPI1, then plotting true vs pred counts for both tasks.
  * I could maybe talk to Jacob about my multi-task experimenting if I see more interesting results.
* Went over DeepLIFT/DeepSHAP and the basics of how it works and what it does. Alex sent me code for DeepSHAP.
* Clarified what controls are in ChIP-seq experiments. Alex said that we don't really _need_ controls, and especially for CUT&RUN we don't use them.

**July 7 Zoom meeting**:
* Met with Alex and Georgi to talk about ChIP-seq and CUT&RUN data
* Georgi explained all the data he has
* Thought about what data to use, probably will do CTCF and FOSL2

**July 12 Zoom meeting**:
* Met with Alex to go over data preparation
  * Alex explained how to get data from ENCODE, what FRiP score is, and how I'll do liftover from hg19 to hg38
  * I will get ChIP-seq data from ENCODE and CUT&RUN data from Georgi
* Decided what data to use: A549 CTCF and FOSL2 and maybe K562 GATA1

**July 26 Zoom meeting**:
* Finally, we got the data from Georgi!
* Met with Alex to discuss how to convert BAMs to BigWigs and what types of models I will train
  * I will train two single-task models on CTCF and FOSL2 ChIP-seq data
  * I will train two single-task models on CTCF and FOSL2 CUT&RUN data (without splitting by fragment length)
  * I will train two multi-task models on CTCF and FOSL2 CUT&RUN data (with two tasks being short and long fragments)
  * Potentially, I may train other multit-task models based on various combinations of length of CUT&RUN fragment or multi-tasking between ChIP-seq and CUT&RUN