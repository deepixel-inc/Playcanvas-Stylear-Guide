# 1. Run a sample

[Tutorial home](README.md) · [Next: learn the controls](controls.md)

Have your SDK ZIP, matching Ring or Watch license and Python 3 ready.

1. **Extract the entire SDK ZIP.** Keep its files and folders together.
2. **Open a terminal** in the extracted folder containing `serve.py`.
3. **Start the server:**

   ```sh
   python3 serve.py
   ```

   On Windows, use `py -3 serve.py`.
4. **Open the sample** on the same computer:
   - Ring: [http://localhost:8000/ring/index.html](http://localhost:8000/ring/index.html)
   - Watch: [http://localhost:8000/watch/index.html](http://localhost:8000/watch/index.html)
5. **Choose the matching License File, click Start and allow the camera.**
   Place your hand or wrist near the center of the camera view.

You should see the camera image and colored pose axes when a pose is detected.
Click **Stop** when finished or before switching products.

Keep the server running while using the sample. Open the localhost address;
opening the HTML file directly does not work. For a phone, use an
[HTTPS deployment](package-reference.md#test-on-another-device) permitted by your license.

If the sample does not start, see [troubleshooting](troubleshooting.md).
Package files, version checks and v3/v5 model compatibility are explained in the
[package reference](package-reference.md).

**Next: [learn the three controls](controls.md).**
