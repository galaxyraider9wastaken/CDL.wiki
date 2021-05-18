### Description
The CSDL Shader Library is used for creating and applying custom shaders.
### Creating A Shader
`public Shader(int shaderType, string shaderPath)`
The Shader Type can ether be one or two if its 1 is a Vertex Shader and if its 2 its a Fragment Shader and shader path is the path to the shader itself.
### Functions
Note: The class for all these functions is called ShaderManager

SET VERTEX SHADER:
`public static void SetVertexShader(Shader Shader)`
Sets The vertex shader to the inputted shader, Shader the shader you want to set the vertex shader too.

SET FRAGMENT SHADER:
`public static void SetFragmentShader(Shader Shader)`
Sets The fragment shader to the inputted shader, Shader the shader you want to set the fragment shader too.

USE DEAFAULT SHADERS:
`public static void UseDeafaultShaders()`
Sets the shaders to the default shaders (note: usually when using CDL you wont need to make custom shader as the default one are already good enough to suit your needs).