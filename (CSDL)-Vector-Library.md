### Lib Description
The vector library is a library that CDL uses to manage vectors.
### Create A Vector
There is three vector types, Vector2 `public Vector2(float x, float y)`, Vector3 `public Vector3(float x, float y, float z)`, Vector2 `public Vector4(float x, float y, float z, float w)`.
### Functions
ADD:
`public Vector4 Add(int VType, float X1, float Y1, float Z1 = 0, float W1 = 0, float X2, float Y2, float Z2 = 0, float W2 = 0)`
Add is used to add vectors and returns a vector4, VType is the size of the vector you want to add and floats that have one at the end are for the first vector and the ones that have a two at the end are for the second vector. note: it will always return a vec4 so just set the componets of the vector4 to your Vector this goes with the next 4 expressions also.

SUBTRACT:
`public Vector4 Subtract(int VType, float X1, float Y1, float Z1 = 0, float W1 = 0, float X2, float Y2, float Z2 = 0, float W2 = 0)`
Subtracts two Vectors and returns a vector for same as last function Vtype can is the length of the vectors you want to add and floats that have one at the end are for the first vector and the ones that have a two at the end are for the second vector.

MULTIPLY:
`public Vector4 Multiply(int VType, float X1, float Y1, float Z1 = 0, float W1 = 0, float X2, float Y2, float Z2 = 0, float W2 = 0)`
Multiplys two Vectors and returns a Vector4, Vtype is length of Vector you want to multiply and floats that have one at the end are for the first vector and the ones that have a two at the end are for the second vector.

DIVIED:
`public Vector4 Divide(int VType, float X1, float Y1, float Z1 = 0, float W1 = 0, float X2, float Y2, float Z2 = 0, float W2 = 0)`
Divides two Vectors and returns a Vector4, Vtype is length of Vector you want to divide and floats that have one at the end are for the first vector and the ones that have a two at the end are for the second vector.

NORMALIZE:
`public Vector4 Normalize(int VType, float X1, float Y1, float Z1 = 0, float W1 = 0, float X2, float Y2, float Z2 = 0, float W2 = 0)`
Normalizes a vector and returns a vector4 that points from the first vector to the second vector, Vtype is length of Vector you want to normalize and floats that have one at the end are for the first vector and the ones that have a two at the end are for the second vector.