Welcome to the ol wiki!

FFI (Foreign Function Interface)
================================

```scheme
(import (otus ffi))
(define libm (load-dynamic-library "libm.so.6"))

(define sin (libm fft-double "sin" fft-double))
(print "(sin 2) = " (sin 2))
```

Type declarations:

char <- fft-char (fft-signed-char, fft-unsigned-char)
int <- fft-int (fft-signed-int, fft-unsigned-int)
etc.

char* <-
 * if "char*" mean a zero-ended string, then we should use "type-string". In case of unicode string the convertion "string -> utf-8 encoded string" will be done automatically by ffi library.
 * if "char*" mean a byte-stream, then we should use "type-vector". No any convertion is expected.

