# Camera starter

[Tutorial home](../README.md) · [Integration guide](../docs/web-sdk/integration.md)

[`stylear-quickstart.html`](stylear-quickstart.html) is complete camera and native
pose example code. The tutorial itself is maintained as Markdown in this repo.

## Run it

1. Download or copy `stylear-quickstart.html` from this repository.
2. Place it beside `serve.py` and `tracking-sdk/` in your extracted SDK package.
3. Run `python3 serve.py` (Windows: `py -3 serve.py`).
4. Open `http://localhost:8000/stylear-quickstart.html`.
5. Select Ring or Watch, choose its separately supplied license and start.

```text
your-extracted-sdk/
├── tracking-sdk/             Original complete SDK from your provider
├── serve.py                 Original sample server
└── stylear-quickstart.html   Copy this example here
```

The example imports `./tracking-sdk/trackingClient.mjs`. A checkout of this
documentation repo alone does not contain the SDK. Use localhost or an HTTPS
host permitted by your license.

## What it demonstrates

- Awaited initialization with a selected product license.
- Capture timestamps, fresh owned RGBA pixels and one frame in flight.
- Native Tracking/Smoothness and Watch confidence controls.
- Displaying a captured frame with the corresponding native pose JSON.
- Stopping the camera and releasing the worker client.

It does not render jewelry or implement complete Ring occlusion. Use the supplied
product samples for pose axes, masks and presentation. This example does not
establish optimal mobile throughput or physical tracking accuracy.
