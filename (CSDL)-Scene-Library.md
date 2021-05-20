# Description
The Scene Library is used For full object lighting and grouping objects in CSDL.
# Creating A Scene
Note: You create a scene at the start of the code and you can change some things later but you need to declare it at the start and not declare any other scenes.
# Functions

## ShaderFunctions

SET VERTEX SHADER:
`public static void SetVertexShader(Shader Shader)`
Sets The vertex shader to the inputted shader, Shader the shader you want to set the vertex shader.

SET FRAGMENT SHADER:
`public static void SetFragmentShader(Shader Shader)`
Sets The fragment shader to the inputted shader, Shader the shader you want to set the fragment shader too.

## Lighting Functions

SET SCENE LIGHTING SOURCE:
`public void SetSceneLightSource(LightSource lightSource)`
Sets the scenes lighting source lightSource is the lightsource you want to use this function only works with 3d scene not 2d

## Physics Functions

SET SCENE GRAVITY:
`public void SetSceneGravity(Vector3 gravity)`
Sets the scenes gravity, gravity is the strenth and push of the gravity this function only works with 3d scenes.

## Other Functions

SET SCENE BACKGROUND TEXTURE:
`public void SetSceneBackGroundTetxure(Texture2D backgroundTexture)`
Sets the background texture of the scene, backgroundTexture is the texture you want to set it to this functions only works with the 3d scenes.
