# skia-native-aarch64-linux-1 — native generation 1

This package redistributes unmodified binaries from the [SkiaSharp project](https://github.com/mono/SkiaSharp)
(the `linux-arm64` libraries of the SkiaSharp 3.119.1 and HarfBuzzSharp 8.3.1.2 NuGet packages).
Original licenses and third-party notices are included in licenses/.
Publication awaits the full manual release gate and separate authorization.
This product includes DNG technology under license by Adobe Systems Incorporated.
Portions of this software are copyright The FreeType Project (www.freetype.org). All rights reserved.
Requires glibc >= 2.27. Unlike the x86_64 build, this build of Skia links fontconfig
(with FreeType and expat) statically, so it needs no fontconfig library from the OS;
its fontconfig reads the OS configuration from /etc/fonts. On natipkg, the loader
materializes `skia-fonts-1.conf.in` with font and cache paths in the addon font cache,
selecting it with FONTCONFIG_FILE unless that is already set.
Review item: SkiaSharp's THIRD-PARTY-NOTICES.txt does not include fontconfig's notice.
The libraries are installed directly in Racket's "lib" directory as `libSkiaSharp.so` and
`libHarfBuzzSharp.so`, their upstream names. `manifest.json` records their
provenance and checksums; it stays in the package.
