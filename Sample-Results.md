Here are some of the resulting figures this system can produce. 


# Examining fitness 

Examples are using data contained in a condition root folder called 's0_c5'

s0: Map x-axis is number of computation registers and y-axis is absolute length of program. Values for both are 1..50  
c5: This is a variable penalty condition, with penalties for effective program length. The penalty for each effective instruction is equivalent to incorrectly classifying X additional samples, where X varies from 0 to 10 periodically.  

## Progress over time  
Built in logger tracks performance of all programs in population on both training and validation sets, at regular intervals. The length of logging intervals can be set in src/params/defaults.rs, by changing the LOG_FREQ constant. 


[[https://github.com/BigTuna08/par_lgp/blob/master/figs/training-ave-plot.png]]

[[https://github.com/BigTuna08/par_lgp/blob/master/figs/val-ave-plot.png]]

[[https://github.com/BigTuna08/par_lgp/blob/master/figs/diff-ave-plot.png]]


[[https://github.com/BigTuna08/par_lgp/blob/master/figs/training-ave-hm.png]]

[[https://github.com/BigTuna08/par_lgp/blob/master/figs/val-ave-hm.png]]

[[https://github.com/BigTuna08/par_lgp/blob/master/figs/diff-ave-hm.png]]