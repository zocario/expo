---
'expo-camera': patch
---

[Android] Fixed the camera staying closed when a `CameraView` replaces another one: the old view unbound the new view's use cases when it was unmounted or its preview was paused.
