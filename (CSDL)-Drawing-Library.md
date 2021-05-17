### Description 
The CSDL drawing library is used for drawing sprites and 3d models and adding effects and stuff to them.
### Functions
DRAW2D:
`public static void Draw2D(Window window, Vector2 Position, Vector2 Size, Vector2 Rotation, Texture2D Texture, int RFilter)`
Draws a .png image, window is the window to draw in, Position is the world position of the sprite size is the scale of the sprite, rotation is the rotation of the sprite as a vector starting from the images x and y, Texture is the texture of the image and RFilter is rotation type if RFilter is 0 it will rotate normal if its 1 it will rotate vertically and 2 it will rotate horizontally.

CLEARBATCH2D:
`public static void ClearBatch2D()`
Use this every frame after all the draw functions to update the sprite.

DRAW3D:
`public static void Draw3D(Window window, Vector3 Position, Vector3 Size, Vector3 Rotation, Texture3D Texture)`
Draws a 3D model, window is the window to draw in, Position is the world coordinates of the sprite, Size is scale of the sprite, Rotation is the rotation of the sprite and Texture is the texture.

CLEARBATCH3D:
`public static void ClearBatch3D()`
Use this every frame after all the draw functions to update the 3D sprites.

