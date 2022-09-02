This mod was specifically designed to run shaders from https://glslsandbox.com so **most** of them should work without major issues.  
1. First create an empty resource pack as described at the beginning of the [Documentation](Documentation#creating-a-resourcepack) page.
2. Create the `shader.frag` file in the location designated in the documentation (`assets/glsl_panorama/panorama/shader.frag`).
3. Copy the shader source from glslsandbox.com webside into that file.
4. **Done!** now you can place your shader pack in the resource packs folder of the game.

#### Unsupported shaders
if the shader uses one of those variables it will currently not work with GLSL Panorama
- `varying vec2 surfacePosition` 
- `uniform vec2 surfaceSize`
- `uniform sampler2D backbuffer`
