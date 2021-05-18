### Description
The CSDL Camera Library is used for following objects and make custom viewports.
### Creating A Camera
You create a camera with `public Camera(Vector2 viewPort, Window window)`
The ViewPort is how wide the view of the camera is (by pixels), do not make it bigger then the window or there will be an error, and window is the window you want to use that view port in.
### Functions 
FOLLOW POSITION:
`public void FollowPosition2D(Vector2 Position, int WinWidth, int WinHeight)`
Position is the position of the position you want to follow and WinWidth and Height are the height of the window and the width please put the correct width and height or the camera will be off. Note this functions is only used for 2d objects.
