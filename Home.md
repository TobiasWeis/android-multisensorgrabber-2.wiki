Welcome to the android-multisensorgrabber-2 wiki!

Tested on devices:

Galaxy S6:

speed w/ fixed params and JPEG: > 20fps

speed w/ fixed params and YUV: > 30fps

Galaxy S5:

speed w/ fixed params and JPEG: < 7fps

speed w/ fixed params and YUV: > 20fps

Galaxy S7 - MinFrameDuration:
    characteristics.get(CameraCharacteristics.SCALER_STREAM_CONFIGURATION_MAP).getOutputMinFrameDuration(ImageFormat.JPEG, size);

* D/StreamMap: MinFrameDuration for 4032x3024: 50.0
* D/StreamMap: MinFrameDuration for 4032x2268: 50.0
* D/StreamMap: MinFrameDuration for 3024x3024: 50.0
* D/StreamMap: MinFrameDuration for 3984x2988: 50.0
* D/StreamMap: MinFrameDuration for 3264x2448: 50.0
* D/StreamMap: MinFrameDuration for 3264x1836: 50.0
* D/StreamMap: MinFrameDuration for 2976x2976: 50.0
* D/StreamMap: MinFrameDuration for 2880x2160: 50.0
* D/StreamMap: MinFrameDuration for 2560x1440: 50.0
* D/StreamMap: MinFrameDuration for 2160x2160: 50.0
* D/StreamMap: MinFrameDuration for 2048x1152: 50.0
* D/StreamMap: MinFrameDuration for 1920x1080: 33.33176
* D/StreamMap: MinFrameDuration for 1440x1080: 33.33176
* D/StreamMap: MinFrameDuration for 1088x1088: 33.33176
* D/StreamMap: MinFrameDuration for 1280x720: 33.33176
* D/StreamMap: MinFrameDuration for 1056x704: 33.33176
* D/StreamMap: MinFrameDuration for 1024x768: 33.33176
* D/StreamMap: MinFrameDuration for 960x720: 33.33176
* D/StreamMap: MinFrameDuration for 800x450: 33.33176
* D/StreamMap: MinFrameDuration for 720x720: 33.33176
* D/StreamMap: MinFrameDuration for 720x480: 33.33176
* D/StreamMap: MinFrameDuration for 640x480: 33.33176
* D/StreamMap: MinFrameDuration for 352x288: 33.33176
* D/StreamMap: MinFrameDuration for 320x240: 33.33176

Galaxy S7 for YUV_420_888:
* D/StreamMap: MinFrameDuration for 4032x3024: 33.33176
* D/StreamMap: MinFrameDuration for 4032x2268: 33.33176
* D/StreamMap: MinFrameDuration for 3024x3024: 33.33176
* D/StreamMap: MinFrameDuration for 3984x2988: 33.33176
* D/StreamMap: MinFrameDuration for 3264x2448: 33.33176
* D/StreamMap: MinFrameDuration for 3264x1836: 33.33176
* D/StreamMap: MinFrameDuration for 2976x2976: 33.33176
* D/StreamMap: MinFrameDuration for 2880x2160: 33.33176
* D/StreamMap: MinFrameDuration for 2560x1440: 33.33176
* D/StreamMap: MinFrameDuration for 2160x2160: 33.33176
* D/StreamMap: MinFrameDuration for 2048x1152: 33.33176
* D/StreamMap: MinFrameDuration for 1920x1080: 33.33176
* D/StreamMap: MinFrameDuration for 1440x1080: 33.33176
* D/StreamMap: MinFrameDuration for 1088x1088: 33.33176
* D/StreamMap: MinFrameDuration for 1280x720: 33.33176
* D/StreamMap: MinFrameDuration for 1056x704: 33.33176
* D/StreamMap: MinFrameDuration for 1024x768: 33.33176
* D/StreamMap: MinFrameDuration for 960x720: 33.33176
* D/StreamMap: MinFrameDuration for 800x450: 33.33176
* D/StreamMap: MinFrameDuration for 720x720: 33.33176
* D/StreamMap: MinFrameDuration for 720x480: 33.33176
* D/StreamMap: MinFrameDuration for 640x480: 33.33176
* D/StreamMap: MinFrameDuration for 352x288: 33.33176
* D/StreamMap: MinFrameDuration for 320x240: 33.33176
* D/StreamMap: MinFrameDuration for 256x144: 33.33176
* D/StreamMap: MinFrameDuration for 176x144: 33.33176
