# Ring and Watch Web SDK

[Tutorial home](../../README.md) · [Next: run a sample](getting-started.md)

The current SDK processes camera frames in a module worker and returns native
tracking results to your application. Choose Ring or Watch, initialize it with
a matching license and send one frame at a time.

| Tutorial | What you will learn |
| --- | --- |
| [Run your first sample](getting-started.md) | Package layout, localhost setup and licenses |
| [Integrate the client](integration.md) | Lifecycle, frame buffers, timestamps and rendering |
| [Tracking, Smoothness and threshold](controls.md) | Setting semantics and method calls |
| [API reference](api-reference.md) | Methods, input/output fields and errors |
| [Migrate an older integration](migration.md) | Differences from older wrappers |
| [Troubleshooting](troubleshooting.md) | Checks before changing your integration |
| [Camera starter](../../examples/README.md) | A complete camera and pose example |

## Baseline settings

| Setting | Supplied default | Applies to |
| --- | --- | --- |
| Tracking | On | Ring and Watch |
| Smoothness | 50 | Ring and Watch |
| Initial detection confidence | 0.57 | Watch |
| Initial search crop | Centered | Watch |
| Public wrist ROI | Scale 1, X offset 0, Y offset 0 | Watch |

Start here and adjust one control at a time. Settings are not accuracy guarantees.
Framing, visibility and pose affect detection; some frames can return no valid
pose. Tracking Off continues live inference. Smoothness changes native temporal
behavior; confidence changes the initial acquisition cutoff. Neither setting
changes the trained model. Read [the control guide](controls.md) before tuning.

## Scope

These pages target the supplied 0.16.0 worker-client delivery containing
`trackingClient.mjs`, `trackingWorker.mjs` and `stylearTrackingSdk.mjs`, with native
Ring API 2 / Watch API 8 and the 0.57 Watch default. The delivery manifest
identifies its exact files. These examples do not establish physical-device
performance or promise detection in every recording.

Applications using `DPStyleARWebLive` should use the
[legacy PlayCanvas guide](../../playcanvas/README.md) until migrating.
