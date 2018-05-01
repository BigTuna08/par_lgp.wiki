Here are some of the resulting figures this system can produce. 

Examples are using data contained in a condition root folder called 's0_c5'. The meaning of these is below, as well as experiment set up.  

* select_cell_method: 0,  
* compare_prog_method: 5,  
* initial_pop: 1000000,  
* total_evals: 50000000,  
* n_iter: 5,  


s0 (select method 0): Map x-axis is number of computation registers and y-axis is absolute length of program. Values for both are 1..50  
 
c5 (compare method 5) : This is a variable penalty condition, with penalties for effective program length. The penalty for each effective instruction is equivalent to incorrectly classifying X additional samples, where X varies from 0 to 10 periodically. 

* Generally these results can be organized into these categories  
  * [Fitness](Sample-Results#1-examining-fitness)
  * [Complexity](Sample-Results#2-complexity-over-time) 
  * [Diversity](Sample-Results#3-diversity-of-populations)

# 1: Examining fitness 
## Fitness over time  
Built in logger tracks performance of all programs in population on both training and validation sets, at regular intervals. The length of logging intervals can be set in src/params/defaults.rs, by changing the LOG_FREQ constant. 


[[https://github.com/BigTuna08/par_lgp/blob/master/figs/training-ave-plot.png]]

[[https://github.com/BigTuna08/par_lgp/blob/master/figs/val-ave-plot.png]]

[[https://github.com/BigTuna08/par_lgp/blob/master/figs/diff-ave-plot.png]]

## Relationship between complexity factors, performance, and overfitting.

These 2D heat map visualizations are a great way to see how the complexity of the models impact performance. The first two maps show the performance of the best solutions at each level of complexity, for the training data (first heat map) and validation data (second heat map). The third map shows the average difference between training and validation scores, with higher differences indicating more overfitting. 

[[https://github.com/BigTuna08/par_lgp/blob/master/figs/training-ave-hm.png]]
This is the average performance of programs on **test** data- for each cell in the map- after at termination of each fold/iteration. 

[[https://github.com/BigTuna08/par_lgp/blob/master/figs/val-ave-hm.png]]
This is the average performance of programs on **validation** data- for each cell in the map- after at termination of each fold/iteration. 


[[https://github.com/BigTuna08/par_lgp/blob/master/figs/diff-ave-hm.png]]
This is the average difference between performance of programs on the test data and their performance on the validation data- for each cell in the map- after at termination of each fold/iteration. Higher positive values represent bigger differences between training and validation scores, implying more overfitting is happening. 

# 2: Complexity over time  
In this system, 3 main factors contribute to program complexity.
* Number of Effective Features
* Number of Effective Instructions 
* Number of Effective Computation Registers

The 2D maps can be useful for examining how these factors impact performance. We can also track these quantities over time, and observe how factors (such as fitness penalties) affect them. 

[[https://github.com/BigTuna08/par_lgp/blob/master/figs/ave-eff-feats.png]]
The average number of effective features used by programs in the population, over time. An interesting thing to note from this figure is that the periodic penalty to effective length also causes the number of effective features to oscillate periodically. It is also interesting to note this oscillation does not have much if any impact on the fitness values during testing or validation. This is an interesting relationship which will be explored more in the future. An interesting future experiment may look at what happens when a bonus is given for effective features and a penalty for effective length. 

[[https://github.com/BigTuna08/par_lgp/blob/master/figs/ave-eff-len.png]]
The average number of effective length of programs in the population, over time.

# 3: Diversity of populations 

Because we trying to learn information about the dataset, it is beneficial if we can find a diverse set of models which fit our data, but are fundamentally different from one another. The most simplest and most straightforward way to tell how different the models contained in a population are, is by comparing the effective features which they use. As such, for the time being, most of the stuff here focuses on diversity in terms of effective features. 

[[https://github.com/BigTuna08/par_lgp/blob/master/figs/ave-pop-eff-feats.png]]
This figure shows the average number of unique effective features in the population over time. A feature is effective in the population if it is an effective feature of at least 1 program.

[[https://github.com/BigTuna08/par_lgp/blob/master/figs/pop-eff-feats-distr.png]]
This figure shows the average relative distribution of features amongst members of the population, at the time of termination (these figures can be made at any time set, not just the last).  
This is created by first counting the total number programs which use each feature as an effective feature, at a specific time step, for all runs, then dividing the number of occurrences of each by the total number of effective feature occurrences.  
An interesting finding from this figure is that even though a large number of evaluation was used (50 Million), no features were completely eliminated from the population.

[[https://github.com/BigTuna08/par_lgp/blob/master/figs/pop-eff-feats-plot141.png]]

[[https://github.com/BigTuna08/par_lgp/blob/master/figs/pop-eff-feats-plot43.png]]