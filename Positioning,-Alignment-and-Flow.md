Almost every object (except for the root container) supports alignment and location, while container's support all, including flow.

## Flow
Flow is only available with containers. In the OpenFL backend, this is a Sprite. Flow and padding can also be set in the root container, which will override the locations of all the `contents`. Example:

    {
        "instanceType": "Menu",
        "flow": 0,
        "padding": 2
    }

The `flow` field is what you set to enable flow. Valid values are:

    0 - To flow from top-to-bottom.
    1 - To flow from left-to-right.

## Alignment
Location can be in the fields `x` and `y`, but you can also use alignment to aid in locating objects.

### Static alignment
What we mean by static alignment is that the object will be aligned to the left, right, top, bottom or center of its parent, without flow or relativity.

To use this form of alignment, you can use the following integer values using the `align` field. The negative values are not available on the hxWidgets backend.

    -1 - Aligns the object to the left of the screen client itself, instead of its parent. If the parent is the game screen, using this or the default alignment values will make no difference.
    -2 - Aligns the object to the top of the screen client itself, instead of its parent. If the parent is the game screen, using this or the default alignment values will make no difference.
    -3 - Aligns the object to the right of the screen client itself, instead of its parent. If the parent is the game screen, using this or the default alignment values will make no difference.
    -4 - Aligns the object to the bottom of the screen client itself, instead of its parent. If the parent is the game screen, using this or the default alignment values will make no difference.
    0 - Aligns the object to the left of its parent.
    1 - Aligns the object to the top of its parent.
    2 - Aligns the object to the right of its parent.
    3 - Aligns the object to the bottom of its parent.
    4 - Centers the object.
    5 - Centers the object only vertically.
    6 - Centers the object only horizontally.

### Relative Alignment
Relative alignment is the idea that an object can align relative from another object. This is where naming your objects comes important, since this is required by the generator to find the object you want to align to. On the hxWidgets backend, the `id` field is used instead of `name`, which is an integer value.

Again, this requires the `align` field, but instead of an integer, it is an object containing three more fields:

#### `alignment`
This is of course an integer value, which corresponds to the following:

    0 - Sets the location of the object left of the named.
    1 - Sets the location of the object above the named.
    2 - Sets the location of the object right of the named.
    3 - Sets the location of the object below the named.

This form of alignment will also ensure that the objects are aligned either vertically or horizontally centered with each other.

#### `padding`
This field adjusts the distance between the two aligned objects. Positive values will push their distance further apart, while negative will result in closer distance.

#### `name`
This is a reference to the name of the object to align to. For instance, if I have an object named `car` (a bitmap, let's say) and I wish to add a prop to it, such as a `turboBoost` (another bitmap), the following alignment result may look like this:

    "align": {
        "name": "car",
        "alignment": 0,
        "padding": -16
    }