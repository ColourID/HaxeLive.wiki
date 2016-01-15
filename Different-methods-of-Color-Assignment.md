Or "Colour" if you're British like me, you can now use three more methods of colour assignment to styles that accept it. Currently, this is only available to `fontColor` since there are no colour-related fields.

## Individual colour values
You can create an object for the field that allows you to assign a value from 0-255 for each colour. The following example makes yellow.

    {  "red": 255, "green": 255, "blue": 0 }

## Hexadecimal
Hexadecimal values are strings which are then parsed into an integer later.

The value `"0xFF0000"` becomes red.

## Colour names
You can also use the name of colours. Common ones are "black", "blue", "red", "green", "white", "purple" and "lime". You can find the names of known colours by looking [here](https://github.com/ColourID/HaxeLive/blob/master/hxlive/utils/Color.hx).