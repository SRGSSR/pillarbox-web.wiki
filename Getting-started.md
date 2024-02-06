## API Documentation

Pillarbox serves as a superset of video.js, making all the available API features from video.js accessible without any modification. For more detailed information and guidance on utilizing the API you can refer to the [Pillarbox Web API Documentation](https://srgssr.github.io/pillarbox-web/api/). To learn more about video.js, you can visit the [Video.js Guides](https://videojs.com/guides) and the [Video.js API docs](https://docs.videojs.com/).

## Player workflows

For a comprehensive guide on player workflows, refer to the official [Video.js Player Workflows Guide](https://videojs.com/guides/player-workflows/). More showcases and examples ara available in the [Pillarbox Demo Application](https://srgssr.github.io/pillarbox-web/showcase).

## Pillarbox flavours

Pillarbox comes in two variants:

- `pillarbox-core`: is the core library that provides a rich set of features on top of the Video.js API. It does not include any SRGSSR-specific business logic, so it can be used by any developer who wants to customize their own video player.
- `pillarbox` is the complete package that includes the core library as well as the SRGSSR data provider and analytics. It is designed for SRGSSR applications that need to integrate with the SRGSSR media platform and tracking behavior.

## TypeScript Support

TypeScript is a language that extends JavaScript with static types and other features. It helps to write more reliable and maintainable code. `Pillarbox` is written in plain JavaScript, but it provides type declarations for TypeScript users. These declarations are carefully generated and included in the bundled package.