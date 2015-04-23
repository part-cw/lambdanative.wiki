# Module: [localization_gui](../blob/master/modules/localization_gui)
Dynamic widget creator using [[localization module|Index-of-Module-localization]], allowing entries in the csv language file to redirect to use textures in the STRINGS (for text that cannot be rendered with FONTS).

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(local-dynamic-label g lx ly lw lh str fnt color . alignl)](local-dynamic-label) | Creates a label with text from the localization file using either FONTS or STRINGS. |
| [(local-dynamic-button g bx by bw bh str fnt callback)](local-dynamic-button) | Creates a button with text from the localization file using either FONTS or STRINGS. |