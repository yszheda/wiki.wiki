* https://developer.nvidia.com/content/life-triangle-nvidias-logical-pipeline

* [A trip through the Graphics Pipeline 2011](https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/)

* https://github.com/JoeyDeVries/LearnOpenGL

# Depth
* https://www.opengl.org/archives/resources/faq/technical/depthbuffer.htm

* https://learnopengl.com/Advanced-OpenGL/Depth-testing
## Prevent Z-fighting
* The first and most important trick is _never place objects too close to each other in a way that some of their triangles closely overlap_. 
* A second trick is to _set the near plane as far as possible_.
* Another great trick at the cost of some performance is to _use a higher precision depth buffer_.


* https://open.gl/depthstencils
> The depth buffer can be cleared along with the color buffer by extending the glClear call:
```
glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
```
> The default clear value for the depth is 1.0f, which is equal to the depth of your far clipping plane and thus the furthest depth that can be represented. All fragments will be closer than that, so they will no longer be discarded.

* [Overlap and Depth Buffering](https://paroj.github.io/gltut/Positioning/Tut05%20Overlap%20and%20Depth%20Buffering.html)

# Face Culling
* https://learnopengl.com/Advanced-OpenGL/Face-culling


# Trouble-shooting
## glGenBuffers segfault
* https://www.opengl.org/discussion_boards/showthread.php/170104-glGenBuffers-segfault

## without opening window
* [using opengl without creating window](https://www.opengl.org/discussion_boards/showthread.php/175033-using-opengl-without-creating-window)
* https://www.khronos.org/opengl/wiki/FAQ#What_is_an_OpenGL_context.3F
* [How to check OpenGL and GLSL Version without creating a window?](https://stackoverflow.com/questions/46322280/how-to-check-opengl-and-glsl-version-without-creating-a-window)