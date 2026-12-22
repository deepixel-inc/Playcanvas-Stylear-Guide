# Frame processing and rendering reference

[Tutorial home](README.md) · [Complete example](integration.md) ·
[API reference](api-reference.md)

## Create and initialize a client

All worker-client methods return promises. Await initialization and settings
before processing. This module is next to `tracking-sdk/`; `licenseFile` is the
`File` selected by your user.

```js
import createTrackingClient from './tracking-sdk/trackingClient.mjs';

const tracker = await createTrackingClient('watch'); // or 'ring'
await tracker.initialize(await licenseFile.text());
await tracker.setTrackingEnabled(true);
await tracker.setSmoothness(50);
```

`initialize()` resolves to `0` on success; errors reject. A new Watch client
inherits confidence 0.57. Each product needs its matching license.

## Send a frame

The default format is RGBA. Capture into a canvas and get a fresh `ImageData`:

```js
const imageData = captureContext.getImageData(0, 0, width, height);

// mediaTime is this decoded frame's requestVideoFrameCallback capture time.
const timestamp = Math.round(mediaTime * 1000) + 1;
const result = await tracker.processFrame({
  buffer: imageData.data.buffer,
  width: imageData.width,
  height: imageData.height,
  timestamp,
});
```

The owned buffer transfers to the worker and becomes unavailable to the caller.
Create a fresh buffer for the next submission. Byte length must match the image
dimensions and format.

Use integer capture milliseconds with a +1 ms origin: native timestamp zero
selects an automatic clock. Preserve capture intervals, skip duplicate decoded
frames and keep live timestamps increasing. Do not use inference completion time
as the capture clock. Only one frame may be in flight per client; await its result
before submitting another.

See the [camera starter](../../examples/README.md) for complete camera scheduling,
settings, error handling and Stop.

## Handle results

```js
if (result === null) {
  // A settings/lifecycle change made this in-flight result obsolete.
} else if (!result.detected) {
  // Present the paired camera frame and clear the virtual item.
} else {
  console.log(result.translation); // [x, y, z]
  console.log(result.quaternion);  // [x, y, z, w]
  // Render with the camera frame used for this SDK call.
}
```

Rejected outputs have empty legacy pose arrays. Avoid reusing a pose indefinitely
after a loss. A `null` result after settings/lifecycle changes prevents applying
a stale pose to a new configuration; continue with a fresh frame if still running.

## Pair the camera image and pose

Retain the submitted image and display it with that call's result. Rendering a
continuously advancing `<video>` behind a delayed pose creates a mismatch. Keep
the last completed camera/result pair visible while waiting, then replace or
clear the item with the next result. The starter copies the exact captured frame
to the visible canvas after processing.

```mermaid
sequenceDiagram
    participant App
    participant Worker as SDK worker
    participant View as Renderer
    App->>App: Capture frame N and its timestamp
    App->>Worker: processFrame(frame N)
    Worker-->>App: Result for frame N
    App->>View: Camera frame N plus its result
    App->>App: Capture the next fresh frame
```

## Coordinate conventions

Worker poses use native OpenCV coordinates: X right, Y down and Z forward.
Quaternion order is X, Y, Z, W. A renderer using the usual WebGL camera basis can
convert once:

```js
const [x, y, z] = result.translation;
const [qx, qy, qz, qw] = result.quaternion;
const positionWebGl = [x, -y, -z];
const quaternionWebGl = [qx, -qy, -qz, qw];
```

The supplied Watch sample converts its displayed JSON to WebGL; the worker
result remains native. Do not convert twice. Use `verticalFov` (degrees), `aspect`,
`near` and `far` from the result to align the renderer with the processed image.
Keep preview mirroring consistent with your overlay.

## Ring masking

Ring results expose `maskValid`, `maskWidth`, `maskHeight`, `maskData` and
`maskInvMatrix`. Use the supplied Ring sample as the reference for presenting
native occlusion data with its matching frame. A camera/pose starter alone does
not implement jewelry rendering or the complete Ring occlusion pipeline.

## Stop and clean up

Stop scheduling frames, wait for pending frame/settings operations, stop the
application's camera tracks and discard late results from the old session.
Then release the tracker:

```js
try {
  await tracker.deinitialize();
} finally {
  await tracker.delete();
}
```

`delete()` closes the worker client; create a new one for another session.
The SDK does not own the application's `MediaStream`. The starter demonstrates
stopping its tracks and disposing of the worker.
