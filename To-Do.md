* Need to modify DataLoader to be able to load target profiles for multiple tasks ** EDIT 07/01/2021: DONE **
* Use DeepSHAP to visualize importance scores - try to see motifs? ** EDIT 07/11/2021 DONE **
* Clean ChIP-seq and CUT&RUN data ** long done **

### January 2022
Things to do first:
* Generate browser sessions with the observed and predicted profiles, profile and count DeepSHAP tracks, profile and count motif instance calls, and peak BEDs
  * We'll basically need BigWigs for the profiles and DeepSHAP tracks, and .bb files for the motif instance calls and peak BEDs
* Check the peak resolution between ChIP-seq and CUT&RUN
  * If you look at the binding footprint (the blue and orange peaks that you see in the view_tfmodisco_results notebooks), do the footprints look narrower for CUT&RUN than ChIP-seq? Or is there not really a difference?
* Check the peak overlap between ChIP-seq and CUT&RUN
  * How often do the peaks overlap each other? How often are they unique?
  * This is where to break out bedtools intersect

Things to do next:
* We saw that for CTCF CUT&RUN (profile head), the TA motif was less common in the multi-task model than the single-task model; why is that?
  * If you look at examples of the seqlets under these motifs (also the view_tfmodisco_results notebook), does it look like the TA motif was getting clustered under the main CTCF motif?
* What do the motif hit counts look like?
* Compare the motifs (the CWMs and hCWMs) and motif instance calls differ between CUT&RUN and ChIP-seq, and between the two fragment-length tasks in CUT&RUN
  * How do the motifs differ? Is there a significant difference in the core sequence preference? The flanks?
  * How do the motif instance calls differ? Compare the distribution of the motif instance calls and see if there's a difference that can be explained by:
    * Overlap with DNase-seq peaks
    * Overlap with ATAC-seq peaks
    * Correlation with ATAC-seq fragment lengths
    * Overlap with MNase-seq peaks or chemical mapping peaks
    * Overlap with H3K27ac or H3K4me3 (histone marks)
* Compare the different peaks that are unique to ChIP-seq, unique to CUT&RUN, or shared by both
  * Is there a difference in these peaks in terms of which motifs have hits?
  * Is there a correlation of these unique/shared peaks with other genomic features (i.e. DNase-seq, ATAC-seq, MNase-seq, etc., like above)?
  * The goal here is to try and explain the reason why ChIP-seq and CUT&RUN don't have perfectly identical peaks
* Compare the peaks where ChIP-seq and CUT&RUN share peaks, but have significantly different total counts
  * For the motifs in the count head, are there different motif hit distributions in these peaks?
  * Is there a correlation with other genomic features (like above)
* We saw some interesting composite motifs for the CTCF short-fragment task (profile head) (these were motifs which had CTCF but also some other motif next to it)
  * What is the distribution of these motifs like? Do they correlate with other genomic features (like above)? Do they lie in CUT&RUN-specific peaks?
* Eventually, we will also add in other TFs, like GATA1 and REST

Wishlist:
* If there's time and energy, we could also try training models that learn specifically to predict (from sequence) the difference between ChIP-seq and CUT&RUN profiles, such as here: https://github.com/kundajelab/gata1_mutant_profile_models/blob/master/src/model/train_profile_transfer_model.py