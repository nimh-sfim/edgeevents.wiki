How to get results in paper
----------------------------

Alright folks -- so you have read the paper and how you'd like to see how we arrived at the results. Below I'll describe the scripts that need to be run (which are in the `scripts` directory) to process the fMRI data and make the contents of the figures (which are ultimately compiled in Adobe Illustrator). 

`N.B.` All the places where I use 'spk' or 'spike' is just shorthand -- in the paper we refer to these phenomena as 'events' and I think it is a better (but far from perfect) way of describing these things. These high-amplitude moments should not be mistaken for neuronal spiking, as we are observing the brain waaaay too coarsely to see actual spiking.  

#### 0. run some simulations
`sim_hrf_events.m` Here you'll find the simulations of node-activities that we use to analyze event shapes and sizes. This script also makes the contents for **Figure 2** in the paper. 

#### 1. making the edge event data
`pick_inital_spk_thr.m` This is the script where the event threshold is chosen. we pick the threshold that, across subjects, produces event count matrices that are most similar to FC matrices. 

`make_spike_length_data.m` in this script, the data that records how long events are, in each subject. Later on in the script, the contents of **Figure 5** are made.

`make_sim_spike_lens3.m` This script makes a bunch of simulated data, based on phase randomization, which we take the events from. This will be useful for statistical comparisons. 

#### 2. edge events and FC
`make_count_n_corr.m` This is the script that collates the event data to do the analyses and visualizations from **Figures 3 & 4**. In this script, we make the mean FC, event counts, and event duration matrices and intercompare them, along with compare the event count and duration map with external maps. 

`make_spike_conn.m` Gather the data to differentiate event counts based on short, intermediate, long distinction and make data to populate **Figure 6**. 

#### 3. Edge events in time
`spike_slope_analy.m` This is the script that does the analyses for **Figure 7**. 

#### 4. Really long edge events
`longest_edges_analy.m` This is the script that analyzes the events that are greater than 10 seconds and makes the contents of **Figure 8**.

#### 5. Extra Extras
`corr_rss_w_*.m` These scripts compare edge event expression with various signals across time, and with lags in time

`make_autocorr_dat.m`, `make_pspect_data.m`, `make_variability_dat.m` These are scripts that derive various maps and data for points of comparison in the paper; mostly part of the supplemental analyses. 

`surr_testing_edgevals.m` Runs surrogate data comparison to figure out which event counts are statistically surprising. 

For the curious, the folder `extra_ish` has lots of other MATLAB scripts of various angles we explored, plus a ton of data dead ends. 

