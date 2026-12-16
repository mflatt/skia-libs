# skia-native-x86_64-macosx-1 — native generation 1

This package redistributes binaries from the [SkiaSharp project](https://github.com/mono/SkiaSharp)
(the `osx` libraries of the SkiaSharp 3.119.1 and HarfBuzzSharp 8.3.1.2 NuGet packages).
The libraries are modified only as `manifest.json` records: thinned to x86_64 with lipo; install name changed from @rpath/<upstream name> to the bare file name; upstream signature removed; re-signed separately.
Original licenses and third-party notices are included in licenses/.
Publication awaits the full manual release gate and separate authorization.
This product includes DNG technology under license by Adobe Systems Incorporated.
Portions of this software are copyright The FreeType Project (www.freetype.org). All rights reserved.
The libraries are installed directly in Racket's "lib" directory as `libSkiaSharp.dylib` and
`libHarfBuzzSharp.dylib`, their upstream names. `manifest.json` records their
provenance and checksums; it stays in the package.
