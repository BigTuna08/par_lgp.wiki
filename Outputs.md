

* Maps (contains 2D representation of final population at the end of each iterations and fold)
  * test_fit_maps: % correct on the training data set 
  * cv_fit_maps: % correct on the cross validation data set 
* Stats over time (contain the min, max, average, and standard deviation of each quantity. Timestep for recording these can be set in src/params/defaults.rs using the LOG_FREQ variable to set the logger frequency.)
  * abs_len: data on absolute length of programs (this is the number of instructions the program has) 
  * eff_len: data on effective length of programs (the number instruction which affect the programs output) 
  * cv_fits: data on % correct on the cross validation data set of programs 
  * eff_feats: data on effective features of programs (the number of input features which affect a programs output)
  * test_fits: data on % correct on the training data set of programs 
* Other 
  * counts.txt: counts the #of unique effective features in the population
  * README.txt: contains experiment setup info 
  * feats: contains the frequency of each feature in the population over time, with seperate files for each fold and iteration.
  * genos: contains the effective instructions from the genomes in the population, with registers translated to features 

