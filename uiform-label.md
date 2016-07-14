# [(label . args)](../blob/master/modules/uiform/uiform.scm)
The [uiform](Index-of-Module-uiform) **label** element shows a label string.

|Parameter | Default | Description |
|:--------:|--------|-------------|
| text | "" | Label string |
| size | normal | Label size (normal, small, big) |
| wrap | #t | Wrap text if it exceeds element width |
| color | White | Font color (from [modules/ln_core/color.scm](../blob/master/modules/ln_core/color.scm)) |
| align | center | Text alignment (center, left, right) |

### Example
Example 1: Create a right-aligned label with text "label"

    (label text "label" align right)

Example 2: A complete page definition with labels, shortened from [LNhealth](https://github.com/part-cw/LNhealth)'s [apps/WidgetDemo](../../../LNhealth/blob/master/apps/WidgetDemo/sandbox/main.sx)

    (ex_labels
      "Labels"
      ("Prev" ex_textentry #f)
      ("Next" ex_boxes #f)
      (spacer)
      (label text "Default text")
      (spacer)
      (label text "Left aligned text" align left)
      (spacer)
      (label text "Right aligned text" align right)
      (spacer)
      (label align left color ,Black size small wrap #t text "Lorem ipsum dolor ...")
      (spacer)
      (label text "BIG TEXT" size big)
      (spacer)
    )
