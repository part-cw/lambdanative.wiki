# [(system-cmdarg)](../blob/master/modules/config/config.scm)

Returns the first command line argument on Linux, Windows and Mac OS X, `#f` if none is available.

### Example

```
../DemoConsole.app/DemoConsole arg1
DemoConsole
> (system-cmdarg)
"arg1"
> ,q
../DemoConsole.app/DemoConsole
DemoConsole
> (system-cmdarg)
#f
> ,q
```
