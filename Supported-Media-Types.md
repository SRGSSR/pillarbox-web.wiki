## Codec Support

Pillarbox's media playback capabilities are influenced by the browser's support for various codecs. It's essential to understand that codec support can vary among different browsers. The ability to decode and play specific media formats relies on the browser's built-in capabilities.

To delve deeper into how codecs work in browsers and to check the most up-to-date information, you can refer to the following online resources:

1. [Video.js HTML5 Video Support](https://videojs.com/html5-video-support/) - A comprehensive overview of HTML5 video support, including codec information. [HTML5 Working with Media in HTML5](https://learn.microsoft.com/en-us/archive/msdn-magazine/2011/november/html5-working-with-media-in-html5#supported-media-formats-in-html5) also provides insights into supported media formats in HTML5.

2. [Video Codecs - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Video_codecs) - In-depth explanation of video codecs and their usage in browsers.

## Adaptive Streaming Support

Adaptive streaming refers to the dynamic adjustment of bandwidth and, usually, the quality of a media stream in real-time, responding to the user's available bandwidth. 

Pillarbox supports adaptive media streaming by harnessing the capabilities of the [videojs/http-streaming](https://github.com/videojs/http-streaming) library. Please refer to the following [Compatibility Chart](https://github.com/videojs/http-streaming/tree/main?tab=readme-ov-file#compatibility) for a breakdown of compatibility with various browsers, consider checking the library's documentation for the latest information.

## DRM Support

Pillarbox provides Digital Rights Management (DRM) support via the [videojs/videojs-contrib-eme](https://github.com/videojs/videojs-contrib-eme) library.