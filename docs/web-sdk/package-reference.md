# SDK package reference

[Tutorial home](README.md) · [Run a sample](getting-started.md)

## Package layout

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

## Check your package

These tutorials cover the supplied 0.16.0 worker-client delivery. Earlier
packages can have the same version label. Keep `delivery-manifest.json` and
`tracking-sdk/tracking-sdk-manifest.json` with the package so support can identify
its revision. The current delivery uses Ring API 2 / Watch API 8.

If a documented method is missing, request the matching SDK package from your
provider. Keep the supplied SDK files together rather than mixing deliveries.

## Test on another device

Host the complete sample folder over HTTPS on a host allowed by the license.
The included server binds to localhost on the computer running it. To open the
sample on a phone, use the licensed HTTPS address.

## Understand v3 and v5 model data

In this delivery, v3/v5 model-data labels describe packaging compatibility;
changing that label alone is not a detector accuracy upgrade. Use the model
files supplied for your SDK and license.

For a model-loading error, request a matched package from your provider. Keep
license contents private.
