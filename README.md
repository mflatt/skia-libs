# skia-native-macos-1 — native generation 1

This package redistributes unmodified binaries from the [SkiaSharp project](https://github.com/mono/SkiaSharp).
Original licenses and third-party notices are included in licenses/.
Publication awaits the full manual release gate and separate authorization.
This product includes DNG technology under license by Adobe Systems Incorporated.
Portions of this software are copyright The FreeType Project (www.freetype.org). All rights reserved.
Ordinary Linux requires OS fontconfig and glibc >= 2.27; natipkg support is declared in info.rkt.
The libraries are installed directly in Racket's "lib" directory as `libSkiaSharp.1.dylib` and
`libHarfBuzzSharp.1.dylib`, where the ".1" is the native generation. `manifest.json` records their
provenance and checksums; it stays in the package.
