# StyleAR SDK tutorials

Learn to integrate StyleAR Ring and Watch into a browser application. Start with
the supplied camera samples, understand the settings, then connect the SDK output
to your renderer.

## Choose your integration

| Your package or application | Start here |
| --- | --- |
| Current SDK containing `tracking-sdk/trackingClient.mjs` | [Web SDK tutorials](docs/web-sdk/README.md) |
| Existing PlayCanvas app using `DPStyleARWebLive` / `stylearweblivesdk` | [Legacy PlayCanvas guide](playcanvas/README.md) |
| Updating an older integration | [Migration guide](docs/web-sdk/migration.md) |

The current tutorials cover the supplied **0.16.0 worker-client delivery** with
native Ring API 2 / Watch API 8 and Watch confidence default **0.57**. An older
package can carry the same delivery version: check its manifest and APIs using
the [package checklist](docs/web-sdk/getting-started.md#check-your-package).

## Learn the current Web SDK

1. **[Run your first sample](docs/web-sdk/getting-started.md)** — extract, serve,
   select your license and start the camera.
2. **[Integrate the worker client](docs/web-sdk/integration.md)** — lifecycle,
   frames, poses and rendering.
3. **[Understand the controls](docs/web-sdk/controls.md)** — Tracking,
   Smoothness and Watch detection threshold.
4. **[Look up the API](docs/web-sdk/api-reference.md)** — methods, input/output
   fields and errors.
5. **[Troubleshoot](docs/web-sdk/troubleshooting.md)** — camera, licensing,
   loading and tracking problems.

For a complete camera example, use the [runnable starter](examples/README.md).
It displays native pose data and exposes the three controls. The supplied Ring
and Watch samples also demonstrate pose axes and product-specific presentation.

```mermaid
flowchart LR
    A[Camera frame and capture time] --> B[Module worker]
    B --> C[Native SDK]
    C --> D[Pose and camera information]
    A --> E[Retained camera frame]
    D --> F[Your renderer]
    E --> F
```

## What you need

- The matched SDK package and product license supplied by Deepixel.
- Python 3 for the included local sample server.
- A browser with camera access on localhost or an HTTPS host allowed by the license.

This repository contains documentation and example application code. SDK
binaries, encrypted model bundles and product licenses are supplied separately.
Keep the runtime, workers and models from your SDK package together.

## Existing PlayCanvas users

The [PlayCanvas setup guide](playcanvas/README.md) and its
[generated wrapper API reference](api-reference/index.md) remain available.
They describe the `DPStyleARWebLive` integration. The current worker client has
its own [API reference](docs/web-sdk/api-reference.md) and lets your application
own camera capture and rendering.
