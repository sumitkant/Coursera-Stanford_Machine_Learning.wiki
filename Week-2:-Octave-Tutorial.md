# Basic Operations
## Mathematical
These are similar to python
## Logical
* OR operator = `||`
* AND operator = `&&`
* The Bool `True` and `False` are `0` and `1` in octave

## Matrices
* **3 X 2 matrix**: `A = [1 2; 3 4; 5 6;] ` The semicolon switches to a new row
* **Identity matrix**: `A = eye(3)` generates a 3 X 3 identity matrix
* **Range**: `V = 1:6` generates a vector with step size 1 starting from 1 and ending at 6
* **Custom step size range**: `V = 1:0.2:4` generates a vector with step size 0.2 starting from 1 and ending at 4
* **Random**: `B = rand(2,3)` generates a 2 X 3 matrix with random numbers
* **Gaussian or Normal**: `B = randn(3,3)` generates a 3 X 3 matrix of random numbers taken from Normal or Gaussian 
Distribution
* **Size of a matrix**: `sz = size(A)` returns the size of the matrix in the form a vector containing row and column values
* `B = size(sz)` - since size is in a vector form.
* **Number of Rows**: `size(A,1)` returns the number of rows in matrix A
* **Number of Columns**: `size(A,2)` returns the number of rows in matrix A
* **Length**: For a vector `V = [1,2,3,4,5]` the length is given by `length(V)`. For a matrix `A = [1 2; 3 4; 5 6;]` the `length(A)` returns size of the longest dimension i.e. `3` for column length.

## Plotting
* **Histogram**: `hist(w, 30)` plots histogram of a vector `w` with bin size 30

# Moving Data Around

# File Systems

## File Systems
* **Current Working Directory**: `pwd`
* **Change directory**: `cd`
* **Loading file**: `load <filname.extension>` or `load ('filename.extension')`
* **Variables in current workspace**: `who` command lists all the variables that the available in Octave working memory. To get a more detailed view `whos` can be used.
* **Deleting vars**: `clear <varname>` clears the variable from the Octave working memory 
* **Saving file**: `save myfile.txt v` saves variable `v` in file `myfile.txt`