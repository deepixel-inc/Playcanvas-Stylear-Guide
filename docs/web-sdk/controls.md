# Tracking, Smoothness and confidence

[Tutorial home](README.md) · [Previous: integration](integration.md) ·
[Next: API reference](api-reference.md)

These controls do different jobs. Start with supplied defaults and change one
setting at a time on comparable frames.

| Control | Default | Range | Purpose |
| --- | --- | --- | --- |
| Tracking | On | Boolean | Enable/bypass native temporal corrections |
| Smoothness | 50 | 0–100 | Adjust the native temporal filtering profile |
| Detection threshold | 0.57 | 0–1 | Set Watch initial detection confidence |

## Tracking

```js
await tracker.setTrackingEnabled(false);
console.log(await tracker.trackingEnabled()); // false
await tracker.setTrackingEnabled(true);
```

Off continues live inference with native temporal corrections bypassed. It does
not stop the camera or turn each frame into independent still-image detection.
Use it to compare raw and filtered outputs.

## Smoothness

```js
await tracker.setSmoothness(50);
console.log(await tracker.smoothness()); // 50
```

Native owns this setting and its mapping. Higher levels generally favor stability
over response speed. Level 0 still filters; use Tracking Off to compare raw
inference. Ring and Watch have their own native profiles.

Changes while Off are saved for the next On:

```js
await tracker.setTrackingEnabled(false);
await tracker.setSmoothness(75);
await tracker.setTrackingEnabled(true); // applies the saved level 75
```

Use finite numbers 0–100; invalid values reject. Forward UI changes directly to
this method. Do not recreate its map with individual filter flags or add another
pose smoother.

## Watch detection threshold

This method applies to Watch, including its worker client:

```js
await watch.setDetectionThreshold(0.57);
const threshold = await watch.detectionThreshold(); // 0.57
```

Lower cutoffs can admit more weak estimates and false poses. Higher cutoffs can
miss real wrists or delay acquisition. The setting works with Tracking On/Off
and does not change Smoothness or trained model contents.

The value is not an accuracy percentage and does not smooth accepted raw poses.
Tracking/relock logic can behave differently from independent initial detection.
Acquisition and persistence depend on the input.

Pass a finite number. Native clamps finite values to 0–1; the adapter rejects
nonfinite inputs. Ring rejects this Watch-only control.

To try a more selective cutoff, change it explicitly and then restore the
baseline before comparing another setting:

```js
await watch.setDetectionThreshold(0.65);
// Compare on the same input and keep missed/false outputs visible.
await watch.setDetectionThreshold(0.57);
```

## ROI and framing

The supplied Watch configuration starts with a centered search crop and public
ROI scale 1 / X offset 0 / Y offset 0. Native derives following crops from the
wrist after acquisition. Initial acquisition can fail with a wrist near the edge
or low in the frame even when visible.

Keep these defaults while learning. Higher Smoothness cannot recover a wrist
that was not acquired. If the supplied sample also misses the pose, report the
framing/settings rather than assuming the renderer is responsible.

## Connect controls in your application

Await settings operations and handle errors. The worker serializes native calls;
the client discards results invalidated by a settings change. Apply a range
slider on its committed `change` event to avoid queuing many intermediate values.
The [camera starter](../../examples/README.md) demonstrates working controls.
