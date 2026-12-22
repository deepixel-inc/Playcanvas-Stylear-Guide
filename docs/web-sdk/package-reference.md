# SDK package reference

[Tutorial home](README.md) · [Run a sample](getting-started.md)

Use this page when checking a delivery, deploying to another device or resolving
model compatibility questions.

## Package layout

Extract the entire ZIP and preserve these filenames and relative paths:

```text
stylear-samples-0.16.0/
├── ring/                    Ring camera sample
├── watch/                   Watch camera sample
├── tracking-sdk/
│   ├── trackingClient.mjs    Application entry point
│   ├── trackingWorker.mjs    Module worker
│   ├── stylearTrackingSdk.mjs
│   ├── humanx_native_wasm.js
│   ├── humanx_native_wasm.wasm
│   ├── humanx_native_wasm.d.ts
│   ├── CoreAIFingerDetection.bin
│   ├── StyleARWatch.bin
│   └── tracking-sdk-manifest.json
├── poseAxes.mjs
├── serve.py
├── delivery-manifest.json
└── README.md
```

The application imports `trackingClient.mjs`, which starts a worker that loads
the matched runtime/model. Preserve the filenames and their relative paths.

## Check your package

The version label alone does not identify every SDK revision. Check:

1. `delivery-manifest.json` lists the delivery files and their hashes.
2. `tracking-sdk/tracking-sdk-manifest.json` identifies the runtime, models and
   minimum native tracking APIs.
3. The current client provides Ring API 2 / Watch API 8 and Watch default 0.57.

You can inspect these APIs without starting the camera:

```js
import createTrackingClient from './tracking-sdk/trackingClient.mjs';

const watch = await createTrackingClient('watch');
try {
  console.log(await watch.trackingApiVersion()); // 8 for this delivery
  console.log(await watch.detectionThreshold()); // 0.57
} finally {
  await watch.delete();
}
```

If the expected APIs/defaults are missing, ask your SDK provider for the matching
current package. Keep manifests with your deployment to identify its revision.

## Test on another device

Host the complete sample folder over HTTPS on a host allowed by the license.
The included server binds to localhost on the computer running it; it is not a
phone-accessible deployment server. Keep workers and assets on the expected
origin and retain the supplied relative paths.

## Understand v3 and v5 model data

For the supplied compatible v3 delivery, the trained model contents match the
corresponding v5 bundles. Their licensing/data packaging differs. Switching that
packaging version alone does not upgrade the detector or improve its accuracy.
A trained model's own version is a separate identifier.

Use the encrypted models supplied for your license and runtime. A license can
validate while a model from another delivery remains incompatible. Request a
matched package if you see a decryption error; keep license contents private.
