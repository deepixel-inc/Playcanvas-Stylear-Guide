# 3. Use the complete example

[Tutorial home](README.md) · [Previous: learn the controls](controls.md)

The [camera starter source](../../examples/stylear-quickstart.html) is a complete
HTML application with camera capture, Ring/Watch selection, license loading and
the three controls. It shows the camera image with the corresponding pose data.

## Run it

1. Open [stylear-quickstart.html](../../examples/stylear-quickstart.html) and use
   GitHub's **Download raw file** button to save it.
2. Copy it into your extracted SDK folder, beside `serve.py` and `tracking-sdk/`:

   ```text
   your-extracted-sdk/
   ├── tracking-sdk/             Keep the complete supplied SDK folder
   ├── serve.py
   └── stylear-quickstart.html   Copy this example here
   ```

3. Run `python3 serve.py` from that folder (Windows: `py -3 serve.py`). If the
   sample server is already running, keep using it.
4. Open [http://localhost:8000/stylear-quickstart.html](http://localhost:8000/stylear-quickstart.html).
5. Choose Ring or Watch, select its matching license, and click **Start**.
   Click **Stop** to release the camera and SDK.

Downloading this repository alone does not include the SDK or your license.

## Adapt it to your application

Use this one file as your starting point. Its script:

- Imports `trackingClient.mjs` and initializes the chosen product with your license.
- Captures a frame, sends it to the SDK and waits for its result.
- Displays that captured image with its pose data, then processes the next frame.
- Forwards the controls to the SDK and cleans up when you stop.

Once the example works, connect its pose results to your renderer. Use the
[frame processing and rendering reference](integration-reference.md) for
coordinates, camera alignment and Ring masking. The supplied product samples
show pose axes and product-specific presentation; this starter displays pose
data rather than jewelry.

You have completed the beginner tutorial. Use the [API reference](api-reference.md)
when adding features, or [troubleshooting](troubleshooting.md) if something fails.
