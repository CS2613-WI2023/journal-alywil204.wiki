## Syntax and Semantics

### Basics
To add comments in MATLAB, use a `%`.
In the MATLAB editor `%%` denotes a "section break" which breaks up your code visually and the editor allows you to run sections one at a time.

### Plotting

### Generated code
The MATLAB editor provides helpful windows for importing data, plotting, and more. These windows can often generate code to reproduce their result, improving programmer productivity by allowing you to click just a few buttons and add several lines of code to import a file into your program. The file import tool can handle cleaning rows with unreadable data, changing the delimiters for csv files, naming variables in tables, and more. 
All this is to say that for operations like importing matrices or tables from files, at least for simple use cases, the programmer does not need to remember syntax and semantics for reading files, as it is often easier to generate the code than write it.

## Supported Paradigms

### Types

### Functions

### Object-Orientedness

## Data Structures and Libraries

Representing data:
There are many ways to represent lists and multidimensional data in MATLAB. Under the hood, everything is a multi-dimensional array. The objects we typically work with are matrixes, cell arrays, and tables.

### Matrix
A matrix can be used to represent 2-D data or vectors, but must always be worked with as if it were 2-D. This can be a point of confusion when learning MATLAB. You must remember when using "size" that your matrix is always 2-D, so the result of size will be an array instead of a single value.
To create a matrix, use the following syntax:
```matlab
A = [1 2 3; 4 5 6]
```
If you need to pre-allocate a matrix, use `zeros`
```matlab
A = zeros(3, 3)
% |0 0 0|
% |0 0 0|
% |0 0 0|
```
A colon starts a new column, so the above produces the following matrix:
```
|1 2 3|
|4 5 6|
```
To index into a matrix, use parentheses, which is different from many languages:
```matlab
A(1, 2)
% 2
```
Thankfully if we have a vector, although the array is actually 2-D, we can index using just one subscript:
```matlab
A = [1;3;5]
% [1 3 5]
A(3)
% 5
```
This works whether the vector is a row vector or a column vector.
We mentioned the `size` method above. `size(A)` gives a vector of sizes of a matrix `A`. This is where you need to remember that if you have a column vector the size will be [n 1] and if you have a row vector the size will be [1 n].
[Reference](https://www.mathworks.com/help/matlab/learn_matlab/array-indexing.html)

### Table
A table is similar to a spreadsheet. This is a 2-D matrix of data with named columns. Tables can be used to create subtables. The `readtable` function allows the programmer to import data from a csv or spreadsheet file. A table printed to the console looks like this:
<br/>[[https://github.com/CS2613-WI2023/journal-alywil204/blob/main/images/Table.png]]
<br/>To create a subtable or select rows, use parentheses:
<br/>[[https://github.com/CS2613-WI2023/journal-alywil204/blob/main/images/subtable.png]]
<br/>To select just data as a matrix, use curly braces, as if indexing into a cell array (discussed in the next section):
<br/>[[https://github.com/CS2613-WI2023/journal-alywil204/blob/main/images/tabledata.png]]
<br/>And finally, to access one column as a column vector, you can use the . (dot) operator with the name of the column:
<br/>[[https://github.com/CS2613-WI2023/journal-alywil204/blob/main/images/tablecolumn.png]]

### Cell Arrays
If you need to store objects or mismatched types of variables, a cell array can be used.

### Toolboxes
Toolboxes provide extensions to MATLAB. For example, the Curve Fitting Toolbox. This toolbox can import data, and fit curves to the data using a multitude of regression algorithms. Then, it can generate code to reproduce a plot of the result so you can easily reproduce your result later, or run the code on different data sets.

## Under the Hood

### Workspaces

## Overall Impressions
An editor which can generate code is a huge boost to productivity for reading files and plotting data. MATLAB is designed for the use case of working with matrices, making it an optimal language for working with mathematical data. No extra libraries need to be imported to plot data as would be necessary in other languages.