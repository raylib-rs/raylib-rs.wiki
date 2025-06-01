# Feature flags
Feature flags can be used to configure the raylib build. You can strip out entire subsystems that you don't use, e.g if your game is 2D then there's no need to support reading 3D object files. You can turn on/off JPEG support, raygui, SDL backend, etc. [Check out the raylib/Cargo.toml file](https://github.com/raylib-rs/raylib-rs/blob/unstable/raylib/Cargo.toml) for all the options. We try to match the defaults in raylib, so you will most likely get the same features raylib has out of the box

**NOTE** that some features are critical for raylib to even function, for example: `SUPPORT_STANDARD_FILEIO` being turned off will break ability to read any files. Likewise, building for desktop linux requires `GLFW_BUILD_X11` or `GLFW_BUILD_WAYLAND` to be on. Play around with what you can turn off and get away with gradually! Note that `default-features = false` **turns off everything**

Here's an example of mine for reference:
```toml
raylib = { version = "5.5.2", path = "./raylib", default-features = false, features = [
  "serde",
  "GLFW_BUILD_X11",
  "SUPPORT_MODULE_RSHAPES",
  "SUPPORT_MODULE_RTEXTURES",
  "SUPPORT_MODULE_RTEXT",
  "SUPPORT_CAMERA_SYSTEM",
  "SUPPORT_GESTURES_SYSTEM",
  "SUPPORT_MOUSE_GESTURES",
  "SUPPORT_WINMM_HIGHRES_TIMER",
  "SUPPORT_SCREEN_CAPTURE",
  "SUPPORT_GIF_RECORDING",
  "SUPPORT_AUTOMATION_EVENTS",
  "SUPPORT_CLIPBOARD_IMAGE",
  "SUPPORT_QUADS_DRAW_MODE",
  "SUPPORT_FILEFORMAT_PNG",
  "SUPPORT_IMAGE_EXPORT",
  "SUPPORT_IMAGE_GENERATION",
  "SUPPORT_IMAGE_MANIPULATION",
  "SUPPORT_DEFAULT_FONT",
  "SUPPORT_FILEFORMAT_TTF",
  "SUPPORT_TEXT_MANIPULATION",
  "SUPPORT_FONT_ATLAS_WHITE_REC",
  "SUPPORT_STANDARD_FILEIO",
  "SUPPORT_TRACELOG",] }

```