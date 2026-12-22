# 2. Learn the three controls

[Tutorial home](README.md) · [Previous: run a sample](getting-started.md) ·
[Next: use the complete example](integration.md)

Start with these defaults and change one control at a time.

| Control | Default | What it does |
| --- | --- | --- |
| **Tracking** | On | Applies native temporal corrections to the pose. Off keeps detection running and shows raw inference output. |
| **Smoothness** | 50 out of 100 | Higher values generally favor steadier movement over faster response. Level 0 still filters; use Tracking Off to compare raw output. |
| **Detection threshold** | 0.57 | Watch only. A lower cutoff accepts weaker estimates and can add false poses; a higher cutoff can miss wrists or delay detection. It is not an accuracy percentage. |

Try Tracking Off and On first. Then leave it On and adjust Smoothness. Keep the
Watch threshold at **0.57** while learning; it does not smooth a pose.

Your application uses the same controls through the client:

```js
// After creating and initializing a Watch client:
await watch.setTrackingEnabled(true);
await watch.setSmoothness(50);
await watch.setDetectionThreshold(0.57); // Watch only
```

Ring uses the first two methods. Await each setting before sending the next
frame. When Tracking is Off, a Smoothness change is saved for the next On.

If a wrist is not detected, move it toward the center and keep it visible.
Smoothness cannot recover a wrist that was never detected. See
[control behavior and framing](controls-reference.md) for tuning details.

**Next: [use the complete example](integration.md).**
