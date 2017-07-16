# 1. Basic Operations
## 1.1 Mathematical
These are similar to python
## 1.2 Logical
* OR operator = `||`
* AND operator = `&&`
* The Bool `True` and `False` are `0` and `1` in octave

## 1.3 Matrices
* **3 X 2 matrix**: `A = [1 2; 3 4; 5 6;] ` The semicolon switches to a new row
* **Identity matrix**: `A = eye(3)` generates a 3 X 3 identity matrix
* **Range**: `V = 1:6` generates a vector with step size 1 starting from 1 and ending at 6
* **Custom step size range**: `V = 1:0.2:4` generates a vector with step size 0.2 starting from 1 and ending at 4
* **Random**: `B = rand(2,3)` generates a 2 X 3 matrix with random numbers
* **Gaussian or Normal**: `B = randn(3,3)` generates a 3 X 3 matrix of random numbers taken from Normal or Gaussian Distribution
* **Size of a matrix**: `sz = size(A)` returns the size of the matrix in the form a vector containing row and column values
* `B = size(sz)` - since size is in a vector form.
* **Number of Rows**: `size(A,1)` returns the number of rows in matrix A
* **Number of Columns**: `size(A,2)` returns the number of rows in matrix A
* **Length**: For a vector `V = [1,2,3,4,5]` the length is given by `length(V)`. For a matrix `A = [1 2; 3 4; 5 6;]` the `length(A)` returns size of the longest dimension i.e. `3` for column length.

## 1.4 Plotting
* **Histogram**: `hist(w, 30)` plots histogram of a vector `w` with bin size 30

# 2. Moving Data Around

## 2.1 File Systems
* **Current Working Directory**: `pwd`
* **Change directory**: `cd`
* **Loading file**: `load <filname.extension>` or `load ('filename.extension')`
* **Variables in current workspace**: `who` command lists all the variables that the available in Octave working memory. To get a more detailed view `whos` can be used.
* **Deleting vars**: `clear <varname>` clears the variable from the Octave working memory 
* **Saving file**: `save myfile.ext v` saves variable `v` in file `myfile.ext`. For saving a file in human readable format use `save hello.txt v -ascii` (saves as text file in ASCII)

## 2.2 Manipulating Data
* **Fetching data from matrix**: `A([1,3], :)`. The `:` refers to every element of A in the columns and `[1,3]` refers to both 1st and 3rd rows of the matrix `A`. Also, `A(2,:)` will return everything in the 2nd row and `A(:,2)` will return everything in the 2nd column
* **Assigning values**: `A(:,2) = [10; 11; 12;]` assigns the values `10`, `11` & `12` to the 2nd column of A matrix
* **Appending a column**: `A = [A, [101; 102; 103]]` appends a new column vector the right of matrix A
* `A(:)` puts all the elements of A in a single vector.
* **Concatenating Matrix**: `C = [A B]` concatenates matrices `A` and `B` in that order in the matrix `C`. `C = [A; B]` is used to put matrix on top of each other.

# 3. Computing on Data
* **Matrix Multiplication**: Two matrix can be multiplied by `A*. 
* **Element wise multiplication**: 
  * `A .* B`. This takes each element of `A` and multiplies it with corresponding elements of `B`. 
  * The `.` is used to denote element wise operations. So `A .^2` will square up each element of matrix `A`
  * For vector `V = [1; 2; 3]` the formula `1 ./ V` gives element wise inverse. This also works for matrices.
  * `v + 1`: Adds `1` to each element of matrix. An alternate way to do is to create a `ones` vector of `length(v)` and add it to `v` i.e. `v + ones(length(v), 1) 
  * `abs(v)`: Returns element wise absolute values of matrix `v`
  * `-v` gives negative of v
  
* **Transpose**: Transpose of `A` is given by `A'`
* **Maximum**: 
  * `max(v)` returns the maximum value in vector `v`.
  * `[val, ind] = max(v)`: returns max value and index of vector `v`
* **Comparison**:
  * `A < 3`: Compares each element of matrix `A` by 3 and returns boolean values
  * `find(a<3)`: Returns the `index` of each element of vector `a` that is less than `3`
 













