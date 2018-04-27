# Motivation

* Create a system which can be used to easily and quickly perform a variety of genetic programming experiments, particularly those focused on the evolution of diversity . 
* Create a multi-thread Linear GP systems which can do parallelize fitness evaluations
* Reduce the number of system parameters researchers must manually choose
* Begin searching a lower dimensional search space of simpler solutions, and as time proceeds allow solutions to become more complex 

# System Overview

This system is designed specifically for machine learning on a dataset with ~400 Samples and ~200 features, and should work well with other datasets of similar size. The immediate issue in using this code with larger datasets, is that a program in the current system is limited to using 256 in total. These may be designated as read-only input registers, or as read/write computation registers. In the future (if practical) I may extend it to be usable with larger datasets. 