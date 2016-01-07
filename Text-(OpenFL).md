When the `type` field is assigned to `Text`, a TextField is created matching the fields within this object to the generated object.

All TextField's set `embedFonts` to `true`.

**NOTE: In order for the TextField to generate on static targets, all the fields that are not null checked will be required.**

## Structure Reference

### `fontFile`
This is required. This locates the `ttf` file to use for rendering the text.

### `fontSize`
This is required. Set the size of the font in pixels.

### `fontColor`
This is required. Set the integer value of the color for this font.

### `selectable`
Optional. A boolean value that determine if the resulting TextField is selectable.

### `multiline`
Optional. A boolean value that determine if the resulting TextField is multiline.

### `wordWrap`
Optional. A boolean value that determine if the resulting TextField is word wrapped.

### `text`
Optional. A string value that specifies what text to display.

### `fieldType`
Optional. An integer value specifying what type of TextField this is.

    0 - DYNAMIC
    1 - INPUT

Default is `DYNAMIC`.

### `autoSize`
Optional. An integer value specifying what auto size behaviour this TextField has.

    0 - NONE
    1 - LEFT
    2 - RIGHT
    3 - CENTER

Default is `NONE`.