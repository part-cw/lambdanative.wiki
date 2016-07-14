# [(label . camera)](../blob/master/modules/uiform/uiform.scm)
The [uiform](Index-of-Module-uiform) **camera** element captures and displays a photo.

|Parameter | Default | Description |
|:--------:|--------|-------------|
| filename | #f | JPEG image filename |
| default | "Take photo" | Text in blank image space before photo is taken |

### Example
Example 1: A complete page definition of a camera page from [LNhealth](https://github.com/part-cw/LNhealth)'s [apps/WidgetDemo](../../../LNhealth/blob/master/apps/WidgetDemo/sandbox/main.sx)

    (ex_camera
      "Camera"
      ("Prev" ex_modal)
      ("Next" ex_barcodes)
      (spacer)
      (label text "Touch below to take photo:")
      (spacer)
      (camera filename "test.png" default "photo here")
      (spacer)
    )
