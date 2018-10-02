Upon first startup, the application will create a `config.json` file within the same folder as the _.exe_ file.

```json
{
    "mode": 1,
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
        "offsetX": [0, 11],
        "offsetY": [0, -65],
        "scalar": [1, 1]
    },
    "osu": {
        "mouse": true,
        "key1": 90,
        "key2": 88
    }
}
```

## General
`mode`: Current playing mode: `1` for osu!, `2` for osu!taiko, `3` for osu!catch, `4` for osu!mania. Currently, only value `1` is supported.

## Resolution
* `letterboxing`: Whether osu! is using letterboxing or not.
* `width`: osu! width resolution.
* `height`: osu! height resolution.
* `horizontalPosition`: osu! horizontal position. Leave this at `0` if you're not using letterboxing.
* `verticalPosition`: osu! vertical position. Leave this at `0` if you're not using letterboxing.

## Decoration
* `red`, `green`, `blue`: Desired background's RGB value.
* `leftHanded`: Whether you are left-handed or not. If set to `true` then flip horizontally in OBS.
* `offsetX`, `offsetY`, `scalar`: Parameters to calibrate the device's position and scaling. The first integer in each list is for calibrating the mouse (i.e. `mouse.png`), while the second is for calibrating the tablet (i.e. `tablet.png`).

## osu! mode
* `mouse`: Whether you are using a mouse.
* `key1`, `key2`: the virtual key-codes of your Key 1 and Key 2 accordingly. Use [this page](https://keycode.info/) to find your key-codes.