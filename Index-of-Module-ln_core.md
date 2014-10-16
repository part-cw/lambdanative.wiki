# Module: [ln_core](../blob/master/modules/ln_core)
The ln_core module provides basic functionality used by all applications. E.g. math routines, string manipulation routines, time routines, sorting algorithms, logging infrastructure, among others. This module is **REQUIRED** for most if not all application.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(color-alpha x)](Function-32) | Returns the alpha component of a given color |
| [(color-blue x)](Function-33) | Returns the blue component of a given color |
| [(color-green x)](Function-34) | Returns the green component of a given color |
| [(color-red x)](Function-35) | Returns the red component of a given color |
| [(color-rgba r g b a)](Function-36) | Constructs a color from given components (0-255), including transparency |
| [(color-rgb r g b)](Function-37) | Constructs a color from given components (0-255) |
| [(color-rgbf r g b)](Function-38) | Constructs a color from given components (0-1.) |
| [(color-rgbaf r g b a)](Function-39) | Constructs a color from given components (0-1.), including transparency |
| [(color-gradient type value)](Function-40) | Returns a color based on the gradient type |
| [(color-mix c1 c2 w)](Function-41) | Mix two colors in rgb space |
| [(color-shade c w)](Function-42) | Apply a weight to a color (shading) |
| [(color-fade c f)](Function-43) | Apply transparency to a color |
| [(make-colorflutter color1 color2 transistiontime)](Function-44) | Set up a fluttering (oscillating) colour based on the given two colors |
| [(colorflutter idx)](Function-45) | Return fluttering colors |
| [(rgb->hsv rgb)](Function-46) | Convert rbg list to hsv list (255 based) |
| [(hsv->rgb hsv)](Function-47) | Convert hsv list to rgb list (255 based) |
| [(color-mixhsv c1 c2 w)](Function-48) | Mix two colors in hsv space |
| [(compress-file src dst)](Function-51) | Compresses a file to a compressed file |
| [(decompress-file src dst)](Function-52) | Uncompresses a compressed file to a new file |
| [(quick-compress src)](Function-53) | Compresses a file |
| [(quick-decompress dst)](Function-54) | Uncompresses a file |
| [(float->string x p)](Function-55) | Convert number to string, specifying the maximum number of digits after the decimal point |
| [(float->zeropaddedstring x p)](Function-56) | Convert a number to string, specifying the exact number of digits after the decimal point |
| [(float->choppedstring v p)](Function-57) | Convert number to string, specifying the exact string-length |
| [(fix n)](Function-58) | Change a number to a fixed point value |
| [(flo n)](Function-59) | Change a number to a floating point value |
| [(host-ipaddr . name)](Function-60) | Returns host ip4 address as a u8vector |
| [(ipaddr->string addr)](Function-61) | Convert an u8vector ip4 to a string ip4 address |
| [(foldr f base lst)](Function-62) | Fold a list to the right |
| [(scale lst k)](Function-63) | Scales a list. (Multiply each element by k) |
| [(offset lst k)](Function-64) | Offsets a list (Adds k to each element) |
| [(sum-of-squares lst)](Function-65) | Sum of squares in a list |
| [(sum lst)](Function-66) | Sum list |
| [(product lst)](Function-67) | Product of a list |
| [(mean lst)](Function-68) | Mean of a list |
| [(median lst)](Function-69) | Median of a list |
| [(first-quartile lst)](Function-70) | Returns the first quartile of the list |
| [(third-quartile lst)](Function-71) | Returns the third quartile of the list |
| [(interquartile lst)](Function-72) | Difference between the first and third quartiles |
| [(percentile lst prc)](Function-524) | Obtain percentile value from list |
| [(variance lst)](Function-73) | Variance of a list |
| [(std lst)](Function-74) | Standard deviation of a list |
| [(rms lst)](Function-75) | Root mean square or quadratic mean of a list |
| [(list-normalize lst)](Function-76) | Normalize a list |
| [(list-min lst)](Function-77) | Smallest element of the list |
| [(list-max lst)](Function-78) | Largest element of a list |
| [(list-diff lst)](list-diff) | Calculate differences of list elements |
| [(list-dot lst1 lst2)](list-dot) | Calculate dot product/inner product of two lists |
| [(list-fldot flst1 flst2)](list-fldot) | Calculate dot product of two lists of floats |
| [(make-list n elem)](Function-79) | Makes a list of n repeated elements |
| [(list-head l k)](Function-80) | Return the first n elements of list |
| [(list-keep lst cnd)](Function-81) | Return list element(s) that meet condition |
| [(maps fcn lst)](Function-82) | Behaves like map but removes empty lists |
| [(list-interpolate lst x0)](Function-83) | Interpolate list elements |
| [(list-resample lst n)](Function-84) | Resample a list by linear interpolation |
| [(sublist lst start end)](Function-85) | Returns a part of a list |
| [(list-remove-duplicates lst)](Function-86) | Removes duplicate elements from a list |
| [(list-delete-item lst item)](Function-87) | Remove an item from a list |
| [(list-set! lst pos item)](Function-88) | Replaces a list item |
| [(list-pos lst element)](Function-89) | Determine the position of an element in a list |
| [(listlist? obj)](Function-167) | Check if an object is a list of lists |
| [(listlist-map m ll)](Function-168) | Apply mapping to list of lists |
| [(listlist-apply f ll)](Function-169) | Apply a function to a list of lists |
| [(transpose lst)](Function-170) | Transpose a list of lists |
| [(flatten lst)](Function-171) | Flatten a list of lists |
| [(listlist-add m1 m2)](Function-544) | Add two matrices (list of lists) |
| [(listlist-subtract m1 m2)](Function-545) | Subtract matrix (list of lists) from matrix |
| [(listlist-scale m n)](Function-546) | Scale a matrix (list of lists) by value |
| [(listlist-multiply m1 m2)](Function-547) | Multiply two matrices (list of lists) |
| [(listlist-determinant m)](Function-548) | Return the determinant of a matrix (list of lists) |
| [(listlist-cofactor m)](Function-549) | Obtain the cofactor of a matrix (list of lists) |
| [(listlist-inverse m)](Function-550) | Invert a matrix (list of lists) |
| [(sort lst cmp)](Function-441) | Sorts a list |
| [(vector-map fcn vec . vectors)](vector-map) | Map for vectors |
| [(vector-foldr fcn base vec)](vector-foldr) | Fold a vector to the right |
| [(vector-scale vec k)](vector-scale) | Scales a vector (Multiply each element by k) |
| [(vector-offset vec k)](vector-offset) | Offsets a vector (Adds k to each element) |
| [(vector-sum vec)](vector-sum) | Sum of a vector |
| [(vector-product vec)](vector-product) | Product of a vector |
| [(vector-mean vec)](vector-mean) | Mean of a vector |
| [(vector-dot v1 v2)](vector-dot) | Dot product (inner product) of two vectors |
| [(vector-diff vec)](vector-diff) | Calculate differences of vector elements |
| [(log-debug  s v . x)](Function-90) | Log information with DEBUG prefix, if verbosity is sufficiently high |
| [(log-error  s . x)](Function-370) | Log information with ERROR prefix |
| [(log-status s . x)](Function-371) | Log information with STATUS prefix |
| [(log-system s . x)](Function-372) | Log information with SYSTEM prefix |
| [(log-warning  s . x)](Function-373) | Log information with WARNING prefix |
| [(log-verbose n)](Function-374) | Sets the minimum verbosity level for `log-debug` |
| [_(log-folder-cleanup)_](Function-91) | _Internal use_: Keeps only last 10 log files. |
| [(log-trace thread)](Function-92) | _placeholder, please help expand!_ |
| [(exception->string e)](Function-93) | Convert an exception into readable string |
| [(make-safe-thread p . name)](Function-95) | Wrapper for `(make-thread p . name)` that catches exceptions |
| [(logb x b)](Function-96) | Returns the logarithm of x in base b |
| [(log10 x)](Function-97) | Returns the logarithm of x in base 10 |
| [(lg x)](Function-98) | Returns the logarithm of x in base 2 |
| [(10log10 x)](Function-99) | Returns 10 multiplied by logarithm of x in base 10 |
| [(20log10 x)](Function-100) | Returns 20 multiplied by logarithm of x in base 10 |
| [(logsig x)](Function-101) | Returns the floating point of a sigmoid function |
| [(sign x)](Function-102) | Returns the signs of a value |
| [(inverse x)](Function-103) | Returns the multiplicative inverse of x |
| [(square x)](Function-104) | Returns the square of x |
| [(sinc x)](Function-105) | Returns the value of sinus cardinal function |
| [(acosh x)](Function-131) | Returns the hyperbolic arcsine of x |
| [(acot x)](Function-132) | Returns the arccotangent of x|
| [(acoth x)](Function-133) | Returns the hyperbolic arccotangent of x |
| [(acsc x)](Function-134) | Returns the arccosecant of x |
| [(acsch x)](Function-135) | Returns the hyperbolic arccosecant of x |
| [(asec x)](Function-136) | Returns the arcsecant of x |
| [(asech x)](Function-137) | Returns the hyperbolic arcsecant of x |
| [(asinh x)](Function-138) | Returns the hyperbolic arcsine of x |
| [(atanh x)](Function-139) | Returns the hyperbolic arctangent of x |
| [(cosh x)](Function-140) | Returns the hyperbolic cosine of x |
| [(cot x)](Function-141) | Returns the cotangent of x |
| [(coth x)](Function-142) | Returns the hyperbolic cotangent of x |
| [(csc x)](Function-143) | Returns the cosecant of x |
| [(csch x)](Function-144) | Returns the hyperbolic cosecant of x |
| [(sec x)](Function-145) | Returns the secant of x |
| [(sech x)](Function-146) | Returns the hyperbolic secant of x |
| [(sinh x)](Function-147) | Returns the hyperbolic arcsine of x |
| [(tanh x)](Function-148) | Returns the hyperbolic tangent of x |
| [(exact-round x)](Function-106) | Returns the rounded value |
| [(exact-floor x)](Function-107) | Returns the rounded down value |
| [(exact-ceiling x)](Function-108) | Returns the rounded up value |
| [(fmodulo x y)](Function-109) | Returns the remainder on division of x/y |
| [(ffloor x y)](Function-110) | Floor relative to multiples of a float (ffloor+fmodulo = x) |
| [(fceiling x y)](Function-111) | Ceiling relative to multiples of a float (fceiling = ffloor + y) |
| [(pos-lin x)](Function-112) | _placeholder, please help expand!_ |
| [(lambda-fmodulo y)](Function-113) | _placeholder, please help expand!_ |
| [(round-decimal num place)](Function-114) | Round to decimal place |
| [(packtool-unpack file cdata)](Function-173) | Extract an embedded file at startup |
| [(utf8string-length src)](Function-175) | Returns length of UTF8 string |
| [(utf8string->unicode src)](Function-176) | Converts a UTF8 string to Unicode |
| [(unicode->utf8string src)](Function-177) | Converts a Unicode string to UTF8 |
| [(string-trim str)](Function-115) | Removing spaces from start and end of string |
| [(string-remove-quotes str)](Function-116) | Removing quotation marks from start and end of string |
| [(string-remove-spaces str)](Function-117) | Removes all spaces from string |
| [(string-remove-char str chr)](Function-118) | Removes all occurrences of character chr from string |
| [(string-split str sep)](Function-149) | Split a string into a list at character sep |
| [(string-upcase! str)](Function-119) | Convert the original string to uppercase |
| [(string-upcase str)](Function-120) | Convert a string to uppercase |
| [(string-downcase! str)](Function-121) | Convert the original string to lowercase |
| [(string-downcase str)](Function-122) | Convert a string to lowercase |
| [(string-capitalize! str)](Function-123) | Convert the first letter of every word in the original string to an uppercase |
| [(string-capitalize str)](Function-124) | Convert the first letter of every word in a string to an uppercase |
| [(string-explode str seplst)](Function-150) | Split a string with multiple separators |
| [(string-index str a-char . comp)](Function-125) | Return the index of the first occurrence of a-char in str |
| [(string-contains str pattern)](Function-151) | Return the index of the first occurrence of pattern in str |
| [(string-contains-ci str pattern)](Function-152) | Return the index of the first case-insensitive occurrence of pattern in str |
| [(string-count str pattern)](Function-126) | Return the number of occurrences of pattern in str |
| [(string-mapconcat sequence separator . proc)](Function-127) | Return string concatenating the sequence after applying the optional procedure and separating the elements by separator |
| [(string-replace-char str oldchr newchr)](Function-128) | Replaces oldchr with newchr throughout a string |
| [(string-replace-substring str searchstr replacestr)](Function-129) | Replaces searchstr with replacestr throughout a string |
| [(string-split-into-two str)](Function-130) | Determines the best way to wrap a string between two lines. Minimizes the number of characters on each line. |
| [(string-prefix? pattern str)](string-prefix%3F) | Checks if str begins with pattern. |
| [(string-prefix-ci? pattern str)](string-prefix-ci%3F) | Checks if str begins with pattern case-insensitive. |
| [(string-suffix? pattern str)](string-suffix%3F) | Checks if str ends with pattern. |
| [(string-suffix-ci? pattern str)](string-suffix-ci%3F) | Checks if str ends with pattern case-insensitive. |
| [(sxml->xml lst . prt)](Function-179) | Converts SXML to XML |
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
| [(string->seconds str fmt . tz0)](Function-191) | Convert a string with the given format into seconds |
| [(seconds->string sec0 fmt . tz0)](Function-192) | Convert seconds to string, specified in format |
| [(localseconds->string sec fmt)](Function-193) | Convert seconds to string, specified in format. Uses UTC, e.g. for relative times |
| [(time->string t fmt)](Function-194) | Convert time object to string |
| [(secondselapsed->string arg1 . arg2)](Function-195) | Returns time string in hh:mm:ss format |
| [(time->timestamp arg1)](Function-196) | Convert time to `YYMMDD-hhmmss` string |
| [(seconds->timestamp arg1)](Function-197) | Convert time in seconds to `YYMMDD-hhmmss` string |
| [(current-time-seconds)](Function-198) | Returns the current time in seconds (Unix epoch). Consider `##now` instead |
| [(function-exists? str)](Function-526) | Tests if a function named str exists |
| [(u8data)](Function-199) | Create a u8data structure |
| [(u8vector->u8data v . l)](Function-200) | Convert a u8vector to u8data |
| [(subu8data data start end)](Function-201) | Create a subset of u8data |
| [(u8data-skip data count)](Function-202) | Jump to a point in u8data |
| [(u8data-ref data idx)](Function-203) | Look up a value at particular index in the u8data |
| [(u8data-set! data idx val)](Function-204) | Set u8data value |
| [(u8data-length data)](Function-205) | Return a u8data length |
| [(u8data-u8 buf)](Function-206) | Return an unsigned 8-bit integer |
| [(u8data-s8 buf)](Function-207) | Return an signed 8-bit integer |
| [(u8data-u16 v)](Function-208) | Return an unsigned 16-bit integer |
| [(u8data-s16 buf)](Function-209) | Return an signed 16-bit integer |
| [(u8data-u32 v)](Function-210) | Return an unsigned 32-bit integer |
| [(u8data-s32 buf)](Function-211) | Return a signed 32-bit integer |
| [(u8data-le-u16 v)](Function-212) | Return an unsigned little endian 16-bit integer |
| [(u8data-le-s16 buf)](Function-213) | Return a signed little endian 16-bit integer |
| [(u8data-le-u32 v)](Function-214) | Return an unsigned little endian 32-bit integer |
| [(u8data-le-s32 buf)](Function-215) | Return a signed little endian 32-bit integer |
| [(u8data->u8vector data)](Function-216) | Convert u8data to u8vector |
| [(u8data-f32 u)](Function-217) | Return a 32-bit floating point |
| [(u8data-f64 u)](Function-218) | Returns a 64-bit floating point |
| [(u8vector-compress inbuf)](Function-219) | Returns a compressed vector |
| [(u8vector-decompress inbuf)](Function-220) | Returns a decompressed vector |
| [(u8vector-crc32 v)](Function-221) | Return a 32bit cyclic redundancy checksum |
| [(u8vector-crc16-ccitt v)](Function-525) | Return a CCITT 16bit cyclic redundancy checksum |
| [(u8vector-crc8 v)](Function-222) | Return a 8bit cyclic redundancy checksum |
| [(string->u8vector str)](Function-223) | Convert a string to u8vector |
| [(u8vector->string vec)](Function-224) | Convert a u8vector to string. Terminates string at first #\0 |
| [(u8vector->file u8v filename)](Function-225) | Write a u8vector to a file |
| [(u8vector->u16 v . ofs)](Function-227) | Convert a u8vector to an 16bit unsigned integer |
| [(u8vector->u24 v . ofs)](Function-228) | Convert a u8vector to an 24bit unsigned integer |
| [(u8vector->u32 v . ofs)](Function-229) | Convert a u8vector to an 32bit unsigned integer |
| [(u8vector->u48 v . ofs)](Function-230) | Convert a u8vector to an 48bit unsigned integer |
| [(u8vector->u64 v . ofs)](Function-231) | Convert a u8vector to an 64bit unsigned integer |
| [(u8vector->u96 v . ofs)](Function-232) | Convert a u8vector to an 96bit unsigned integer |
| [(u16->u8vector v)](Function-234) | Convert a 16bit unsigned integer to a u8vector |
| [(u24->u8vector v)](Function-235) | Convert a 24bit unsigned integer to a u8vector |
| [(u32->u8vector v)](Function-236) | Convert a 32bit unsigned integer to a u8vector |
| [(u48->u8vector v)](Function-237) | Convert a 48bit unsigned integer to a u8vector |
| [(u64->u8vector v)](Function-238) | Convert a 64bit unsigned integer to a u8vector |
| [(u96->u8vector v)](Function-239) | Convert a 96bit unsigned integer to a u8vector |
| [(u8vector->s16 v . ofs)](Function-244) | Convert a u8vector to an 16bit signed integer |
| [(u8vector->s24 v . ofs)](Function-245) | Convert a u8vector to an 24bit signed integer |
| [(u8vector->s32 v . ofs)](Function-246) | Convert a u8vector to an 32bit signed integer |
| [(u8vector->s48 v . ofs)](Function-247) | Convert a u8vector to an 48bit signed integer |
| [(u8vector->s64 v . ofs)](Function-248) | Convert a u8vector to an 64bit signed integer |
| [(u8vector->s96 v . ofs)](Function-249) | Convert a u8vector to an 96bit signed integer |
| [(s16->u8vector v)](Function-250) | Convert a 16bit signed integer to a u8vector |
| [(s24->u8vector v)](Function-251) | Convert a 24bit signed integer to a u8vector |
| [(s32->u8vector v)](Function-252) | Convert a 32bit signed integer to a u8vector |
| [(s48->u8vector v)](Function-253) | Convert a 48bit signed integer to a u8vector |
| [(s64->u8vector v)](Function-254) | Convert a 64bit signed integer to a u8vector |
| [(s96->u8vector v)](Function-255) | Convert a 96bit signed integer to a u8vector |