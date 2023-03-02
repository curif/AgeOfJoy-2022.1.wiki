## Image requirements

Maintaining game performance in a scene where the user can upload any type of texture is a challenge. One method is to require certain conditions for the images, which complicates things for the user. We want any user, who as some technical knowledge, to be able to create their own cabinets. Establishing technical requirements for images is not the way to go.

## Objectives

The objective of the POC is to obtain from the original image an image format suitable for a Quest2 game. Obviously, a generic PNG is not.

1.  Load the image
1. Compress to ASTC
1.  Save the new image to disk for future use 

## Code

The resulting code:

https://github.com/curif/AgeOfJoy-2022.1/blob/fb550f5f9ff208cc472d9dcfb0c29c82f4f944ee/Assets/curif/LibRetroWrapper/Cabinet.cs#L185-L245

## Do and don'ts

* The first try was to create a new texture, in a ASTC_8x8 format. The texture was created but it was impossible to copy the original to the new one. Using SetPixel32/Get or Graphics.ConvertTexture and other methods didn't work. This type of functions are best suited for the _editor mode_ than runtime.
* The second try was to compress the original texture, it works but the result was bad. Mip maps respond wrongly, the textures should be adjusted to a multiple of 4, sometimes losing the aspect ratio. It requires too much work to do it right, and exceeds the scope of a POC.
* Save the final result to a file, so avoid to do the same every time the game runs is difficult. Saving in raw mode creates files bigger than the original PNG, and this is a perjuice for the performance when the game loads the cabinet. It's not possible to save to a png, for example, because the `EncodeTo*` function set didn't work with ASTC/ETC compressed data.
* The game becomes buggy and hangs, event Unity in desktop creates frequent crashes.

## Conclusion

Could be desirable to continue the POC. The performance gain remains inconclusive at this time  

