🚧 Draft 🚧

# Start a Video at a Given Position

In this example, we'll demonstrate how to load a video source and start playback at a specific position using Pillarbox. This can be useful when you want to provide users with the option to begin watching a video from a predefined timestamp.

**Implementation**

To achieve this functionality, follow the code snippet below. This example assumes you have already set up the Pillarbox player instance.

```javascript
// Load the video source
player.src({src: 'urn:swi:video:48115940', type: 'srgssr/urn'});

// Listen for the 'loadeddata' event, indicating that the video data has loaded
player.on('loadeddata', () => {
  // Set the desired start position in seconds (e.g., start at 10 seconds)
  player.currentTime(10);
});
