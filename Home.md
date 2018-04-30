Welcome to the par_lgp wiki!

par_lgp is a multi-thread genetic programming system, implemented in the Rust Programming Language, for performing computer simulations and experiments relating to machine learning and evolution.

# Getting Started 

To run the par_lgp system, you must have a current version of Rust installed on your computer. See the official [Rust Programming Language website](https://www.rust-lang.org/en-US/) to install Rust.

Note: Currently some of the parameters are set for a specific dataset I am working with, due to privacy concerns this dataset can not be made public. In the future I will add a publicly available dataset for anyone to use, and also make the system parameters so they can be more easily adjusted for other datasets. The dataset specific parameters can be found in the file src/params/dataset.rs, but it might not be obvious to others what they all do. 

Once Rust is installed (and you have a dataset), par_lgp can be run by opening a command prompt in the root directory, and running:
cargo run --release <output_folder_name> 

with optional args:  
-s : followed by list of cell_select_codes  
-c : followed by list of compare_codes  
-p : followed by initial population size  
-e : followed by total number of evaluations  
-i : followed by number of iterations to repeat for  
-m : followed by a message which is stored in a readme folder in the output folder, along with the configuration  

Example command:
cargo run --release outputs -i 10 -s 0 1 -c 0 1 2 -p 200000 -e 10000000 -m 'just a test'  
  
Creates the following configuration:  
select_cell_methods: [0, 1],  
compare_prog_methods: [0, 1, 2],  
initial_pop: 200000,  
total_evals: 10000000, 
n_iter: 10,  
out_folder: "results/newgood/raw",  
comment: "just a test"  


If any of these are not provided default values will be used. These defaults are mostly for testing, and may change often. For important experiments be sure to provide all information. Also the configuration used can be found in README file of the output folder.  

* [System Overview](overview)
* [Individual Programs Structure](Program-Structure)
* [Population Management](Population-Management)
* [Code Documentation](docs)
* [To-do list](todo)





