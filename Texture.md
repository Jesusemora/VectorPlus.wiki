# Texture
Loads a texture in memory. it also has functions for binding textures to opengl and swaping textures. work in progress
## Variables
|||
|:---|:---|
|*`int width`*| width of the image|
|*`int height`*| height of the image|
|*`unsigned char* imageO`*| stores loaded image|
|*`bool isAlpha`*| used to selected between **`GL_RGB`** and **`GL_RGBA`**|

## public methods
|||
|:-------------------------------------------------|:---|
|*`void createTex(char* filePath)`*                | loads a texture from file as ***RGB***|
|*`void createTex(char* filePath, bool alpha)`*    | when alpha is used, loads a texture from file as ***RGBA***|
|*`void BindTexture(int id, GLuint *textureID)`*   | binds the current texture to the location `id` using a `GLuint textureID` previously generated with `glGenTextures(`***`size`***`, textureID)`|
|*`void SwapTexture(int id, GLuint *textureID)`*   | used during render loop. assigns the current texture to the location `id` (`GL_TEXTURE0 + id`)|
