<p align="center"><a href="https://izzetemre.github.io/package-detector/"><img src="install.svg" alt="Install in TheMachine" width="260" height="52"></a></p>

# Package detector

Detects parcels: cardboard boxes and bags, for example a delivery left at your door.

A plugin for the TheMachine smart camera app.

## Install

Tap the button above on your phone. Or open TheMachine, go to Plugins, New plugin, and paste this link:

```
https://github.com/izzetemre/package-detector
```

The app shows what the plugin detects, its size and license before it downloads the model.

## Files

| File | Size | |
|---|---|---|
| `plugin.json` | | Plugin manifest |
| `model.tflite` | 10.6 MB | SHA-256 `b2243c554606efcc…` |

## Notes

- Preview release. It has not been tested for long periods on real devices; accuracy on your camera may differ.
- Any box or bag counts, not only deliveries: point the camera at the spot where parcels are left, and avoid shelves or rooms full of boxes.
- Envelopes are not detected.
- It can also fire on close-up food, laptops and kitchen appliances; use the minimum box size and consecutive frames settings.
- The model is an Ultralytics YOLO model, licensed under AGPL-3.0.

## License

AGPL-3.0, see [LICENSE](LICENSE).
