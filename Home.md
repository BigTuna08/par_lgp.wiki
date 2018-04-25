Welcome to the par_lgp wiki!

* [Motivation](Home#1)
* [System Overview](Home#2)
* [Individual Programs](Home#3)
* [Population](Home#4)


# 1: Motivation

* Create a multi-thread Linear GP systems which can do parallelize fitness evaluations
* Reduce the number of system parameters researchers must manually choose
* Begin searching a lower dimensional search space of simpler solutions, and as time proceeds allow solutions to become more complex 

# 2: System Overview

This system is designed specifically for machine learning on a dataset with ~400 Samples and ~200 features, and should work well with other datasets of similar size. The immediate issue in using this code with larger datasets, is that a program in the current system is limited to using 256 in total. These may be designated as read-only input registers, or as read/write computation registers. In the future (if practical) I may extend it to be usable with larger datasets. 


# 3: Individual Programs

### 3.1 Overview
Programs in the par_lgp system are composed of 3 separate parts
* Computation Reg Flag (An integer 1..255, which determines the number of computation registers available to the program during its execution)
* Local Feature List (A list of integers, where each integer represents a feature in the Global Feature List  
* Instruction List (The sequence of instructions which the program executes)

# 4: Population
