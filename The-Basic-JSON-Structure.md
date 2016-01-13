The JSON structure has a variety of fields that are required to ensure that the scene is generated correctly.

## Structure Reference

### `name`
This is required, as it identifies the name of the Sprite when returned. Unless it is specifically the generated Sprite, the name will come in handy when adding events and changing the logic later in code.

### `contents`
This is also required, as this contains all of the objects to place inside this container, generated when the file is saved.

### `instanceType`
This is optional, but maps the generated scene for later use in other JSON files. This is where the field `requires` comes into play.

### `requires`
This is optional, and is an array of files that the current JSON file requires because the current file contains types created in another file. In the repository, an example of this can be found in `assets/info/MyBase.json` which requires `test.json` to use the `MyCustomSprite` type.

### `theme`
This is optional, and is a single reference to a file that represents the appearance for objects that reference them.