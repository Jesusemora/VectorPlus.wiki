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
|`void SetFlags(int ws, int wt, int filtmin, int filtmax, bool mipmap = true)`| sets the horizontal and vertical wrapping `ws` and `wt`, filtering min and max `filtmin` and `filtmax` and wheter or not to generate mipmaps.<br><table><tr><td><table><tr><th>filtmin</th><th></th><th>opengl</th></tr><tr><td>0</td><td>nearest</td><td>`GL_NEAREST`</td></tr><tr><td>1</td><td>linear</td><td>`GL_LINEAR`</td></tr><tr><td>2</td><td>nearest mipmap nearest</td></tr><tr><td>3</td><td>nearest mipmap linear</td></tr><tr><td>4</td><td>linear mipmap nearest</td></tr><tr><td>5</td><td>linear mipmap linear</td></tr></table></td><td><table><tr><th>filtmax</th><th></th><tr><td>0</td><td>nearest</td></tr><tr><td>1</td><td>linear</td></tr></table></td></tr><tr><td><table><tr><th>ws - wt</th><th></th><th>opengl</th></tr><tr><td>0</td><td>repeat</td><td>`GL_REPEAT`</td></tr><tr><td>1</td><td>clamp</td><td>`GL_CLAMP_TO_EDGE`</td></tr><tr><td>2</td><td>mirrored</td><td>`GL_MIRRORED_REPEAT`</td></tr></table></td><td></td></tr></table>|
|*`void BindTexture(int id, GLuint *textureID)`*   | binds the current texture to the location `id` using a `GLuint textureID` previously generated with `glGenTextures(`***`size`***`, textureID)`|
|*`void SwapTexture(int id, GLuint *textureID)`*   | used during render loop. assigns the current texture to the location `id` (`GL_TEXTURE0 + id`)|
