Upon first startup, the application will create a `config.json` file within the same folder as the _.exe_ file.

```json
{
    "resolution": {
        "letterboxing": false,
        "width": 1920,
        "height": 1080,
        "horizontalPosition": 100,
        "verticalPosition": -100
    },
    "decoration": {
        "red": 255,
        "green": 255,
        "blue": 255,
        "leftHanded": false,
        "rgbArm": false,
        "mouseXOffset": 0,
        "mouseYOffset": 0,
        "mouseScalar": 1,
        "tabletXOffset": 11,
        "tabletYOffset": -65,
        "tabletScalar": 1
    },
    "osu": {
        "mouse": true,
        "key1": 90,
        "key2": 88
    }
}
```

## Resolution
* `letterboxing`: Whether osu! is using letterboxing or not.
* `width`: osu! width resolution.
* `height`: osu! height resolution.
* `horizontalPosition`: osu! horizontal position. Leave this at `0` if you're not using letterboxing.
* `verticalPosition`: osu! vertical position. Leave this at `0` if you're not using letterboxing.

## Decoration
* `red`, `green`, `blue`: Desired background's RGB value.
* `leftHanded`: Whether you are left-handed or not. If set to `true` then flip horizontally in OBS.
* `rgbArm`: If set to `true`, the mouse holding paw will have the same color as the background.

## osu! mode
* `mouse`: Whether you are using a mouse.
* `key1`, `key2`: the virtual key-codes of your Key 1 and Key 2 accordingly. Use [this page](https://keycode.info/) to find your key-codes.