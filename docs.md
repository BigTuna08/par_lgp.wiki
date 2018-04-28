The par_lgp system is implemented using the Rust Programming Language.  

Rust was chosen because it offers similar performance to C++, while also providing better memory safety and improved tools for concurrency. In addition it has been "most loved programming language" in the Stack Overflow Developer Survey in 2016, 2017 and 2018, and it is a language I find enjoyable to program in. 



See the official [Rust Programming Language website](https://www.rust-lang.org/en-US/) for more information and to install Rust.  

There is also a great open source book available for learning the basics of Rust [here](https://doc.rust-lang.org/book/second-edition/index.html)


The documentation for this system is broken down into different modules, and documentation quality/existence may vary by module. 

* [evo_sys](evo_sys): Code for evolution system, including populations, programs.
* [experiments](experiments): Currently has code for performing single or multi trial five fold cross validation experiments. 
* [threading](threading): Code related to concurrent fitness evaluations. (This module could probably be written much better, it was my first time using threads. It does seem to work well though, so improving this is not super high priority)
* [dataMgmt](dataMgmt): Code relating to managing data. Contains code for loading and partitioning dataset, as well as logging data generated during execution.
