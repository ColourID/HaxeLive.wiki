There are some changes to the way that hxWidgets work versus OpenFL.

Firstly, instead of name's for object identification, the `id` field is instead required.

    {
            "id": 1,
            "type": "Label",
            "name": "lblText",
            "text": "Hello, there!",
            "x": 5,
            "y": 5
    }

However, it is still good practice to use the `name` field, and it will eventually be used for the Exporter just as it works in the OpenFL backend.

Secondly, some Alignment options don't exist for hxWidgets. All `screen` alignment options have been removed.

Themes are not included with the hxWidgets backend, and may not be necessary either.

Except for item types, everything else is still the same.

There are fewer steps to create a project with HaxeLive using the hxWidgets backend:

    import hxlive.Live;

    class Main {
        public static function main() {
            new Live("info/config.json");
        }
    }