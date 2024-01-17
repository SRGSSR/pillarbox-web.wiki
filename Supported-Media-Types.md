🚧 Draft 🚧 

Pillarbox provides extensive support for various media types, leveraging the capabilities of the [videojs/http-streaming](https://github.com/videojs/http-streaming) library. This ensures a seamless playback experience across different browsers. Below, you'll find a breakdown of supported media types along with compatibility details for Safari, Chrome, and Firefox.

## HLS and Dash Playback

| Browser                  | HLS                  | DASH                |
|--------------------------|----------------------|---------------------|
| Chrome                   | Yes (MSE Playback)   | Yes (MSE Playback)  |
| Firefox                  | Yes (MSE Playback)   | Yes (MSE Playback)  |
| IE 11 (Windows 10/8.1)   | Yes (MSE Playback)   | Yes (MSE Playback)  |
| Chrome Android           | Yes (MSE Playback)   | Yes (MSE Playback)  |
| Firefox Android          | Yes (MSE Playback)   | Yes (MSE Playback)  |
| Edge                     | Yes (MSE Playback)   | Yes (MSE Playback)  |
| Mac Safari               | Yes (Native)         | No                  |
| iOS Safari               | Yes (Native)         | No                  |

## DRM Support

Pillarbox also offers Digital Rights Management (DRM) support through the [videojs/videojs-contrib-eme](https://github.com/videojs/videojs-contrib-eme) library. The supported DRM platforms and their corresponding browsers are outlined below:

| DRM           | Browser Compatibility                 |
|---------------|---------------------------------------|
| Widevine      | Chrome, Chrome Android, Firefox       |
| Fairplay      | Safari (Mac, iOS)                     |

**Note:** Ensure that you have the necessary licenses and permissions for DRM-protected content.
