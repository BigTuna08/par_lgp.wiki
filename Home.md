Welcome to the par_lgp wiki!

* [Motivation](Home#1)
* [System Overview](Home#2)
* [Individual Programs](Home#3)
* [Population](Home#4)


# 1: Motivation

* Create a system which can be used to easily and quickly perform a variety of genetic programming experiments, particularly those focused on the evolution of diversity . 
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


## 3.1 Program Instructions

Program instructions in this system are composed of 4 bytes. The 4 bytes are labeled:
* dest (value representing a register with write permission [ie. computation register]) 
* op (value representing the operation to perform)
* src1 (value representing a readable register [ie. computation or feature register])
* src2 (value representing a readable register [ie. computation or feature register])

There are two types of instructions
* register transfer 
* branching
 
### 3.1.1 Register Transfer Instructions
These instructions have the form 
dest = op(src1, src2)

The current list of register transfer ops and their codes (this may change/ be expanded in the future)   
0 - add  // R[dest] <- R[src1] + R[src2]   
1 - sub  // R[dest] <- R[src1] - R[src2]   
2 - mult // R[dest] <- R[src1] * R[src2]   
3 - pdiv // IF(src2 != 0) THEN  R[dest] <- R[src1] / R[src2] ELSE R[dest] <- R[src1]   
4 - pow  // R[dest] <- R[src1] <raised to the exponent of> R[src2]   
5 - log  // R[dest] <- <log with base R[src2]> of R[src1]    

### 3.1.2 Branching Instructions
These instruction do not assign values to registers, instead they determine if the program should execute or skip the next instruction. Currently there are 2 branching instructions in the operator set, this may be expanded in the future.

The current list of branching ops and their codes (this may change/ be expanded in the future)  
6 - bip // (branch if positive) Skip next instruction if R[src1] > 0  
7 - big // (branch if greater) Skip next instruction if R[src1] > R[src2]    


## 3.2 Mutational Operators  

Currently the mutation system is fairly basic, as it was one of the first aspects of the system implemented.  

The current systems contains a simple micro mutation operator, and 7 macro mutation operators.  


### 3.2.1 Mutations  
To produce an offspring from an existing program, one of the mutation operators is applied to a random member of the current population. System is biased to select the micro operator more often than the marco operators. No experimentation has been done yet to determine if this is the best way to do mutations, this will be done in the future. 

Currently the system selects the mutation operator by generating a random number in 0..25. If the number is in 0..7, one of the 7 marco mutations is selected, otherwise the micro mutation is selected. Again the justification for this is just that is was very easy to implement, and the system was able to produce good results with it, but this will be changed eventually.

#### 3.2.1.1 Micro Mutations


#### 3.2.1.1 Macro Mutations

The macro mutations in this system can be classified into 2 types, instruction mutations and meta mutations. Instruction mutations operate only on a programs instructions sequence, whereas meta mutations operate on a programs metadata, which control which features the program takes as input, and the number of computation registers available during execution. 

* Instruction Mutations
  * **Insert Instruction:** Inserts random instructions to programs instruction sequence. The contents of the new instruction are based on the programs metadata.
  * **Delete Instruction:** Deletes random instructions from programs instruction sequence. 

* Meta Mutations
  * **Insert Computation Register:** Add one to the number of available computation registers in a programs metadata. [Currently this mutation does not affect any current instructions in the instruction set, and the inserted computation register will not be effective until activated by another mutation. This was chosen just because it was simple to implement, and in the future other variations will be tried]
  * **Delete Computation Register:** Subtract one from the number of available computation registers. Produces side effect of deleting all instructions which reference the deleted register. [Again this was just implemented for simplicity, and in the future smarter variations may be explored, such as trying the redistribute the computational load of the deleted register to others, or allowing the instructions referencing the deleted register to remain in the program as artifacts. Also this is currently limited to only deleting the last register added.] 
  * **Insert Feature:** Choose a random feature from the Global Feature Set not currently in the programs Local Feature Set, and add it to the local set. [Same notes apply to insert computation register].
  * **Delete Feature:** Removes the last feature added to the feature set.  [The choice to do last feature instead of random feature was made because removing last was easier to implement, in the future random deletion will be enabled]. [Also same notes apply to delete computation register].
  * **Swap Feature:** Replace a feature from a programs Local feature set with a random new feature from the global set. 

### 3.2.2 Crossover
Currently crossover has not yet been implemented in this system. This will be implemented in the future. 

# 4: Population

Currently this system only has one population model, based on the MAP-Elites algorithm 
by [Jean-Baptiste Mouret](https://members.loria.fr/JBMouret/) and [Jeff Clune](http://jeffclune.com/index.html).
([See their paper describing the algorithm here)](https://arxiv.org/abs/1504.04909).  

In the future this system will be extended to support both traditional generational and steady-state population models. 

