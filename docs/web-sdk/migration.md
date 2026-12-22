# Migrate an older integration

[Tutorial home](README.md) · [Previous: API](api-reference.md) ·
[Next: troubleshooting](troubleshooting.md)

Identify the package before copying code. These paths use different APIs:

| Integration | How to recognize it | Documentation |
| --- | --- | --- |
| Current worker client | `tracking-sdk/trackingClient.mjs`; `createTrackingClient('ring'/'watch')` | [Current tutorial](README.md) |
| PlayCanvas wrapper | `DPStyleARWebLive`, `stylearweblivesdk`, `changeTo()`, `grab()`, `render()` | [Legacy PlayCanvas guide](../../playcanvas/README.md) |
| Older combined/core bundle | `StyleAR()` or legacy Ring/Watch C exports | Migrate to the current client and matched package |

## Move to the current client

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

## Verify your integration

Run the supplied sample first, then compare it with your application using the
same product, license and camera framing. Start with Tracking On, Smoothness 50
and the Watch threshold at 0.57.

Use the [documented controls](controls.md) and the matching SDK package. For
errors, see [troubleshooting](troubleshooting.md).
