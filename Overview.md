
# System Overview

This system is designed to provide tools- based on genetic programming- for developing insights from raw numeric datasets. 

Some of the main things I wanted in this system  
* Fast execution
  * Ability to run experiments for a large number of generations (> 1 Billion) 
  * Quickly test many different ideas
* Summary tools for understanding data
  * Ability to generate figures / summary data easily
  * Ability for researchers to ask their own questions
* Ability to produce diverse set of models 


This system is designed specifically a dataset with ~400 Samples and ~200 features, and should work well with other datasets of similar size. In the future it may be extended to work with larger scale datasets, but this is not an immediate priority. 

# Motivation  

It is my hope that researchers will be able to use this system with their datasets, to quickly get information about anything that pops into their head as '... I wonder what would happen if I did X ". 

Here are some questions that have been on my mind

* how does the relationship between training/validation change, as more generations are added?
  * does overfitting increase / decrease ?
  * what can we do to change this?

* how is program length related to 
  * performance 
  * overfitting

* how can we produce a diverse set of models with strong performance? 
  * diversity promotion
  * what effect does this have on performance

* what effects do fitness penalties / bonuses have on overfitting & performance?
  * for factors such as number of features and program lenght
  * diff between fixed, variable & period  

* how do the complexity of the models produced relate to 
  * performance 
  * overfitting 


