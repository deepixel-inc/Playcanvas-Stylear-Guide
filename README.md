# StyleAR Ring and Watch SDK

Run the camera sample, learn the supported controls, then use the complete
example in your application. This guide covers the supplied 0.16.0 worker-client SDK.

**[Start with Watch](#start-with-watch)** · **[Start with Ring](#start-with-ring)**

[Shared setup](#run-a-sample) · [Supported controls](#supported-controls) ·
[Read the pose](#read-translation-and-quaternion) ·
[Complete example](#complete-example) · [Reference](#reference)

## Requirements

- The SDK ZIP and matching Ring or Watch license supplied by Deepixel.
- Python 3 for the included sample server; no extra Python packages are needed.
- A browser with camera access on localhost or an HTTPS host allowed by your license.

SDK binaries and licenses are supplied separately from this repository. Python
only serves the sample files locally; the SDK runs in your browser.

## Run a sample

1. **Extract the entire SDK ZIP.** Keep its files and folders together.
2. **Open a terminal** in the extracted folder containing `serve.py`.
3. **Start the included server** from that folder:

   ```sh
   python3 serve.py
   ```

   On Windows, use `py -3 serve.py`.
4. **Open your product sample** on the same computer using
   [Watch](#start-with-watch) or [Ring](#start-with-ring) below.
5. **Choose the matching License File, click Start and allow the camera.**
   Place your hand or wrist near the center of the camera view.

You should see the camera image and colored pose axes when a pose is detected.
Click **Stop** when finished or before switching products. Keep the server running
and use the localhost address rather than opening the HTML file directly.
Leave the terminal open while using the sample; press **Ctrl+C** there to stop
the server. The sample's **Stop** button stops the camera, while the server stays running.

The SDK snippets below are browser JavaScript modules. Keep your application
module beside `tracking-sdk/` for the import path shown. Run initialization after
the user selects a license; `licenseFile` is the selected browser `File` from the
input's `files[0]`. The [complete example](#complete-example) handles this flow.

## Start with Watch

Complete the [shared setup](#run-a-sample), then open
[http://localhost:8000/watch/index.html](http://localhost:8000/watch/index.html).
Choose your **Watch license**, click **Start** and allow the camera.

Keep your wrist clearly visible near the center of the image. When detected,
the sample shows pose axes and Watch pose data.

In your application, create a Watch client with the selected `licenseFile`:

```js
import createTrackingClient from './tracking-sdk/trackingClient.mjs';

const watch = await createTrackingClient('watch');
await watch.initialize(await licenseFile.text());
await watch.setDetectionThreshold(0.57); // Supplied default; Watch only
```

The sample has Tracking and Smoothness controls. Detection threshold is available
through the SDK method above and the [camera starter](#complete-example).
Follow [Read translation and quaternion](#read-translation-and-quaternion) to get
the Watch pose from each processed frame.

Continue with [supported controls](#supported-controls) and the
[complete example](#complete-example).

## Start with Ring

Complete the [shared setup](#run-a-sample), then open
[http://localhost:8000/ring/index.html](http://localhost:8000/ring/index.html).
Choose your **Ring license**, click **Start** and allow the camera.

Keep your hand and target finger clearly visible. The sample uses the ring finger
by default and shows pose axes, Ring pose data and a mask when available.

In your application, create a Ring client with the selected `licenseFile`:

```js
import createTrackingClient from './tracking-sdk/trackingClient.mjs';

const ring = await createTrackingClient('ring');
await ring.initialize(await licenseFile.text());
await ring.setActiveFinger(3); // Ring finger (default)
```

Finger selection is an SDK method: **1 = index, 2 = middle, 3 = ring, 4 = little**.
The supplied sample and camera starter use the default finger without a selector.
Ring supports Tracking and Smoothness; detection threshold is Watch-only.

Follow [Read translation and quaternion](#read-translation-and-quaternion) to get
the Ring pose from each processed frame. For occlusion, check
`maskValid` and follow the supplied `ring/ring.js` example for `maskData` and
`maskInvMatrix`. Use the mask with its corresponding camera frame and pose.
The camera starter displays pose data without a mask overlay.

Continue with [supported controls](#supported-controls) and the
[complete example](#complete-example).

## Supported controls

Start with these defaults.

| Control | Default | What it does |
| --- | --- | --- |
| **Tracking** | On | Applies temporal corrections to the pose. Off keeps detection running and shows raw inference output. |
| **Smoothness** | 50 out of 100 | Higher values generally favor steadier movement over faster response. Level 0 still filters; use Tracking Off to compare raw output. |
| **Detection threshold** | 0.57 | Watch only. A lower cutoff accepts weaker estimates and can add false poses; a higher cutoff can miss wrists or delay detection. It is not an accuracy percentage. |

Both products use the same Tracking and Smoothness methods:

```js
// tracker is your initialized Ring or Watch client.
await tracker.setTrackingEnabled(true);
await tracker.setSmoothness(50);
```

Watch threshold is shown in [Start with Watch](#start-with-watch).
Await each setting before sending the next frame. When Tracking is Off, a
Smoothness change is saved for the next On.
The Watch threshold controls detection acceptance; it does not smooth a pose.

## Read translation and quaternion

Both Ring and Watch return their pose from **`await tracker.processFrame(...)`**.
Read **`result.translation`** and **`result.quaternion`** when `result.detected`
is true. The worker client provides these result fields directly.

Here, `tracker` is your initialized `ring` or `watch` client. `imageData` is fresh
RGBA `ImageData` captured from your camera canvas, and `mediaTime` is that video
frame's capture time in seconds from `requestVideoFrameCallback`.

```js
const result = await tracker.processFrame({
  buffer: imageData.data.buffer,
  width: imageData.width,
  height: imageData.height,
  timestamp: Math.round(mediaTime * 1000) + 1,
});

if (result === null) {
  // Ignore a result invalidated by a settings/session change; submit a fresh frame.
} else if (!result.detected) {
  // No valid pose: hide the virtual item for this frame.
} else {
  const [x, y, z] = result.translation;
  const [qx, qy, qz, qw] = result.quaternion;
  console.log('Translation:', x, y, z);
  console.log('Quaternion:', qx, qy, qz, qw);
  // Apply this pose with the camera image submitted above.
}
```

Translation order is **X, Y, Z**; quaternion order is **X, Y, Z, W**. Results use
OpenCV coordinates (X right, Y down, Z forward). See the API and rendering section
under [Reference](#reference) when converting to your renderer's coordinates.

Await each frame result before submitting the next frame, and capture fresh
pixels for each call. The [complete example](#complete-example) includes camera
capture and scheduling. Pose arrays are empty when detection fails.

## Complete example

The [camera starter](examples/stylear-quickstart.html) is a complete HTML
application with camera capture, Ring/Watch selection, license loading and the
three controls. It displays each captured image with its corresponding pose data.

1. Open [stylear-quickstart.html](examples/stylear-quickstart.html) and use GitHub's
   **Download raw file** button to save it.
2. Copy it into your extracted SDK folder:

   ```text
   your-extracted-sdk/
   ├── tracking-sdk/             Keep the complete supplied SDK folder
   ├── serve.py
   └── stylear-quickstart.html   Copy this example here
   ```

3. Start `python3 serve.py` from that folder if the sample server is not already
   running (Windows: `py -3 serve.py`).
4. Open [http://localhost:8000/stylear-quickstart.html](http://localhost:8000/stylear-quickstart.html).
5. Choose Ring or Watch, select its matching license, and click **Start**.
   Click **Stop** to release the camera and SDK.

Use this file as the starting point for your app. It initializes the SDK,
processes one frame at a time, pairs the image with its result and handles cleanup.
Connect the pose output to your renderer when you are ready. The starter displays
pose data; the supplied product samples demonstrate pose axes and Ring masking.

## Reference

Expand only the section you need.

<details>
<summary>Troubleshooting</summary>

Run the supplied sample first and change one thing at a time. Say whether it
reproduces your application's failure when contacting support.

### Python or server does not start

- Check that Python 3 is installed: `python3 --version` on macOS/Linux, or
  `py -3 --version` on Windows. For Windows setup problems, see the
  [official Python instructions](https://docs.python.org/3/using/windows.html).
- If Python cannot find `serve.py`, open the terminal in the extracted SDK folder
  containing that file. The script is included in the SDK ZIP, not this guide repository.
- If port 8000 is already in use, run `python3 serve.py --port 8001`
  (Windows: `py -3 serve.py --port 8001`) and use the printed URLs on port 8001.
- Run the supplied `serve.py`; it provides the file types and browser headers
  used by the SDK samples. No `pip install` step is required.

### Camera does not start

- Use HTTPS or localhost and allow browser camera permission.
- Check whether another application/sample is using the camera.
- On a phone, deploy over HTTPS on a licensed host. The included server only
  binds to the computer's localhost.
- Check the exact error text before changing SDK controls.

### License or model decryption error

Check the product, permitted host and license expiry. Keep the supplied matching
model/runtime bundle. License validation and model-data compatibility are
separate checks.

Use the model files supplied for your SDK and license. See the
package compatibility note below.

### Worker, JavaScript or WASM fails to load

Extract the full package and run the included server. Inspect the browser Network
panel for missing or blocked files. Preserve relative paths. Serve modules with a
JavaScript MIME type and WASM as `application/wasm`. Keep workers/assets on the
expected origin; use the supplied server as the reference for headers.

This repository contains documentation/example code. The runtime, encrypted
models and product licenses are supplied separately.

### Camera runs but the wrist is not acquired

Keep the wrist clearly visible near the center of the image, with even lighting.
Higher Smoothness cannot recover an undetected wrist.

Start with the supplied defaults. Include the camera framing and whether the
supplied sample reproduces the miss when contacting support.

### Pose jitters, lags or drifts relative to the background

Check [Tracking and Smoothness](#supported-controls). Higher Smoothness generally
favors stability at a response cost.

Use fresh decoded frames, capture timestamps and one frame in flight. Display the
frame used for each result rather than a continuously advancing video background.
Follow the coordinate conventions in the API and rendering reference below
when connecting the output to your renderer.

### Ring mask looks wrong

Check native mask validity and use the supplied Ring sample as the reference.
Retain the last completed camera/mask pair while waiting, then replace or clear
it with the next result. Assigning visible canvas dimensions clears it, even
when the dimensions are unchanged.

### Expected API is missing

Check the manifest, native API version and whether your code uses the current
client or an older wrapper. See the migration notes below. Keep matching
JS/WASM/types/models together and request the correct package rather than
recreating missing APIs in your app.

### Prepare a support report

Include the delivery version and manifests/runtime identity, product,
browser/device/OS, full error and reproduction steps, and your Tracking,
Smoothness and Watch confidence settings. Say whether the supplied sample also
fails. Share recordings only through an agreed support channel; keep license
contents out of public issues.

</details>

<details>
<summary>API and rendering reference</summary>

### Create a client

Load your application module from the page, for example
`<script type="module" src="./app.mjs"></script>`, with `app.mjs` beside
`tracking-sdk/`.

```js
import createTrackingClient from './tracking-sdk/trackingClient.mjs';
const tracker = await createTrackingClient('watch'); // 'ring' or 'watch'
```

`createTrackingClient()` loads the worker and SDK and returns a client. Next,
await `initialize()` with the selected license text before submitting frames.
Your application supplies the camera and sends frames using `processFrame()`.
Keep the supplied SDK files together.

For a file input with `id="licenseFile"`, obtain the selected `File` after selection:

```js
const licenseFile = document.querySelector('#licenseFile').files[0];
if (!licenseFile) throw new Error('Choose the matching product license first.');
```

Use `await tracker.initialize(await licenseFile.text())` with your created client.

### Lifecycle

| Method | Returns | Behavior |
| --- | --- | --- |
| `await initialize(licenseKey)` | `0` | Initialize with the matching product license and supplied model. Failures reject. |
| `await isInitialized()` | Boolean | Initialization state. |
| `await trackingApiVersion()` | Number | Native API version: Ring 2 / Watch 8 in this delivery. |
| `await deinitialize()` | No result value | Release initialized state after stopping frame submission. |
| `await delete()` | No result value | Dispose tracker/worker. Later operations reject. |

### Controls

| Method | Product | Values and behavior |
| --- | --- | --- |
| `await setTrackingEnabled(enabled)` | Both | Boolean; default true. Off keeps live inference. |
| `await trackingEnabled()` | Both | Current mode. Alias: `isTrackingEnabled()`. |
| `await setSmoothness(level)` | Both | Finite number 0–100; default 50. Invalid values reject. |
| `await smoothness()` | Both | Native level. Alias: `getSmoothness()`. |
| `await setDetectionThreshold(value)` | Watch | Finite number clamped to 0–1; default 0.57. Nonfinite values reject. |
| `await detectionThreshold()` | Watch | Initial confidence cutoff. |
| `await setActiveFinger(finger)` | Ring | 1 = index, 2 = middle, 3 = ring (default), 4 = little. Invalid values reject. |
| `await resetTracking()` | Both | Explicit native reset; not needed on each ordinary missed frame. |

See [the supported controls](#supported-controls) for their behavior.

### Process a frame

See [Read translation and quaternion](#read-translation-and-quaternion) for a
frame submission and pose-reading example.

| Field | Contract |
| --- | --- |
| `buffer` | Owned `ArrayBuffer`; transfers to the worker. |
| `width`, `height` | Positive integer dimensions of the actual pixels. |
| `timestamp` | Integer capture milliseconds with a +1 ms origin to avoid the native zero/automatic-clock sentinel. Keep live timestamps increasing. |

The camera example sends RGBA pixels and uses the default live-camera mode.
Only one frame may be in flight. A concurrent `processFrame()` rejects.
Settings/lifecycle changes can obsolete an in-flight result, returning `null`.
Native errors reject. Use fresh owned pixel buffers for subsequent calls.

### Results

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
[coordinate rules](#coordinate-conventions) below.

### Pair the camera image and pose

Retain the submitted image and display it with that call's result. Rendering a
continuously advancing `<video>` behind a delayed pose creates a mismatch. Keep
the last completed camera/result pair visible while waiting, then replace or
clear the item with the next result. The starter copies the exact captured frame
to the visible canvas after processing.

### Coordinate conventions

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

### Ring masking

Ring results expose `maskValid`, `maskWidth`, `maskHeight`, `maskData` and
`maskInvMatrix`. Use the supplied Ring sample as the reference for presenting
native occlusion data with its matching frame. A camera/pose starter alone does
not implement jewelry rendering or the complete Ring occlusion pipeline.

### Stop and clean up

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

</details>

<details>
<summary>Package compatibility and deployment to another device</summary>

### Package layout

Extract the entire SDK ZIP. Keep its folders, filenames and relative paths:

```text
stylear-samples-0.16.0/
├── ring/                   Ring camera sample
├── watch/                  Watch camera sample
├── tracking-sdk/           Keep this folder complete
├── poseAxes.mjs
├── serve.py
├── delivery-manifest.json
└── README.md
```

Your application imports `tracking-sdk/trackingClient.mjs`. The SDK loads its
other files automatically.

### Check your package

These tutorials cover the supplied 0.16.0 worker-client delivery. Earlier
packages can have the same version label. Keep `delivery-manifest.json` and
`tracking-sdk/tracking-sdk-manifest.json` with the package so support can identify
its revision. The current delivery uses Ring API 2 / Watch API 8.

If a documented method is missing, request the matching SDK package from your
provider. Keep the supplied SDK files together rather than mixing deliveries.

### Test on another device

Host the complete sample folder over HTTPS on a host allowed by the license.
The included server binds to localhost on the computer running it. To open the
sample on a phone, use the licensed HTTPS address.

### Understand v3 and v5 model data

In this delivery, v3/v5 model-data labels describe packaging compatibility;
changing that label alone is not a detector accuracy upgrade. Use the model
files supplied for your SDK and license.

For a model-loading error, request a matched package from your provider. Keep
license contents private.

</details>

<details>
<summary>Migrating an older integration</summary>

Identify the package before copying code. These paths use different APIs:

| Integration | How to recognize it | Documentation |
| --- | --- | --- |
| Current worker client | `tracking-sdk/trackingClient.mjs`; `createTrackingClient('ring'/'watch')` | [This guide](#run-a-sample) |
| PlayCanvas wrapper | `DPStyleARWebLive`, `stylearweblivesdk`, `changeTo()`, `grab()`, `render()` | [Legacy PlayCanvas guide](playcanvas/README.md) |
| Older combined/core bundle | `StyleAR()` or legacy Ring/Watch C exports | Migrate to the current client and matched package |

### Move to the current client

1. Obtain a complete matched current runtime/model package and product license.
2. Run its supplied Ring or Watch sample on a licensed host first.
3. Create a product-specific worker client and await `initialize(licenseKey)`.
4. Capture/render in your application; submit owned pixels and capture timestamps,
   with one frame in flight.
5. Pair each pose with its source frame. Convert native OpenCV coordinates once
   if your renderer needs WebGL coordinates.
6. Wire Tracking/Smoothness directly to native client methods. Watch exposes its
   own initial confidence threshold.
7. Stop submission and the camera, then await deinitialization and disposal.

| Older concept | Current integration |
| --- | --- |
| `changeTo()` selects product | Create a Ring or Watch client with its matching license/model |
| Wrapper captures/composites scene | Application captures/renders; worker returns native results |
| `grab()` then `process()` | Capture owned pixels and call `processFrame({buffer, width, height, timestamp})` |
| `updateItem()` / `render()` | Present your retained frame with the corresponding result |

The wrapper's lifecycle and scene-compositing methods are not worker-client
methods. Its generated reference does not describe the worker API. Keep old
integrations on matching documentation during migration.

### Verify your integration

Run the supplied sample first, then compare it with your application using the
same product, license and camera framing. Start with Tracking On, Smoothness 50
and the Watch threshold at 0.57.

Use the [documented controls](#supported-controls) and the matching SDK package. For
errors, expand Troubleshooting above.

</details>

Existing `DPStyleARWebLive` applications can continue using the
[legacy PlayCanvas guide](playcanvas/README.md) and its
[wrapper API reference](api-reference/index.md).
