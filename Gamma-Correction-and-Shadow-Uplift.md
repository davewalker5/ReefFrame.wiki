_Gamma Correction and Shadow Uplift_ adjusts midtone visibility and brings out dark-region detail without simply increasing overall brightness.

It is also available as an optional stage in the [Enhancement Pipeline](Enhance).

## Settings

| Setting                | Purpose                                                   | Initial behaviour                |
| ---------------------- | --------------------------------------------------------- | -------------------------------- |
| Gamma                  | Adjust midtones nonlinearly                               | Neutral / no intended correction |
| Shadow lift            | Preferentially brighten darker image regions              | `0` / disabled                   |
| Shadow range           | Control which tonal values are affected by shadow lifting | Conservative default             |
| CRF and encoder preset | Control output encoding quality and speed                 | Existing operation defaults      |

Gamma correction and shadow lifting can be used independently or together. Shadow lifting progressively reduces its effect towards the brighter parts of the picture.

## Notes

Increasing shadow or midtone visibility can make existing video noise more apparent.

The controls adjust the tonal response of recorded image information - they cannot reconstruct details that were absent from the source.