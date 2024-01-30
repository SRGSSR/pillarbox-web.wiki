## Quick Guide

To get started with Pillarbox, you can install it through `npm` using the following command:

```bash
npm install --save @srgssr/pillarbox
```

In your HTML file, add the following code to initialize Pillarbox:

```html
<video-js id="my-player" class="pillarbox-js" controls crossorigin="anonymous"></video-js>
```

Import the CSS file in your HTML to apply Pillarbox default theme:

```html
<link rel="stylesheet" href="node_modules/pillarbox/pillarbox.min.css">
```

In your JavaScript file, import Pillarbox and set up the player:

```javascript
import Pillarbox from 'pillarbox';

const player = new Pillarbox('my-player', {// Options... });
player.src({ src: 'urn:swi:video:48115940', type: 'srgssr/urn' });
```

### Player workflows

For a comprehensive guide on player workflows, refer to the official [Video.js Player Workflows Guide](https://videojs.com/guides/player-workflows/). More showcases and examples ara available in the [Pillarbox Demo Application](https://srgssr.github.io/pillarbox-web/showcase).

### Pillarbox flavours

Pillarbox comes in two variants:

- `pillarbox-core`: is the core library that provides a rich set of features on top of the Video.js API. It does not include any SRGSSR-specific business logic, so it can be used by any developer who wants to customize their own video player.
- `pillarbox` is the complete package that includes the core library as well as the SRGSSR data provider and analytics. It is designed for SRGSSR applications that need to integrate with the SRGSSR media platform and tracking behavior.

### TypeScript Support

TypeScript is a language that extends JavaScript with static types and other features. It helps to write more reliable and maintainable code. `Pillarbox` is written in plain JavaScript, but it provides type declarations for TypeScript users. These declarations are carefully generated and included in the bundled package.

## API Documentation

Pillarbox serves as a superset of video.js, making all the available API features from video.js accessible without any modification. For more detailed information and guidance on utilizing the API, you can refer to the [Video.js Guides](https://videojs.com/guides) and [Video.js API Documentation](https://docs.videojs.com/). These are the new functionalities that Pillarbox adds:

### Default Options

Pillarbox deviates from the default configuration provided by [Video.js](https://videojs.com/guides/options/) on the following key options:

#### `enableSmoothSeeking`

This option enables smooth seeking for Pillarbox, which means that the player will not pause or stutter when seeking to a different position in the video.

- Default: `true`
- [Video.js enableSmoothSeeking Option](https://videojs.com/guides/options/#enablesmoothseeking)

#### `html5.vhs.useForcedSubtitles`

This property enables the player to display forced subtitles by default. Forced subtitles are pieces of information intended for display when no other text representation is selected. They are used to clarify dialogue, provide alternate languages, display texted graphics, or present location/person IDs that are not otherwise covered in the dubbed/localized audio.

- Default: `true`
- [VHS useForcedSubtitles Option](https://github.com/videojs/http-streaming/blob/main/README.md#useforcedsubtitles)

#### `liveTracker.trackingThreshold`

This property defines a threshold that controls when the live UI should be shown. The live UI will be shown if the live edge is within this number of seconds from the current time.

- Default: `120`
- [Video.js trackingThreshold Option](https://videojs.com/guides/options/#livetrackertrackingthreshold)

#### `liveTracker.liveTolerance`

This property defines an option that controls how far from the seekable end should be considered live playback. The player will consider itself live if the current time is within this number of seconds from the live edge.

- Default: `15`
- [Video.js liveTolerance Option](https://videojs.com/guides/options/#livetrackerlivetolerance)

#### `liveui`

This option allows the player to use the live UI that includes: A progress bar for seeking within the live window and a button that can be clicked to seek to the live edge with a circle indicating if you are at the live edge or not.

- Default: `true`
- [Video.js liveui Option](https://videojs.com/guides/options/#liveui)

#### `playsinline`

This option indicates that the video is to be played "inline", that is within the element's playback area. This can be useful for mobile devices, where fullscreen playback may not be desired.

- Default: `true`
- [Video element playsinline attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video#playsinline)

#### `plugins.eme`

This property enables the EME plugin, which allows the player to handle encrypted media content using a Content Decryption Module (CDM). The CDM is responsible for decrypting the media and enforcing the license policy. See [[Pillarbox DRM Support|Supported-Media-Types#drm-support]]. 

- Default: `true`
- [Video.js Plugins Option](https://videojs.com/guides/options/#plugins)

#### `responsive`

This option enables responsive mode, which will cause the player to customize itself based on responsive breakpoints. This means that the player will adjust its size and layout according to the screen size and orientation.

- Default: `true`
- [Video.js Responsive Option](https://videojs.com/guides/options/#responsive)