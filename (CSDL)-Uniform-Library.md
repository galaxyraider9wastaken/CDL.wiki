### Description
The uniform library for (CSDL) is used for communicating with sharers.
### Creating A uniform 
`public Uniform()` There are no arguments creating a uniform type.
### Functions
CREATE UNIFORM:
`public void CreateUniform(string DataFilePath)`
Assigns a value to your uniform to be used in the shader DataFilePath is the file path to the data of the uniform, you lay out the data in the file separating each value by a comma and ending with a ";" for example if my uniform is a float the file would read `.5f;` or if it was a Vec3 it would be `1, 4, 2;` all the datatype a uniform can be is defiend within GLSL if you want to learn more about that go [here](https://www.khronos.org/opengl/wiki/Uniform_(GLSL)).
GET LOCATION:
`public void GetLocation(Shader shader, string name)`
Gets the location of the uniform and stores it for later use (Note: use this before CreateUniform), shader is the Shader the uniform is from and name is the name of the uniform in the shader.
