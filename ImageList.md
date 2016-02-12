Unlike object's that can be displayed, an object of type `ImageList` is created and stored for later use, used often with Notebooks.

To use it, you will need to specify a `width` and `height`, both integer fields, specifying the width and height of the images as they are displayed in the window.

Another field, called `items`, is an array or collection of string values specifying the path to each image to add.

The `name` field in this case is required for the ImageList so that it can be used later for the Notebook, for instance.

Example:

    {
        "type": "ImageList",
        "name": "BasicTools",
        "width": 16,
        "height": 16,
        "items": [ "img/saveicon.png", "img/openicon.png", "img/newicon.png" ]
    }