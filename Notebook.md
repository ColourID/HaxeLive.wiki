When `type` is assigned `Notebook` you will create a component with tabs.

The `index` field will determine which tab (by index) to select as the default. This is optional.

The `imageListName` is the field that identifies what image list to use. See the [ImageList](https://github.com/ColourID/HaxeLive/wiki/ImageList) documentation for more information.

The `pages` field is an array of objects identifying the tabs.

Each page object has the following fields:

  1. `text` which is optional, is what is displayed. If not provided, the page text will be "Page" followed by the index in the array.
  2. `imageId` which is also optional, is the index of the image to display beside the text in the given image list.

In order to add contents to the page, you will need to use the `contents` field of the page object. It is perhaps best practice to create the interface in a separate JSON file to organise your project.

An example:

    {
        "type": "Notebook",
        "id": 4,
        "pages": [
            {
                "text": "General",
                "contents": [
                    {
                        "type": "GeneralTabPage"
                    }
                ]
            }
        ]
    }