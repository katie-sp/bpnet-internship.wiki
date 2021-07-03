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
