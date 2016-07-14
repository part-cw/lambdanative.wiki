# [(dmencode . args)](../blob/master/modules/uiform/uiform.scm)
The [uiform](Index-of-Module-uiform) **dmencode** element creates a data matrix 2D barcode from a string.

|Parameter | Default | Description |
|:--------:|--------|-------------|
| text | #f | String to be encoded |

### Example
Example 1: A complete page with data matrix encoding and decoding, from [LNhealth](https://github.com/part-cw/LNhealth)'s [apps/WidgetDemo](../../../LNhealth/blob/master/apps/WidgetDemo/sandbox/main.sx)

    (ex_barcodes
      "Barcodes"
      ("Prev" ex_camera)
      ("Next" ex_sensors)
      (spacer)
      (label text "Data Matrix Barcode:")
      (spacer)
      (dmencode text "http://lambdanative.org")
      (spacer)
      (label text "Touch button to take photo and\nscan it for DM barcode:" wrap #t)
      (spacer)
      (dmdecode id dmtest default "<no code>")
      (spacer)
    )
