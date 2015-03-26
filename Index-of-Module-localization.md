# Module: [localization](../blob/master/modules/localization)
Language lookup 

A simple localization database - this allows the language to be changed at runtime with local-index-set!

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(local-load fname)](local-load) | Loads the csv file that has the language strings in it. |
| [(local-index-set! index)](local-index-set!) | Sets which language to use, by default this is set to language 1. |
| [(local-get-text str)](local-get-text) | Gets the text in the current language for a given string key. |
| [(local-dynamic-label g lx ly lw lh str fnt color . alignl)](local-dynamic-label) | Creates a label with text from the localization file using either FONTS or STRINGS. |
| [(local-dynamic-button g bx by bw bh str fnt callback)](local-dynamic-button) | Creates a button with text from the localization file using either FONTS or STRINGS. |

