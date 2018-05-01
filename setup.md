# Getting Started 

## Install Rust

To run the par_lgp system, you must have a current version of Rust installed on your computer. See the official [Rust Programming Language website](https://www.rust-lang.org/en-US/) to install Rust.

## Run par_lgp

Note: Currently some of the parameters are set for a specific dataset I am working with, due to privacy concerns this dataset can not be made public. In the future I will add a publicly available dataset for anyone to use, and also make the system parameters so they can be more easily adjusted for other datasets. The dataset specific parameters can be found in the file src/params/dataset.rs, but it might not be obvious to others what they all do. 

### Instructions 

Once Rust is installed (and you have a dataset), par_lgp can be run by opening a command prompt in the root directory, and running:
cargo run --release <output_folder_name> 

with optional additional arguments:  
-s : followed by list of cell_select_codes  
-c : followed by list of compare_codes  
-p : followed by initial population size  
-e : followed by total number of evaluations  
-i : followed by number of iterations to repeat for  
-m : followed by a message which is stored in a readme folder in the output folder, along with the configuration  

If any of these are not provided default values will be used. These defaults are mostly for testing, and may change often. For important experiments be sure to provide all information. Also the configuration used can be found in README file of the output folder.  

### Example 

Example command:
cargo run --release outputs -i 10 -s 0 1 -c 0 1 2 -p 200000 -e 10000000 -m 'just a test'  
  
Creates the following configuration:  
select_cell_methods: [0, 1],  
compare_prog_methods: [0, 1, 2],  
initial_pop: 200000,  
total_evals: 10000000, 
n_iter: 10,  
out_folder: "results/outputs/raw",  
comment: "just a test"  

What this means:
  * There are 6 experiment conditions (2 select cell methods X 3 compare program methods)  
  * Each condition is repeated 10 times (n_iter: 10)
  * During each iteration the experiment is performed 5 times, with different partitioning of the data into cross validation a 