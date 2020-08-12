# Module: [website](../blob/master/modules/website)

This modules provides support for embedding regular html/js/css websites in scheme applications.

### Functions in this module:

| Function | Short Description |
|----------|-------------------|
| [(website->table path)](website--table) | Load a website |
| [(website-serve table port)](website-serve) | Launch website |
| [(website-addhook table document proc)](website-addhook) | Install hook to dynamic document |
| [(website-addsubstitution token proc)](website-addsubstitution) | Register a content substitution hook |
| [(website-substitute data)](website-substitute) | Apply all content substitutions to website data |

