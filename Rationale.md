This page is **not** a rationale for Hedley in general, it is the rationale for certain implementation decisions in Hedley.  We don't want to put a ton of comments in the header, so we are creating this page to link to from the header.

# HEDLEY_UNREACHABLE

For platforms which don't support `__builtin_unreachable` (GCC) or `__assume` (MSVC), we use `assert(0)`.  However, if `NDEBUG` is defined, this will compile down to `((void)0)` (specified by the C standard), and some compilers may complain about control reaching the end of a non-void function (some older versions of clang, at least, fall into this category).

Usually one would simply use `abort()` instead of `assert(0)`, which is what we do if `stdlib.h` has already been included.  However, we can't just include `stdlib.h` since on some platforms you can alter the functionality in `stdlib.h` by defining certain macros (i.e., `_GNU_SOURCE`, `_POSIX_SOURCE`, `_BSD_SOURCE`…).  If we include `stdlib.h` in Hedley it may ruin things if the users includes Hedley before defining those, and including `stdlib.h` again later on will have no effect since it is guarded against multiple inclusions.

According to the C standards, `assert.h` can be included multiple times, and each time the `assert` macro is re-declared based on the value of `NDEBUG`.  So, if we need to fall back on `assert`, we make sure `NDEBUG` is not defined before including `assert.h`.  If we have to undefined it before including `assert.h` we do so, then redefine it and include `assert.h` again to wipe out our changes.

There is one case this doesn't cover: if the user defines (or undefines) `NDEBUG` *after* including `assert.h`, but does not re-include `assert.h` before including Hedley, then Hedley will indirectly redefine `assert` to a value other than the original one.