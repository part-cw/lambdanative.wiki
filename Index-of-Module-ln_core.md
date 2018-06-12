# Module: [ln_core](../blob/master/modules/ln_core)
The ln_core module provides basic functionality used by all applications. E.g. math routines, string manipulation routines, time routines, sorting algorithms, logging infrastructure, among others. This module is **REQUIRED** for most if not all application.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(color-alpha x)](color-alpha) | Returns the alpha component of a given color |
| [(color-blue x)](color-blue) | Returns the blue component of a given color |
| [(color-green x)](color-green) | Returns the green component of a given color |
| [(color-red x)](color-red) | Returns the red component of a given color |
| [(color-rgba r g b a)](color-rgba) | Constructs a color from given components (0-255), including transparency |
| [(color-rgb r g b)](color-rgb) | Constructs a color from given components (0-255) |
| [(color-rgbf r g b)](color-rgbf) | Constructs a color from given components (0-1.) |
| [(color-rgbaf r g b a)](color-rgbaf) | Constructs a color from given components (0-1.), including transparency |
| [(color-gradient type value)](color-gradient) | Returns a color based on the gradient type |
| [(color-mix c1 c2 w)](color-mix) | Mix two colors in rgb space |
| [(color-shade c w)](color-shade) | Apply a weight to a color (shading) |
| [(color-fade c f)](color-fade) | Apply transparency to a color |
| [(make-colorflutter color1 color2 transistiontime)](make-colorflutter) | Set up a fluttering (oscillating) colour based on the given two colors |
| [(colorflutter idx)](colorflutter) | Return fluttering colors |
| [(rgb->hsv rgb)](rgb--hsv) | Convert rbg list to hsv list (255 based) |
| [(hsv->rgb hsv)](hsv--rgb) | Convert hsv list to rgb list (255 based) |
| [(color-mixhsv c1 c2 w)](color-mixhsv) | Mix two colors in hsv space |
| [(compress-file src dst)](compress-file) | Compresses a file to a compressed file |
| [(decompress-file src dst)](decompress-file) | Uncompresses a compressed file to a new file |
| [(quick-compress src)](quick-compress) | Compresses a file |
| [(quick-decompress dst)](quick-decompress) | Uncompresses a file |
| [(float->string x p)](float--string) | Convert number to string, specifying the maximum number of digits after the decimal point |
| [(float->zeropaddedstring x p)](float--zeropaddedstring) | Convert a number to string, specifying the exact number of digits after the decimal point |
| [(float->choppedstring v p)](float--choppedstring) | Convert number to string, specifying the exact string-length |
| [(fix n)](fix) | Change a number to a fixed point value |
| [(flo n)](flo) | Change a number to a floating point value |
| [(host-ipaddr . name)](host-ipaddr) | Returns host ip4 address as a u8vector |
| [(ipaddr->string addr)](ipaddr--string) | Convert an u8vector ip4 to a string ip4 address |
| [(foldr f base lst)](foldr) | Fold a list to the right |
| [(scale lst k)](scale) | Scales a list. (Multiply each element by k) |
| [(offset lst k)](offset) | Offsets a list (Adds k to each element) |
| [(sum-of-squares lst)](sum-of-squares) | Sum of squares in a list |
| [(sum lst)](sum) | Sum list |
| [(product lst)](product) | Product of a list |
| [(mean lst)](mean) | Mean of a list |
| [(median lst)](median) | Median of a list |
| [(first-quartile lst)](first-quartile) | Returns the first quartile of the list |
| [(third-quartile lst)](third-quartile) | Returns the third quartile of the list |
| [(interquartile lst)](interquartile) | Difference between the first and third quartiles |
| [(percentile lst prc)](percentile) | Obtain percentile value from list |
| [(variance lst)](variance) | Variance of a list |
| [(std lst)](std) | Standard deviation of a list |
| [(rms lst)](rms) | Root mean square or quadratic mean of a list |
| [(list-normalize lst)](list-normalize) | Normalize a list |
| [(list-min lst)](list-min) | Smallest element of the list |
| [(list-max lst)](list-max) | Largest element of a list |
| [(list-diff lst)](list-diff) | Calculate differences of list elements |
| [(list-dot lst1 lst2)](list-dot) | Calculate dot product/inner product of two lists |
| [(list-notempty? lst)](list-notempty?) | Checks if a list has at least one element |
| [(list-fldot flst1 flst2)](list-fldot) | Calculate dot product of two lists of floats |
| [(make-list n elem)](make-list) | Makes a list of n repeated elements |
| [(list-head l k)](list-head) | Return the first n elements of list |
| [(list-keep lst cnd)](list-keep) | Return list element(s) that meet condition |
| [(maps fcn lst)](maps) | Behaves like map but removes empty lists |
| [(list-interpolate lst x0)](list-interpolate) | Interpolate list elements |
| [(list-resample lst n)](list-resample) | Resample a list by linear interpolation |
| [(sublist lst start end)](sublist) | Returns a part of a list |
| [(list-remove-duplicates lst)](list-remove-duplicates) | Removes duplicate elements from a list |
| [(list-delete-item lst item)](list-delete-item) | Remove an item from a list |
| [(list-set! lst pos item)](list-set!) | Replaces a list item |
| [(list-pos lst element)](list-pos) | Determine the position of an element in a list |
| [(listlist? obj)](listlist?) | Check if an object is a list of lists |
| [(listlist-map m ll)](listlist-map) | Apply mapping to list of lists |
| [(listlist-apply f ll)](listlist-apply) | Apply a function to a list of lists |
| [(listlist-transpose lst)](listlist-transpose) | Transpose a list of lists |
| [(listlist-flatten lst)](listlist-flatten) | Flatten a list of lists |
| [(listlist-add m1 m2)](listlist-add) | Add two matrices (list of lists) |
| [(listlist-subtract m1 m2)](listlist-subtract) | Subtract matrix (list of lists) from matrix |
| [(listlist-scale m n)](listlist-scale) | Scale a matrix (list of lists) by value |
| [(listlist-multiply m1 m2)](listlist-multiply) | Multiply two matrices (list of lists) |
| [(listlist-determinant m)](listlist-determinant) | Return the determinant of a matrix (list of lists) |
| [(listlist-cofactor m)](listlist-cofactor) | Obtain the cofactor of a matrix (list of lists) |
| [(listlist-inverse m)](listlist-inverse) | Invert a matrix (list of lists) |
| [(listlist-ref m row col)](listlist-ref) | Reference a value in a matrix (list of lists) |
| [(listlist-set! m row col)](listlist-set!) | Set a value in a matrix (list of lists) |
| [(sort lst cmp)](sort) | Sorts a list |
| [(vector-map fcn vec . vectors)](vector-map) | Map for vectors |
| [(vector-foldr fcn base vec)](vector-foldr) | Fold a vector to the right |
| [(vector-scale vec k)](vector-scale) | Scales a vector (Multiply each element by k) |
| [(vector-offset vec k)](vector-offset) | Offsets a vector (Adds k to each element) |
| [(vector-sum vec)](vector-sum) | Sum of a vector |
| [(vector-product vec)](vector-product) | Product of a vector |
| [(vector-mean vec)](vector-mean) | Mean of a vector |
| [(vector-dot v1 v2)](vector-dot) | Dot product (inner product) of two vectors |
| [(vector-diff vec)](vector-diff) | Calculate differences of vector elements |
| [(log-debug  s v . x)](log-debug) | Log information with DEBUG prefix, if verbosity is sufficiently high |
| [(log-error  s . x)](log-error) | Log information with ERROR prefix |
| [(log-status s . x)](log-status) | Log information with STATUS prefix |
| [(log-system s . x)](log-system) | Log information with SYSTEM prefix |
| [(log-warning  s . x)](log-warning) | Log information with WARNING prefix |
| [(log-verbose n)](log-verbose) | Sets the minimum verbosity level for `log-debug` |
| [_(log-folder-cleanup)_](log-folder-cleanup) | _Internal use_: Keeps only last 10 log files. |
| [(log-trace thread)](log-trace) | _placeholder, please help expand!_ |
| [(exception->string e)](exception--string) | Convert an exception into readable string |
| [(make-safe-thread p . name)](make-safe-thread) | Wrapper for `(make-thread p . name)` that catches exceptions |
| [(logb x b)](logb) | Returns the logarithm of x in base b |
| [(log10 x)](log10) | Returns the logarithm of x in base 10 |
| [(lg x)](lg) | Returns the logarithm of x in base 2 |
| [(10log10 x)](10log10) | Returns 10 multiplied by logarithm of x in base 10 |
| [(20log10 x)](20log10) | Returns 20 multiplied by logarithm of x in base 10 |
| [(logsig x)](logsig) | Returns the floating point of a sigmoid function |
| [(sign x)](sign) | Returns the signs of a value |
| [(inverse x)](inverse) | Returns the multiplicative inverse of x |
| [(square x)](square) | Returns the square of x |
| [(sinc x)](sinc) | Returns the value of sinus cardinal function |
| [(acosh x)](acosh) | Returns the hyperbolic arcsine of x |
| [(acot x)](acot) | Returns the arccotangent of x|
| [(acoth x)](acoth) | Returns the hyperbolic arccotangent of x |
| [(acsc x)](acsc) | Returns the arccosecant of x |
| [(acsch x)](acsch) | Returns the hyperbolic arccosecant of x |
| [(asec x)](asec) | Returns the arcsecant of x |
| [(asech x)](asech) | Returns the hyperbolic arcsecant of x |
| [(asinh x)](asinh) | Returns the hyperbolic arcsine of x |
| [(atanh x)](atanh) | Returns the hyperbolic arctangent of x |
| [(cosh x)](cosh) | Returns the hyperbolic cosine of x |
| [(cot x)](cot) | Returns the cotangent of x |
| [(coth x)](coth) | Returns the hyperbolic cotangent of x |
| [(csc x)](csc) | Returns the cosecant of x |
| [(csch x)](csch) | Returns the hyperbolic cosecant of x |
| [(sec x)](sec) | Returns the secant of x |
| [(sech x)](sech) | Returns the hyperbolic secant of x |
| [(sinh x)](sinh) | Returns the hyperbolic arcsine of x |
| [(tanh x)](tanh) | Returns the hyperbolic tangent of x |
| [(exact-round x)](exact-round) | Returns the rounded value |
| [(exact-floor x)](exact-floor) | Returns the rounded down value |
| [(exact-ceiling x)](exact-ceiling) | Returns the rounded up value |
| [(fmodulo x y)](fmodulo) | Returns the remainder on division of x/y |
| [(ffloor x y)](ffloor) | Floor relative to multiples of a float (ffloor+fmodulo = x) |
| [(fceiling x y)](fceiling) | Ceiling relative to multiples of a float (fceiling = ffloor + y) |
| [(pos-lin x)](pos-lin) | _placeholder, please help expand!_ |
| [(lambda-fmodulo y)](lambda-fmodulo) | _placeholder, please help expand!_ |
| [(round-decimal num place)](round-decimal) | Round to decimal place |
| [(packtool-unpack file cdata)](packtool-unpack) | Extract an embedded file at startup |
| [(utf8string-length src)](utf8string-length) | Returns length of UTF8 string |
| [(utf8string->unicode src)](utf8string--unicode) | Converts a UTF8 string to Unicode |
| [(unicode->utf8string src)](unicode--utf8string) | Converts a Unicode string to UTF8 |
| [(string-trim str)](string-trim) | Removing spaces from start and end of string |
| [(string-remove-quotes str)](string-remove-quotes) | Removing quotation marks from start and end of string |
| [(string-remove-spaces str)](string-remove-spaces) | Removes all spaces from string |
| [(string-remove-char str chr)](string-remove-char) | Removes all occurrences of character chr from string |
| [(string-split str sep)](string-split) | Split a string into a list at character sep |
| [(string-upcase! str)](string-upcase!) | Convert the original string to uppercase |
| [(string-upcase str)](string-upcase) | Convert a string to uppercase |
| [(string-downcase! str)](string-downcase!) | Convert the original string to lowercase |
| [(string-downcase str)](string-downcase) | Convert a string to lowercase |
| [(string-capitalize! str)](string-capitalize!) | Convert the first letter of every word in the original string to an uppercase |
| [(string-capitalize str)](string-capitalize) | Convert the first letter of every word in a string to an uppercase |
| [(string-explode str seplst)](string-explode) | Split a string with multiple separators |
| [(string-index str a-char . comp)](string-index) | Return the index of the first occurrence of a-char in str |
| [(string-contains str pattern)](string-contains) | Return the index of the first occurrence of pattern in str |
| [(string-contains-ci str pattern)](string-contains-ci) | Return the index of the first case-insensitive occurrence of pattern in str |
| [(string-count str pattern)](string-count) | Return the number of occurrences of pattern in str |
| [(string-mapconcat sequence separator . proc)](string-mapconcat) | Return string concatenating the sequence after applying the optional procedure and separating the elements by separator |
| [(string-replace-char str oldchr newchr)](string-replace-char) | Replaces oldchr with newchr throughout a string |
| [(string-replace-substring str searchstr replacestr)](string-replace-substring) | Replaces searchstr with replacestr throughout a string |
| [(string-split-into-two str)](string-split-into-two) | Determines the best way to wrap a string between two lines. Minimizes the number of characters on each line. |
| [(string-insert-at str s i)](string-insert-at) | Inserts the string `s` after `i` characters in `str` (so the index of `s` in `str` will be `i`). |
| [(string-prefix? pattern str)](string-prefix%3F) | Checks if str begins with pattern. |
| [(string-prefix-ci? pattern str)](string-prefix-ci%3F) | Checks if str begins with pattern case-insensitive. |
| [(string-suffix? pattern str)](string-suffix%3F) | Checks if str ends with pattern. |
| [(string-suffix-ci? pattern str)](string-suffix-ci%3F) | Checks if str ends with pattern case-insensitive. |
| [(sxml->xml lst . prt)](sxml--xml) | Converts SXML to XML |
| (read-leap-second-table filename) | _SRFI-19_: Updates the leap seconds table with a tai-utc.dat file |
| (copy-time time) | _SRFI-19_: Creates a new time object, with the same time type, nanosecond, and second as time1 |
| (current-seconds) | Returns the number of seconds since 1970-01-01T00:00:00Z+00:00 |
| (current-milliseconds) | Returns the number of milliseconds since 1970-01-01T00:00:00Z+00:00 |
| (current-time-tc . clock-type) | Returns the current time in the clock type specified  |
| (time-resolution . clock-type) | _SRFI-19_: Clock resolution, in nanoseconds, of the system clock |
| (time=? time1 time2) | _SRFI-19_: #t if time1 at (equal) time2 |
| (time>? time1 time2) | _SRFI-19_: #t if time1 is after (greater than) time2 |
| (time<? time1 time2) | _SRFI-19_: #t if time1 is before (less than) time2 |
| (time>=? time1 time2) | _SRFI-19_: #t if time1 is at or after (greater than or equal to) time2 |
| (time<=? time1 time2) | _SRFI-19_: #t if time1 is before or at (less than or equal to) time2 |
| (time-difference time1 time2) | _SRFI-19_: The time-duration between time1 and time2 |
| (add-duration time1 duration) | _SRFI-19_: The time resulting from adding time-duration to time1 |
| (subtract-duration time1 duration) | _SRFI-19_: The time resulting from subtracting time-duration to time1 |
| (time-tai->time-utc time-in) | _SRFI-19_: Convert TAI time to UTC time |
| (time-utc->time-tai time-in) | _SRFI-19_: Convert UTC time to TAI time  |
| (time-monotonic->time-utc time-in) | _SRFI-19_: Convert monotonic time to UTC time |
| (time-monotonic->time-tai time-in) | _SRFI-19_: Convert monotonic time to TAI time |
| (time-utc->time-monotonic time-in) | _SRFI-19_: Convert UTC time to monotonic time |
| (time-tai->time-monotonic time-in) | _SRFI-19_: Convert TAI time to monotonic time |
| (time-tai->date time . tz-offset) | _SRFI-19_: Convert TAI time to date, using time zone offset|
| (time-utc->date time . tz-offset) | _SRFI-19_: Convert UTC time to date, using time zone offset |
| (time-monotonic->date time . tz-offset) | _SRFI-19_: Convert monotonic time to date, using time zone offset |
| (date->time-utc date) | _SRFI-19_: Convert date to UTC time  |
| (date->time-tai d) | _SRFI-19_: Convert date to TAI time |
| (date->time-monotonic date) | _SRFI-19_: Convert date to monotonic time  |
| (leap-year? date) | Test if a year is a leap year  |
| (date-year-day date) | _SRFI-19_: The ordinal day of the year of this date. January 1 is 1, etc |
| (date-week-day date) | _SRFI-19_: The day of the week of this date, where Sunday=0 |
| (date-week-number date day-of-week-starting-week) | _SRFI-19_: The ordinal week of the year which holds this date, ignoring a first partial week |
| (current-date . tz-offset) | _SRFI-19_: Date corresponding to the current UTC time |
| (date->julian-day date)] | _SRFI-19_: Convert date to Julian Day |
| (date->modified-julian-day date) | _SRFI-19_: Convert date to Modified Julian Day |
| (time-utc->julian-day time) | _SRFI-19_: Convert UTC time to Julian Day  |
| (time-utc->modified-julian-day time) | _SRFI-19_: Convert UTC time to Modified Julian Day |
| (time-tai->julian-day time) | _SRFI-19_: Convert TAI time to Julian Day |
| (time-tai->modified-julian-day time) | _SRFI-19_: Convert TAI time to Modified Julian Day |
| (time-monotonic->julian-day time) | _SRFI-19_: Convert monotonic time to Julian Day |
| (time-monotonic->modified-julian-day time) | _SRFI-19_: Convert monotonic time to Modified Julian Day |
| (julian-day->time-utc jdn) | _SRFI-19_: Convert Julian Day to UTC time |
| (julian-day->time-tai jdn) | _SRFI-19_: Convert Julian Day to TAI time |
| (julian-day->time-monotonic jdn) | _SRFI-19_: Convert Julian Day to monotonic time |
| (julian-day->date jdn . tz-offset) | _SRFI-19_: Convert Julian Day to date, , using time zone offset |
| (modified-julian-day->date jdn . tz-offset) | Convert Modified Julian Day to date, using time zone offset |
| (modified-julian-day->time-utc jdn) | _SRFI-19_: Convert Modified Julian Day to UTC time |
| (modified-julian-day->time-tai jdn) | _SRFI-19_: Convert Modified Julian Day to TAI time |
| (modified-julian-day->time-monotonic jdn) | _SRFI-19_: Convert Modified Julian Day to monotonic time |
| (current-julian-day) | _SRFI-19_: Current Julian Day |
| (current-modified-julian-day) | _SRFI-19_: Current Modified Julian Day |
| (date->string date .  format-string) | _SRFI-19_: Converts a date to a string, using the format string |
| (string->date input-string template-string) | _SRFI-19_: Converts an input string to a date, using the template string |
| [(string->seconds str fmt . tz0)](string--seconds) | Convert a string with the given format into seconds |
| [(seconds->string sec0 fmt . tz0)](seconds--string) | Convert seconds to string, specified in format |
| [(localseconds->string sec fmt)](localseconds--string) | Convert seconds to string, specified in format. Uses UTC, e.g. for relative times |
| [(time->string t fmt)](time--string) | Convert time object to string |
| [(secondselapsed->string arg1 . arg2)](secondselapsed--string) | Returns time string in hh:mm:ss format |
| [(time->timestamp arg1)](time--timestamp) | Convert time to `YYMMDD-hhmmss` string |
| [(seconds->timestamp arg1)](seconds--timestamp) | Convert time in seconds to `YYMMDD-hhmmss` string |
| [(current-time-seconds)](current-time-seconds) | Returns the current time in seconds (Unix epoch). Consider `##now` instead |
| [(function-exists? str)](function-exists?) | Tests if a function named str exists |
| [(u8data)](u8data) | Create a u8data structure |
| [(u8vector->u8data v . l)](u8vector--u8data) | Convert a u8vector to u8data |
| [(subu8data data start end)](subu8data) | Create a subset of u8data |
| [(u8data-skip data count)](u8data-skip) | Jump to a point in u8data |
| [(u8data-ref data idx)](u8data-ref) | Look up a value at particular index in the u8data |
| [(u8data-set! data idx val)](u8data-set!) | Set u8data value |
| [(u8data-length data)](u8data-length) | Return a u8data length |
| [(u8data-u8 buf)](u8data-u8) | Return an unsigned 8-bit integer |
| [(u8data-s8 buf)](u8data-s8) | Return an signed 8-bit integer |
| [(u8data-u16 v)](u8data-u16) | Return an unsigned 16-bit integer |
| [(u8data-s16 buf)](u8data-s16) | Return an signed 16-bit integer |
| [(u8data-u32 v)](u8data-u32) | Return an unsigned 32-bit integer |
| [(u8data-s32 buf)](u8data-s32) | Return a signed 32-bit integer |
| [(u8data-le-u16 v)](u8data-le-u16) | Return an unsigned little endian 16-bit integer |
| [(u8data-le-s16 buf)](u8data-le-s16) | Return a signed little endian 16-bit integer |
| [(u8data-le-u32 v)](u8data-le-u32) | Return an unsigned little endian 32-bit integer |
| [(u8data-le-s32 buf)](u8data-le-s32) | Return a signed little endian 32-bit integer |
| [(u8data->u8vector data)](u8data--u8vector) | Convert u8data to u8vector |
| [(u8data-f32 u)](u8data-f32) | Return a 32-bit floating point |
| [(u8data-f64 u)](u8data-f64) | Returns a 64-bit floating point |
| [(u8vector-compress inbuf)](u8vector-compress) | Returns a compressed vector |
| [(u8vector-decompress inbuf)](u8vector-decompress) | Returns a decompressed vector |
| [(u8vector-crc32 v)](u8vector-crc32) | Return a 32bit cyclic redundancy checksum |
| [(u8vector-crc16-ccitt v)](u8vector-crc16-ccitt) | Return a CCITT 16bit cyclic redundancy checksum |
| [(u8vector-crc8 v)](u8vector-crc8) | Return a 8bit cyclic redundancy checksum |
| [(string->u8vector str)](string--u8vector) | Convert a string to u8vector |
| [(u8vector->string vec)](u8vector--string) | Convert a u8vector to string. Terminates string at first #\0 |
| [(u8vector->file u8v filename)](u8vector--file) | Write a u8vector to a file |
| [(u8vector->u16 v . ofs)](u8vector--u16) | Convert a u8vector to an 16bit unsigned integer |
| [(u8vector->u24 v . ofs)](u8vector--u24) | Convert a u8vector to an 24bit unsigned integer |
| [(u8vector->u32 v . ofs)](u8vector--u32) | Convert a u8vector to an 32bit unsigned integer |
| [(u8vector->u48 v . ofs)](u8vector--u48) | Convert a u8vector to an 48bit unsigned integer |
| [(u8vector->u64 v . ofs)](u8vector--u64) | Convert a u8vector to an 64bit unsigned integer |
| [(u8vector->u96 v . ofs)](u8vector--u96) | Convert a u8vector to an 96bit unsigned integer |
| [(u16->u8vector v)](u16--u8vector) | Convert a 16bit unsigned integer to a u8vector |
| [(u24->u8vector v)](u24--u8vector) | Convert a 24bit unsigned integer to a u8vector |
| [(u32->u8vector v)](u32--u8vector) | Convert a 32bit unsigned integer to a u8vector |
| [(u48->u8vector v)](u48--u8vector) | Convert a 48bit unsigned integer to a u8vector |
| [(u64->u8vector v)](u64--u8vector) | Convert a 64bit unsigned integer to a u8vector |
| [(u96->u8vector v)](u96--u8vector) | Convert a 96bit unsigned integer to a u8vector |
| [(u8vector->s16 v . ofs)](u8vector--s16) | Convert a u8vector to an 16bit signed integer |
| [(u8vector->s24 v . ofs)](u8vector--s24) | Convert a u8vector to an 24bit signed integer |
| [(u8vector->s32 v . ofs)](u8vector--s32) | Convert a u8vector to an 32bit signed integer |
| [(u8vector->s48 v . ofs)](u8vector--s48) | Convert a u8vector to an 48bit signed integer |
| [(u8vector->s64 v . ofs)](u8vector--s64) | Convert a u8vector to an 64bit signed integer |
| [(u8vector->s96 v . ofs)](u8vector--s96) | Convert a u8vector to an 96bit signed integer |
| [(s16->u8vector v)](s16--u8vector) | Convert a 16bit signed integer to a u8vector |
| [(s24->u8vector v)](s24--u8vector) | Convert a 24bit signed integer to a u8vector |
| [(s32->u8vector v)](s32--u8vector) | Convert a 32bit signed integer to a u8vector |
| [(s48->u8vector v)](s48--u8vector) | Convert a 48bit signed integer to a u8vector |
| [(s64->u8vector v)](s64--u8vector) | Convert a 64bit signed integer to a u8vector |
| [(s96->u8vector v)](s96--u8vector) | Convert a 96bit signed integer to a u8vector |
| [(unit-test n . x)](unit-test) | Add / run a unit-test |
| [(unit-test-all)](unit-test-all) | Run all registered unit tests |