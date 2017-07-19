# 1. Basic Operations
## 1.1 Mathematical
These are similar to python
## 1.2 Logical
* OR operator = `||`
* AND operator = `&&`
* The Bool `True` and `False` are `0` and `1` in octave

## 1.3 Matrices
* **3 X 2 matrix**: `A = [1 2; 3 4; 5 6;] ` The semicolon switches to a new row
* **Identity matrix**: 
  * `A = eye(3)` generates a 3 X 3 identity matrix. 
  * `A = flipud(eye(3))`creates a 3 X 3 matrix with the other diagonal elements as `1`. This basically flips up the matrix. 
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
  * **Column wise Maximum**: `max(A, [], 1)` returns the maximum value in each column of matrix `A`
  * **Row wise Maximum**: `max(A, [], 2)` returns the maximum value by comparing each value in matrix `A`
  * **Maximum element of matrix**: `max(max(A))` returns the maximum value in matrix `A`. Alternatively, you can convert `A` into a vector and find the maximum value i.e. `max(A(:))`.
* **Comparison**:
  * `A < 3`: Compares each element of matrix `A` by 3 and returns boolean values
  * `find(a < 3)`: Returns the `index` of each element of vector `a` that is less than `3`
  * `[r, c] = find(A >= 7)`: Returns the row number and column number in `r` and `c` respectively if it is `>= 7`
* **Operators** 
  * `sum(a)`: returns the sum of elements of vector `a`. For a matrix `A` the `sum(A, 1)` gives sum of each column and `sum(A,2)` gives the sum of each row. 
  * `prod(a)`: Returns the product of each element in vector `a`
  * `floor(a)`: Rounds down each value of vector `a`
  * `ceil(a)`: Rounds up each value of vector `a`
* **Inverse of Matrix**: `pinv(A)` stands for psuedo inverse
 
# 4. Plotting the data

* `plot(x,y, 'r')` - basic `x` and `y` plot. `r` stands for the color of the plot.
* `hold on;` - Plot new figures on top of the old ones.
* **X label**: `xlabel('my xlabel')` 
* **Y label**: `ylabel('my y label')`
* **Title**: `title('my plot')` 
* `close` removes the figure
* **Multiple figures**: `figure(1); plot(x1,y1);` and `figure(2); plot(x2,y2);` opens two figures 1 and 2 respectively.
* **Subplotting**: `subplot(1,2,1)` divides the figure into 1 x 2 grid and accesses the first element. Now use  `plot(x1,y1)`. For 2nd element use `subplot(1,2,2)` and plot `plot(x2,y2)`.
* **Changing axis**: `axis(0.5 1 -1 1)` changes the axis ranges with `x axes` ranging from `0.5` to `1` and `y axes` from `-1` to `1`
* `clf` clears the plot on the screen but does not close the window.

## 4.1 Colormaps
* `imagesc(A)` - plots the matrix a as the color map
* `imagesc(A), colorbar, colormap gray` - prints gray scale version of color map with a color scale on the right. These are three commands chained.

# 5. Control Statements

## 5.1 Loops
* **For Loop**: To return vector `v` with value `2^i` over each iteration.
```
for i=1:10, 
  v=2^i; 
end;
```

* **While Loop**: To return first five values of vector `v` as 100. 
```
i =1; 
while i<=5; 
v(i) = 100;
i = i+1; 
end;
```


# 6. Vectorization
use of vectorization results in simpler implementation and faster processing.

### Unvectorized implementation
```
prediction = 0
for j = 1:n+1,
   prediction = prediction + theta(j) * x(j)
end;
```
### Vectorized implementation 
```
prediction = theta' * X`
```
where `X` and `theta` are both vectors. The result is simpler implementation and improved efficiency.






