### Description
The CSDL texture library is used to assign texture suitable for drawing.
### Creating A Texture
TEXTURE2D:
`public Texture2D(int width, int height, string path)`
width is the width of the texture and height is the height, the path is the full file path of the texture and file extension.

TEXTURE3D:
`public Texture2D(int width, int height, string path)`
Width is the width in pixels height is the height length is how long it is and path is the full file path and file extension of the model.

###Functions
(2D) TextureSetFilter:
`public void TextureSetFilte(int filter){`
Set the filter of the texture, a texture filter in OpenGl is how the texture looks when it scales if filter is 1 which is the default and the recommended the texture will look more pixelated when scaled down but not blurry but if its 2 it will look blurry. 