## Syntax and Semantics

### Basics

#### Comments

To add comments in MATLAB, use a `%`.
In the MATLAB editor `%%` denotes a "section break" which breaks up your code visually and the editor allows you to run sections one at a time.

#### Variables

Variables do not need to be declared. To assign a variable in the workspace, simply use `variable_name = <value>`.

#### Functions

MATLAB has two options for calling functions, function syntax and command syntax. Function syntax is the same as most other popular languages, where adding parentheses after the function name indicates calling the function, and variables can be passed withing the parentheses:
```matlab
x = abs(-4)
```
When a function returns multiple values, brackets can be used to save all the values to variables.
```matlab
[x, y] = function_that_returns_a_point();
```
In some languages, if we wrote `x = function_that_returns_a_point()`, `x` would be set to an array with two variables, however in matlab, `x` will be set to the first returned value, and all further values returned by the function will be discarded.
<br/>In command syntax, parentheses are not necessary, however all arguments will be interpreted as strings. For example
```matlab
save filname.txt
```
is equivalent to
```matlab
save("filename.txt")
```
Therefore command syntax can only be used when a function only takes string arguments. In addition, the function will not return a value. Instead it will set the `ans` variable in the workspace.
<br/>[MATLAB Documentation](https://www.mathworks.com/help/matlab/matlab_prog/command-vs-function-syntax.html)

#### Semi-colons

All statements run in an environment (in a script or in the console) will print their output to the console, unless a semi-colon is appended to the end of the statement.

### Basic Plotting

To plot a graph in matlab, we can use several `plot` functions.
```matlab
plot(X, Y, '-.b') % for X, Y data vectors. 
% The third argument is a line specification, which tells matlab the type of line, marker, and color to use.
scatter(X, Y)
pie(X)
```
To plot multiple data series on the same graph, use the `hold on` command after plotting the first. You can plot multiple series, then use `hold off` when you are done.
MATLAB provides many functions for changing attributes of the graph like labels and title.
```matlab
xlabel("X Axis")
ylabel("Y Axis")
title("Title")
```
A legend can be specified, which will label the data in the order they were added to the graph.
```matlab
legend(["Series 1", "Series 2", "Series 3"])
```

Use the `figure` command to start drawing on a new figure. The figure number can be specified in a function call `figure(n)` if you want to overwrite an existing figure or you want a particular number.

To plot multiple charts on the same figure, use the `tiledlayout(dim1, dim2)` function. Use  the `nexttile` command before drawing the first plot. After that, `nextile` will switch to the next tile.
<br/>[MATLAB Documentation - hold](https://www.mathworks.com/help/matlab/ref/hold.html#d124e676600)
<br/>[MATLAB Documentation - Types of Plots](https://www.mathworks.com/help/matlab/creating_plots/types-of-matlab-plots.html)
<br/>[MATLAB Documentation - figure](https://www.mathworks.com/help/matlab/ref/figure.html)
<br/>[MATLAB Documentation - Multiple plots on a figure](https://www.mathworks.com/help/mathttps://www.mathworks.com/help/matlab/ref/figure.html/creating_plots/combine-multiple-plots.html)

### Generated code

The MATLAB editor provides helpful windows for importing data, plotting, and more. These windows can often generate code to reproduce their result, improving programmer productivity by allowing you to click just a few buttons and add several lines of code to import a file into your program. The file import tool can handle cleaning rows with unreadable data, changing the delimiters for csv files, naming variables in tables, and more. 
All this is to say that for operations like importing matrices or tables from files, at least for simple use cases, the programmer does not need to remember syntax and semantics for reading files, as it is often easier to generate the code than write it.

## Supported Paradigms

MATLAB passes data to functions by reference instead of by value, so that functions do not modify the workspace. Therefore, functions in MATLAB will be pure functions without side effects.
[MATLAB Documentation](https://www.mathworks.com/help/matlab/matlab_prog/avoid-unnecessary-copies-of-data.html)

### Object Oriented Concepts

MATLAB supports object oriented programming. Classes can be defined with "properties", MATLAB's name for class variables, and methods, which are the functions the objects can execute. Constant properties can be defined, while normally MATLAB does not support constant variables, so this is a useful function of classes. Methods and properties can be public, protected, or private, similarly to Java's definition of these. MATLAB also shares Java's definition of static, that is functions that can be executed by referencing a class without instantiating an object of the class. Abstract methods can be defined, as well as abstract properties, whereas there is no equivalent to abstract properties in Java. Also unlike Java, MATLAB does support multiple inheritance, so a class can inherit from multiple different superclasses.

Summary:
| Java | MATLAB |
|---|---|
| Public, Protected, Private methods and fields | ✅ |
| Final | Sealed |
| Abstract Methods | ✅ |
| ❌ | Abstract Properties |
| Inheritance | ✅ |
| ❌ | Multiple Inheritance |
| Static methods and fields | ✅ |

[Kevin Murphy - MATLAB OOP Basics](https://www.cs.ubc.ca/~murphyk/Software/matlabTutorial/html/objectOriented.html)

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
<br/>[MATLAB Documentation](https://www.mathworks.com/help/matlab/learn_matlab/array-indexing.html)

### Table

A table is similar to a spreadsheet. This is a 2-D matrix of data with named columns. Tables can be used to create subtables. The `readtable` function allows the programmer to import data from a csv or spreadsheet file. I would recommend reading in data from a file using MATLAB's import feature to generate the code. A table printed to the console looks like this:
<br/>[[https://github.com/CS2613-WI2023/journal-alywil204/blob/main/images/Table.png]]
<br/>To create a subtable or select rows, use parentheses:
<br/>[[https://github.com/CS2613-WI2023/journal-alywil204/blob/main/images/subtable.png]]
<br/>To select just data as a matrix, use curly braces, as if indexing into a cell array (discussed in the next section):
<br/>[[https://github.com/CS2613-WI2023/journal-alywil204/blob/main/images/tabledata.png]]
<br/>And finally, to access one column as a column vector, you can use the . (dot) operator with the name of the column:
<br/>[[https://github.com/CS2613-WI2023/journal-alywil204/blob/main/images/tablecolumn.png]]
<br/>[MATLAB Documentation](https://www.mathworks.com/help/matlab/matlab_prog/access-data-in-a-table.html)

### Cell Arrays

If you need to store objects or mismatched types of variables, a cell array can be used. A cell array can be created similarly to a matrix, only using curly braces instead.
<br/>[[https://github.com/CS2613-WI2023/journal-alywil204/blob/main/images/cell_array.png]]
<br/>To pre-allocate an empty cell array, use `cell(dim1size, dim2size ...)`. It is often better to do this than setting new cell indexes dynamically as MATLAB will have to allocate new space each time, and will give a warning.
<br/>These arrays are indexed in the same way as tables. Parentheses select subsets of the array, while curly braces return a matrix of values from the array.

### Toolboxes

Toolboxes provide extensions to MATLAB. For example, the Curve Fitting Toolbox. This toolbox can import data, and fit curves to the data using a multitude of regression algorithms. Then, it can generate code to reproduce a plot of the result so you can easily reproduce your result later, or run the code on different data sets.

## Under the Hood

### Workspaces

MATLAB is a scripting language, so when variables are created using the = operator, whether through the console or by running a script in the MATLAB editor, the variable is added to the "workspace". So, all scripts run in the environment have access to the same variables through the workspace. For example, when a file is read and loaded into a variable, all scripts you have open can access the contents of the file through that variable. To clear the workspace, the `clear` command will be used. This will delete all variables. The workspace can also be saved using the `save(filename)` method. While it would likely be ideal to have save the script that generated the workspace data so that you can see where it came from and make changes if you find a bug later, if that type of insight into your data is not necessary, `load(filename)` can be used in a script to load the variables saved in a file from a previous session back into the program and continue from where you left off.
<br/>[javaTpoint](https://www.javatpoint.com/workspace-variables-and-functions-in-matlab)
<br/>[MATLAB Documentation](https://www.mathworks.com/help/matlab/ref/save.html)

## Overall Impressions

An editor which can generate code is a huge boost to productivity for reading files and plotting data. MATLAB is designed for the use case of working with matrices, making it an optimal language for working with mathematical data. No extra libraries need to be imported to plot data as would be necessary in other languages. The workspace save/load feature could be incredibly useful, although I believe that most of the time if you have a created a table by cleaning and manipulating some data, you want to have a script to recreate that table from the original data rather than simply save the table to a workspace file and reloading it later, as then you would lose the information about the process that you used to create the cleaned table.
As someone who typically uses object oriented languages, the object oriented features feel clunky and non-intuitive, with many strange errors popping up. I would recommend MATLAB mostly for scripting mathematical and matrix operations, which it is design and optimized for, and using other languages if you need a heavily object oriented program.