When the `type` field is assigned to `Sprite`, a Sprite is created matching the fields within this object to the generated object.

**NOTE: In order for the Sprite to generate on static targets, all the fields that are not null checked will be required.**

## `requires`
Optional. Applies to all containers, this allows to generate Sprite's from other files and use their corresponding types in code. Best used at the root of the JSON file.

## `contents`
An array representing all the object's within this container. Higher indexes render later.

## `instanceType`
If you will be reusing the scene in other files, this is required, which identifies the type that the root container is.