# Troubleshooting

[Tutorial home](README.md) · [Previous: migration](migration.md)

Run the supplied sample first and change one thing at a time. Say whether it
reproduces your application's failure when contacting support.

## Camera does not start

- Use HTTPS or localhost and allow browser camera permission.
- Check whether another application/sample is using the camera.
- On a phone, deploy over HTTPS on a licensed host. The included server only
  binds to the computer's localhost.
- Check the exact error text before changing SDK controls.

## License or model decryption error

Check the product, permitted host and license expiry. Keep the supplied matching
model/runtime bundle. License validation and model-data compatibility are
separate checks.

Use the model files supplied for your SDK and license. See the
[package compatibility note](package-reference.md#understand-v3-and-v5-model-data).

## Worker, JavaScript or WASM fails to load

Extract the full package and run the included server. Inspect the browser Network
panel for missing or blocked files. Preserve relative paths. Serve modules with a
JavaScript MIME type and WASM as `application/wasm`. Keep workers/assets on the
expected origin; use the supplied server as the reference for headers.

This repository contains documentation/example code. The runtime, encrypted
models and product licenses are supplied separately.

## Camera runs but the wrist is not acquired

Keep the wrist clearly visible near the center of the image, with even lighting.
Higher Smoothness cannot recover an undetected wrist.

Start with the supplied defaults. Include the camera framing and whether the
supplied sample reproduces the miss when contacting support.

## Pose jitters, lags or drifts relative to the background

Check [Tracking and Smoothness](controls.md). Higher Smoothness generally
favors stability at a response cost.

Use fresh decoded frames, capture timestamps and one frame in flight. Display the
frame used for each result rather than a continuously advancing video background.
Follow the [coordinate conventions](integration-reference.md#coordinate-conventions)
when connecting the output to your renderer.

## Ring mask looks wrong

Check native mask validity and use the supplied Ring sample as the reference.
Retain the last completed camera/mask pair while waiting, then replace or clear
it with the next result. Assigning visible canvas dimensions clears it, even
when the dimensions are unchanged.

## Expected API is missing

Check the manifest, native API version and whether your code uses the current
client or an older wrapper. See [migration](migration.md). Keep matching
JS/WASM/types/models together and request the correct package rather than
recreating missing APIs in your app.

## Prepare a support report

Include the delivery version and manifests/runtime identity, product,
browser/device/OS, full error and reproduction steps, and your Tracking,
Smoothness and Watch confidence settings. Say whether the supplied sample also
fails. Share recordings only through an agreed support channel; keep license
contents out of public issues.
