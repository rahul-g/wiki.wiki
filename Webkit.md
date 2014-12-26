_[CoordinatedGraphicsSystem](https://trac.webkit.org/wiki/CoordinatedGraphicsSystem)_

_TextureMapper is a mechanism that enables hardware acceleration of CSS animations (accelerated compositing) without a need for a platform specific scene-graph library like CoreAnimations or QGraphicsView._

_It is called TextureMapper because its main function is to figure out how to do texture-mapping, shading, transforming and blending a texture to a drawing buffer. TextureMapper also includes a class called BitmapTexture, which is a drawing buffer that can either be manipulated by a backing store, or become a drawing target for TextureMapper. BitmapTexture is roughly equivalent to an ImageBuffer, or to a combination of a texture and an FBO._

_A 2D texture that can be the target of software or GL rendering._
_class BitmapTexture_

_A 2D Texture made from sharedPlatformSurface_
_class PlatformSurfaceTexture_

_A "context" class used to encapsulate accelerated texture mapping functions: i.e. drawing a texture_
_onto the screen or into another texture with a specified transform, opacity and mask._
_class TextureMapper_



