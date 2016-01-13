Themes are not overly complex, but can take some getting used to. To make life easier, theme styles are split up into two different types: `basic` and `spritesheet`.

Each style is an immediate object from the root, like so:

    {

        "myStyleName": {
            "type": "basic"
        }

    }

These names are referred to later in your UI structure. All of the appearances that you know from Text and Bitmap's are the same with some small changes.

Bitmap's are named as `bmpUpStateSource`, `bmpOverStateSource`, `bmpDownStateSource` and `bmpHitTestStateSource`.

In the case of spritesheets, you will need two fields: `source` and `setup`.

The `type` field needs to be identified as `spritesheet`. You can only have one spritesheet image per theme.

    {
        "myStyleName": {
            "type": "spritesheet",
            "source": "path/to/spritesheet.png",
            "setup": {
                "Car": {
                    "x": 0,
                    "y": 0,
                    "width": 32,
                    "height": 8
                }
            }
        }
    }

The `source` field needs to be the path to your spritesheet, and `setup` is a field with a collection of objects identifying each bitmap within the spritesheet at given locations and sizes. Because you may have different sizes for each object in the spritesheet, there is no global width or height values for this.

To use the `basic` type, your UI objects just need a reference to the name of the style you want to use. Example:

    {
           "type": "Text",
           "styleName": "textNormal"
    }

The `styleName` field in your UI objects is a reference to the name you gave each style in your Theme.

To use the `spritesheet` type, two fields are required instead of one:

 1. `styleName` just as before.
 2. and `styleValue` which is an array (currently only works for `SimpleButton` UI types).

Check the following example:

    {
           "type": "SimpleButton",
           "styleName": "ui",
           "styleValue": [ "Button", "ButtonOver", "ButtonDown" ]
    }

Each `styleValue` will take the reference to the name within `setup` of your spritesheet and get the image corresponding to it.

To use the theme, you need to reference it in the root of your UI object:

    {
        "instanceType": "MyCustomSprite",
        "name": "CustomSprite",
        "theme": "info/theme.json",
        "contents": [
            {
                "type": "SimpleButton",
                "styleName": "ui",
                ...
    }