### Lib Description
The Matrix Library is a library for CSDL to handle matrices and matrix operations, Sadly i am bad at math and could only figure out how to program in matrix adding and subtracting.
### Create A Matrix
There is only one way to create a matrix `public Matrix(Vector2 size)` Note that the X value of the size is the columns of the vector not rows and the y is rows.
### Functions
The class you use for matrix operations is called MatrixEquations so you would use `MatrixEquations.Add()` to add and not `Matrix.Add()`.

ADD:
`public static Matrix Add(int MSize, Matrix M1, Matrix M2)` Adds two matrices and returns a matrix, MSize being the size of the matrix (note: it has to be a square to be added).

SUBTRACT:
`public static Matrix Subtract(int MSize, Matrix M1, Matrix M2)` Subtracts two matrices and returns a matrix, MSize being the size of the matrix (note: it has to be a square to be subtracted).