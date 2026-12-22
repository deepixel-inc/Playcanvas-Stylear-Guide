# Run your first sample

[Tutorial home](README.md) · [Next: integrate the client](integration.md)

## Before you start

Have the SDK ZIP and matching product license supplied to you. The license is
provided separately and must permit the product and the host where it runs.
Use the complete matched runtime and model package.

## Extract the package

Extract the entire ZIP. Keep these folders together:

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

## Start the local server

Open a terminal in the extracted folder containing `serve.py`:

```sh
python3 serve.py
```

On Windows, you can use:

```powershell
py -3 serve.py
```

Open one address on that computer:

- Ring: `http://localhost:8000/ring/index.html`
- Watch: `http://localhost:8000/watch/index.html`

Select the matching **License File**, click **Start** and allow the camera.
Use **Stop** before switching products. Opening HTML through `file://` does not
support the module-worker workflow.

The supplied samples show camera frames and diagnostic pose axes: X red,
Y green and Z blue. They follow the SDK result and clear on detection loss and
Stop. For a smaller example showing native pose JSON and settings, use the
[camera starter](../../examples/README.md).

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
