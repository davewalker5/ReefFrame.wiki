_Colour Correction_ allows you to adjust the relative contributions of the red, green and blue channels to reduce unwanted colour casts, including the pronounced blue cast found in some artificially illuminated aquarium footage.

It is also available as an optional stage in the [Enhancement Pipeline](Enhancement-Pipeline).

## Settings

| Setting                | Purpose                                   | Neutral value               |
| ---------------------- | ----------------------------------------- | --------------------------- |
| Red gain               | Adjust red channel contribution           | `1.000`                     |
| Green gain             | Adjust green channel contribution         | `1.000`                     |
| Blue gain              | Adjust blue channel contribution          | `1.000`                     |
| CRF and encoder preset | Control output encoding quality and speed | Existing operation defaults |

For each channel, `1.000` means no adjustment, a smaller value reduces its contribution and a larger value increases it.

## Limitations

Boosting weak channels can amplify noise, strong adjustments can cause clipping, and reducing a dominant channel may darken the result.

This operation does not recover colours that were never captured, and does not automatically alter contrast, brightness or gamma.
