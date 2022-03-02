March 2, 2022
* bootstrapping is not working because maxLik is getting stuck on some parameters sets or initial conditions. Tom will hard-code initial parameter values and check that this runs over bootstrap subsets.
* Tom will keep editing ms and push changes
* To bootstrap code, first run lines 1-88 in RunAll; this will run demography on full model. Set `boot.noDisp` to True to test local model only; change `boot.num` to set the number of iterations. For each bootstrapping session, then run lines 94-159.

Feb 16, 2022 meeting
* Trevor will check and run lambda-density bootstrap (local IPM) with SGT growth
* Trevor will check and run SIPM with SGT growth, make final figure of wavespeed density distribution
* Tom will check that code is written to update model selection with different data subsets
* Tom will finish writing methods, edit results, and edit discussion
* Tom will think about designing a perturbation analysis
* We will meet again on Mar 2 to discuss progress

April 18-19, 2021 (Trevor and Tom meeting)
* Trevor wrote that volume is elliptical but that is not what we did in the code. Should we update the code?
* survival of transplants -- add separate analysis in appendix
* include surviving transplants in the growth function
* add AIC table for model selection
* update vital rate figures (e.g., growth should show mean and SD effects)
* add switch to get a local IPM (e.g., for lambda vs density) -- Trevor will aim for Thursday

July 26, 2021: many of the above updates are done. the following (some old, some new) still need doing
* AIC model selection table
* transplant survival analysis in appendix 
* SGT growth function

August 14: SGT growth is done but figures need to be re-made (vital rates through wave speed)
* model selection and transplant analysis still needed