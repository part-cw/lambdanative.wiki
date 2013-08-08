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
| [(sum-of-squares lst)](Function-65) | _placeholder, please help expand!_ |
| [(sum lst)](Function-66) | _placeholder, please help expand!_ |
| [(product lst)](Function-67) | _placeholder, please help expand!_ |
| [(mean lst)](Function-68) | _placeholder, please help expand!_ |
| [(median lst)](Function-69) | _placeholder, please help expand!_ |
| [(first-quartile lst)](Function-70) | _placeholder, please help expand!_ |
| [(third-quartile lst)](Function-71) | _placeholder, please help expand!_ |
| [(interquartile lst)](Function-72) | _placeholder, please help expand!_ |
| [(variance lst)](Function-73) | _placeholder, please help expand!_ |
| [(std lst)](Function-74) | _placeholder, please help expand!_ |
| [(rms lst)](Function-75) | _placeholder, please help expand!_ |
| [(list-normalize lst)](Function-76) | _placeholder, please help expand!_ |
| [(list-min lst)](Function-77) | _placeholder, please help expand!_ |
| [(list-max lst)](Function-78) | _placeholder, please help expand!_ |
| [(make-list n elem)](Function-79) | _placeholder, please help expand!_ |
| [(list-head l k)](Function-80) | _placeholder, please help expand!_ |
| [(list-keep lst cnd)](Function-81) | _placeholder, please help expand!_ |
| [(maps fcn lst)](Function-82) | _placeholder, please help expand!_ |
| [(list-interpolate lst x0)](Function-83) | _placeholder, please help expand!_ |
| [(list-resample lst n)](Function-84) | _placeholder, please help expand!_ |
| [(sublist lst start end)](Function-85) | _placeholder, please help expand!_ |
| [(list-remove-duplicates lst)](Function-86) | _placeholder, please help expand!_ |
| [(list-delete-item lst item)](Function-87) | _placeholder, please help expand!_ |
| [(list-set! lst pos item)](Function-88) | _placeholder, please help expand!_ |
| [(list-pos lst element)](Function-89) | _placeholder, please help expand!_ |
| [(log-debug  s v . x)](Function-90) | _placeholder, please help expand!_ |
| [(log-folder-cleanup)](Function-91) | _placeholder, please help expand!_ |
| [(log-trace thread)](Function-92) | _placeholder, please help expand!_ |
| [(exception->string e)](Function-93) | _placeholder, please help expand!_ |
| [(exception-handler e)](Function-94) | _placeholder, please help expand!_ |
| [(make-safe-thread p . name)](Function-95) | _placeholder, please help expand!_ |
| [(logb x b)](Function-96) | _placeholder, please help expand!_ |
| [(log10 x)](Function-97) | _placeholder, please help expand!_ |
| [(lg x)](Function-98) | _placeholder, please help expand!_ |
| [(10log10 x)](Function-99) | _placeholder, please help expand!_ |
| [(20log10 x)](Function-100) | _placeholder, please help expand!_ |
| [(logsig x)](Function-101) | _placeholder, please help expand!_ |
| [(sign x)](Function-102) | _placeholder, please help expand!_ |
| [(inverse x)](Function-103) | _placeholder, please help expand!_ |
| [(square x)](Function-104) | _placeholder, please help expand!_ |
| [(sinc x)](Function-105) | _placeholder, please help expand!_ |
| [(exact-round x)](Function-106) | _placeholder, please help expand!_ |
| [(exact-floor x)](Function-107) | _placeholder, please help expand!_ |
| [(exact-ceiling x)](Function-108) | _placeholder, please help expand!_ |
| [(fmodulo x y)](Function-109) | _placeholder, please help expand!_ |
| [(ffloor x y)](Function-110) | _placeholder, please help expand!_ |
| [(fceiling x y)](Function-111) | _placeholder, please help expand!_ |
| [(pos-lin x)](Function-112) | _placeholder, please help expand!_ |
| [(lambda-fmodulo y)](Function-113) | _placeholder, please help expand!_ |
| [(round-decimal num place)](Function-114) | _placeholder, please help expand!_ |
| [(string-trim str)](Function-115) | _placeholder, please help expand!_ |
| [(string-remove-qoutes str)](Function-116) | _placeholder, please help expand!_ |
| [(string-remove-spaces str)](Function-117) | _placeholder, please help expand!_ |
| [(string-remove-char str chr)](Function-118) | _placeholder, please help expand!_ |
| [(string-upcase! str)](Function-119) | _placeholder, please help expand!_ |
| [(string-upcase str)](Function-120) | _placeholder, please help expand!_ |
| [(string-downcase! str)](Function-121) | _placeholder, please help expand!_ |
| [(string-downcase str)](Function-122) | _placeholder, please help expand!_ |
| [(string-capitalize! str)](Function-123) | _placeholder, please help expand!_ |
| [(string-capitalize str)](Function-124) | _placeholder, please help expand!_ |
| [(string-index str a-char cmp)](Function-125) | _placeholder, please help expand!_ |
| [(string-count str pattern)](Function-126) | _placeholder, please help expand!_ |
| [(string-mapconcat sequence separator . proc)](Function-127) | _placeholder, please help expand!_ |
| [(string-replace-char str oldchr newchr)](Function-128) | _placeholder, please help expand!_ |
| [(string-replace-substring str searchstr replacestr)](Function-129) | _placeholder, please help expand!_ |
| [(string-split-into-two str)](Function-130) | _placeholder, please help expand!_ |
| [(read-leap-second-table filename)](Function-131) | _placeholder, please help expand!_ |
| [(copy-time time)](Function-132) | _placeholder, please help expand!_ |
| [(current-seconds)](Function-133) | _placeholder, please help expand!_ |
| [(current-milliseconds)](Function-134) | _placeholder, please help expand!_ |
| [(current-time-tc . clock-type)](Function-135) | _placeholder, please help expand!_ |
| [(time-resolution . clock-type)](Function-136) | _placeholder, please help expand!_ |
| [(time=? time1 time2)](Function-137) | _placeholder, please help expand!_ |
| [(time>? time1 time2)](Function-138) | _placeholder, please help expand!_ |
| [(time<? time1 time2)](Function-139) | _placeholder, please help expand!_ |
| [(time>=? time1 time2)](Function-140) | _placeholder, please help expand!_ |
| [(time<=? time1 time2)](Function-141) | _placeholder, please help expand!_ |
| [(time-difference time1 time2)](Function-142) | _placeholder, please help expand!_ |
| [(time-difference! time1 time2)](Function-143) | _placeholder, please help expand!_ |
| [(add-duration time1 duration)](Function-144) | _placeholder, please help expand!_ |
| [(add-duration! time1 duration)](Function-145) | _placeholder, please help expand!_ |
| [(subtract-duration time1 duration)](Function-146) | _placeholder, please help expand!_ |
| [(subtract-duration! time1 duration)](Function-147) | _placeholder, please help expand!_ |
| [(time-tai->time-utc time-in)](Function-148) | _placeholder, please help expand!_ |
| [(time-tai->time-utc! time-in)](Function-149) | _placeholder, please help expand!_ |
| [(time-utc->time-tai time-in)](Function-150) | _placeholder, please help expand!_ |
| [(time-utc->time-tai! time-in)](Function-151) | _placeholder, please help expand!_ |
| [(time-monotonic->time-utc time-in)](Function-152) | _placeholder, please help expand!_ |
| [(time-monotonic->time-utc! time-in)](Function-153) | _placeholder, please help expand!_ |
| [(time-monotonic->time-tai time-in)](Function-154) | _placeholder, please help expand!_ |
| [(time-monotonic->time-tai! time-in)](Function-155) | _placeholder, please help expand!_ |
| [(time-utc->time-monotonic time-in)](Function-156) | _placeholder, please help expand!_ |
| [(time-utc->time-monotonic! time-in)](Function-157) | _placeholder, please help expand!_ |
| [(time-tai->time-monotonic time-in)](Function-158) | _placeholder, please help expand!_ |
| [(time-tai->time-monotonic! time-in)](Function-159) | _placeholder, please help expand!_ |
| [(time-tai->date time . tz-offset)](Function-160) | _placeholder, please help expand!_ |
| [(time-utc->date time . tz-offset)](Function-161) | _placeholder, please help expand!_ |
| [(time-monotonic->date time . tz-offset)](Function-162) | _placeholder, please help expand!_ |
| [(date->time-utc date)](Function-163) | _placeholder, please help expand!_ |
| [(date->time-tai d)](Function-164) | _placeholder, please help expand!_ |
| [(date->time-monotonic date)](Function-165) | _placeholder, please help expand!_ |
| [(leap-year? date)](Function-166) | _placeholder, please help expand!_ |
| [(date-year-day date)](Function-167) | _placeholder, please help expand!_ |
| [(date-week-day date)](Function-168) | _placeholder, please help expand!_ |
| [(date-week-number date day-of-week-starting-week)](Function-169) | _placeholder, please help expand!_ |
| [(current-date . tz-offset)](Function-170) | _placeholder, please help expand!_ |
| [(date->julian-day date)](Function-171) | _placeholder, please help expand!_ |
| [(date->modified-julian-day date)](Function-172) | _placeholder, please help expand!_ |
| [(time-utc->julian-day time)](Function-173) | _placeholder, please help expand!_ |
| [(time-utc->modified-julian-day time)](Function-174) | _placeholder, please help expand!_ |
| [(time-tai->julian-day time)](Function-175) | _placeholder, please help expand!_ |
| [(time-tai->modified-julian-day time)](Function-176) | _placeholder, please help expand!_ |
| [(time-monotonic->julian-day time)](Function-177) | _placeholder, please help expand!_ |
| [(time-monotonic->modified-julian-day time)](Function-178) | _placeholder, please help expand!_ |
| [(julian-day->time-utc jdn)](Function-179) | _placeholder, please help expand!_ |
| [(julian-day->time-tai jdn)](Function-180) | _placeholder, please help expand!_ |
| [(julian-day->time-monotonic jdn)](Function-181) | _placeholder, please help expand!_ |
| [(julian-day->date jdn . tz-offset)](Function-182) | _placeholder, please help expand!_ |
| [(modified-julian-day->date jdn . tz-offset)](Function-183) | _placeholder, please help expand!_ |
| [(modified-julian-day->time-utc jdn)](Function-184) | _placeholder, please help expand!_ |
| [(modified-julian-day->time-tai jdn)](Function-185) | _placeholder, please help expand!_ |
| [(modified-julian-day->time-monotonic jdn)](Function-186) | _placeholder, please help expand!_ |
| [(current-julian-day)](Function-187) | _placeholder, please help expand!_ |
| [(current-modified-julian-day)](Function-188) | _placeholder, please help expand!_ |
| [(date->string date .  format-string)](Function-189) | _placeholder, please help expand!_ |
| [(string->date input-string template-string)](Function-190) | _placeholder, please help expand!_ |
| [(string->seconds str fmt . tz0)](Function-191) | _placeholder, please help expand!_ |
| [(seconds->string sec0 fmt . tz0)](Function-192) | _placeholder, please help expand!_ |
| [(localseconds->string sec fmt)](Function-193) | _placeholder, please help expand!_ |
| [(time->string t fmt)](Function-194) | _placeholder, please help expand!_ |
| [(secondselapsed->string arg1 . arg2)](Function-195) | _placeholder, please help expand!_ |
| [(time->timestamp arg1)](Function-196) | _placeholder, please help expand!_ |
| [(seconds->timestamp arg1)](Function-197) | _placeholder, please help expand!_ |
| [(current-time-seconds)](Function-198) | _placeholder, please help expand!_ |
| [(u8data)](Function-199) | _placeholder, please help expand!_ |
| [(u8vector->u8data v . l)](Function-200) | _placeholder, please help expand!_ |
| [(subu8data data start end)](Function-201) | _placeholder, please help expand!_ |
| [(u8data-skip data count)](Function-202) | _placeholder, please help expand!_ |
| [(u8data-ref data idx)](Function-203) | _placeholder, please help expand!_ |
| [(u8data-set! data idx val)](Function-204) | _placeholder, please help expand!_ |
| [(u8data-length data)](Function-205) | _placeholder, please help expand!_ |
| [(u8data-u8 buf)](Function-206) | _placeholder, please help expand!_ |
| [(u8data-s8 buf)](Function-207) | _placeholder, please help expand!_ |
| [(u8data-u16 v)](Function-208) | _placeholder, please help expand!_ |
| [(u8data-s16 buf)](Function-209) | _placeholder, please help expand!_ |
| [(u8data-u32 v)](Function-210) | _placeholder, please help expand!_ |
| [(u8data-s32 buf)](Function-211) | _placeholder, please help expand!_ |
| [(u8data-le-u16 v)](Function-212) | _placeholder, please help expand!_ |
| [(u8data-le-s16 buf)](Function-213) | _placeholder, please help expand!_ |
| [(u8data-le-u32 v)](Function-214) | _placeholder, please help expand!_ |
| [(u8data-le-s32 buf)](Function-215) | _placeholder, please help expand!_ |
| [(u8data->u8vector data)](Function-216) | _placeholder, please help expand!_ |
| [(u8data-f32 u)](Function-217) | _placeholder, please help expand!_ |
| [(u8data-f64 u)](Function-218) | _placeholder, please help expand!_ |
| [(u8vector-compress inbuf)](Function-219) | _placeholder, please help expand!_ |
| [(u8vector-decompress inbuf)](Function-220) | _placeholder, please help expand!_ |
| [(u8vector-crc32 v)](Function-221) | _placeholder, please help expand!_ |
| [(u8vector-crc8 v)](Function-222) | _placeholder, please help expand!_ |
| [(string->u8vector str)](Function-223) | _placeholder, please help expand!_ |
| [(u8vector->string vec)](Function-224) | _placeholder, please help expand!_ |
| [(u8vector->file u8v filename)](Function-225) | _placeholder, please help expand!_ |
| [(u8vector->u16 v . ofs)](Function-227) | _placeholder, please help expand!_ |
| [(u8vector->u24 v . ofs)](Function-228) | _placeholder, please help expand!_ |
| [(u8vector->u32 v . ofs)](Function-229) | _placeholder, please help expand!_ |
| [(u8vector->u48 v . ofs)](Function-230) | _placeholder, please help expand!_ |
| [(u8vector->u64 v . ofs)](Function-231) | _placeholder, please help expand!_ |
| [(u8vector->u96 v . ofs)](Function-232) | _placeholder, please help expand!_ |
| [(u16->u8vector v)](Function-234) | _placeholder, please help expand!_ |
| [(u24->u8vector v)](Function-235) | _placeholder, please help expand!_ |
| [(u32->u8vector v)](Function-236) | _placeholder, please help expand!_ |
| [(u48->u8vector v)](Function-237) | _placeholder, please help expand!_ |
| [(u64->u8vector v)](Function-238) | _placeholder, please help expand!_ |
| [(u96->u8vector v)](Function-239) | _placeholder, please help expand!_ |
| [(u8vector->s16 v . ofs)](Function-244) | _placeholder, please help expand!_ |
| [(u8vector->s24 v . ofs)](Function-245) | _placeholder, please help expand!_ |
| [(u8vector->s32 v . ofs)](Function-246) | _placeholder, please help expand!_ |
| [(u8vector->s48 v . ofs)](Function-247) | _placeholder, please help expand!_ |
| [(u8vector->s64 v . ofs)](Function-248) | _placeholder, please help expand!_ |
| [(u8vector->s96 v . ofs)](Function-249) | _placeholder, please help expand!_ |
| [(s16->u8vector v)](Function-250) | _placeholder, please help expand!_ |
| [(s24->u8vector v)](Function-251) | _placeholder, please help expand!_ |
| [(s32->u8vector v)](Function-252) | _placeholder, please help expand!_ |
| [(s48->u8vector v)](Function-253) | _placeholder, please help expand!_ |
| [(s64->u8vector v)](Function-254) | _placeholder, please help expand!_ |
| [(s96->u8vector v)](Function-255) | _placeholder, please help expand!_ |
