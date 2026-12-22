# Web SDK integration API

[Tutorial home](README.md) · [Complete example](integration.md) ·
[Next: migration](migration.md)

This reference covers the worker-client methods used for Ring and Watch
integration. For `DPStyleARWebLive`,
use the [legacy wrapper reference](../../api-reference/index.md).

## Create a client

```js
import createTrackingClient from './tracking-sdk/trackingClient.mjs';
const tracker = await createTrackingClient('watch'); // 'ring' or 'watch'
```

It loads a real module worker and the matched packaged SDK. Worker/model URLs
resolve from that package; keep the files together.

## Lifecycle

| Method | Returns | Behavior |
| --- | --- | --- |
| `await initialize(licenseKey)` | `0` | Initialize with the matching product license and supplied model. Failures reject. |
| `await isInitialized()` | Boolean | Initialization state. |
| `await trackingApiVersion()` | Number | Native API version: Ring 2 / Watch 8 in this delivery. |
| `await deinitialize()` | No result value | Release initialized state after stopping frame submission. |
| `await delete()` | No result value | Dispose tracker/worker. Later operations reject. |

## Controls

| Method | Product | Values and behavior |
| --- | --- | --- |
| `await setTrackingEnabled(enabled)` | Both | Boolean; default true. Off keeps live inference. |
| `await trackingEnabled()` | Both | Current mode. Alias: `isTrackingEnabled()`. |
| `await setSmoothness(level)` | Both | Finite number 0–100; default 50. Invalid values reject. |
| `await smoothness()` | Both | Native level. Alias: `getSmoothness()`. |
| `await setDetectionThreshold(value)` | Watch | Finite number clamped to 0–1; default 0.57. Nonfinite values reject. |
| `await detectionThreshold()` | Watch | Initial confidence cutoff. |
| `await setActiveFinger(finger)` | Ring | Native finger ID, integer 1–4. Invalid values reject. |
| `await resetTracking()` | Both | Explicit native reset; not needed on each ordinary missed frame. |

See [the three controls](controls.md) for their behavior.

## Process a frame

```js
const result = await tracker.processFrame({
  buffer: ownedRgbaBuffer,
  width,
  height,
  timestamp: captureMilliseconds,
});
```

| Field | Contract |
| --- | --- |
| `buffer` | Owned `ArrayBuffer`; transfers to the worker. |
| `width`, `height` | Positive integer dimensions of the actual pixels. |
| `timestamp` | Integer capture milliseconds with a +1 ms origin to avoid the native zero/automatic-clock sentinel. Keep live timestamps increasing. |

The camera example sends RGBA pixels and uses the default live-camera mode.
Only one frame may be in flight. A concurrent `processFrame()` rejects.
Settings/lifecycle changes can obsolete an in-flight result, returning `null`.
Native errors reject. Use fresh owned pixel buffers for subsequent calls.

## Results

| Field | Meaning |
| --- | --- |
| `detected` | A valid native pose was returned. |
| `timestamp` | Native result timestamp. |
| `translation` | OpenCV position `[x, y, z]`; empty on rejected output. |
| `quaternion` | OpenCV orientation `[x, y, z, w]`; empty on rejected output. |
| `rotation` | Native Euler degrees; empty on rejected output. |
| `verticalFov`, `aspect`, `near`, `far` | Camera parameters; vertical FOV in degrees. |
| `maskValid`, `maskWidth`, `maskHeight`, `maskData`, `maskInvMatrix` | Native mask data, relevant to Ring occlusion. See the supplied Ring sample. |

The pose arrays above are JavaScript-owned snapshots. See the
[coordinate rules](integration-reference.md#coordinate-conventions).
