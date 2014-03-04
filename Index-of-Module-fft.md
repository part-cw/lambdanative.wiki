# Module: [fft](../blob/master/modules/fft)
This module provides 1,2 and n-dimensional fast fourier transform support. The length o lists operated on needs to be powers of 2.

**Note**: This requires [libffts](http://anthonix.com/ffts/) to be included in the applications `LIBRARIES` file.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(fft lst)](Function-540) | Return the fft of a list |
| [(ifft lst)](Function-541) | Return the ifft of a list |
| [(fft2 lstlst)](Function-542) | Return the fft of a list of lists |
| [(ifft2 lstlst)](Function-543) | Return the fft of a list of lists |