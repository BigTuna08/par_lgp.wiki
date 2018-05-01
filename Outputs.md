# Output Files  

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

# Analysis  


* Operate on condition root folder 
  * get_ave_feat_distr(c_folder): Returns a matrix, each row is a feature, each column a timestep 
  * get_ave_map_diff(c_folder): Returns a matrix containing the average difference between training and cross validation for each map cell.
  * get_rel_feat_distr.m  
  * hm_diff.m  

* On folders containing individual iter_fold files 
  * get_folder_ave.m  

* Over time 
  * plot_all_runs.m  
  * plot_ave.m  
  * plot_diff.m  
  * plot_distr.m  
  * plot_single_run.m  

* Single file
  * get_test_cv_map_diff.m  
  * hm_file.m  

* hm_folder_ave.m  
* hm_matrix.m  

* test_ave.m



