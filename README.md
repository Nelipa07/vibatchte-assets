# vibatchte-assets

Static ffmpeg / ffprobe binaries for macOS arm64 (Apple Silicon), used by
ViBatchte as external sidecar processes. Downloaded once on first launch.

## ffmpeg-8.1-macos-arm64

Repackaged from https://www.osxexperts.net/ — files `ffmpeg81arm.zip` and
`ffprobe81arm.zip`, built by Helmut Tessarek. Repackaging is a junk-paths
zip of the two binaries; the binaries themselves are not modified.

- **Version:** ffmpeg 8.1
- **Archive:** `vibatchte-sidecars-macos-arm64-v8.1.zip`
- **SHA-256:** `3b9b6fe6af1dd1f2fe527532f4369c5ff55d48668009dcfa3948fe0bd8893025`
- **Licence:** GPL-2.0-or-later — as reported by `ffmpeg -L` and `ffprobe -L`
  on these binaries. The build uses `--enable-gpl` (libx264, libx265 and
  others) but not `--enable-version3`.
- **Licence text:** https://www.gnu.org/licenses/old-licenses/gpl-2.0.html
- **Source code:** https://ffmpeg.org/releases/ffmpeg-8.1.tar.xz
- **Build configuration:**

```
--prefix=/Volumes/tempdisk/sw --extra-cflags=-fno-stack-check --arch=arm64 --cc=/usr/bin/clang --enable-gpl --enable-libvmaf --enable-libopenjpeg --enable-libopus --enable-libmp3lame --enable-libx264 --enable-libx265 --enable-libvvenc --enable-libvpx --enable-libwebp --enable-libass --enable-libfreetype --enable-fontconfig --enable-libtheora --enable-libvorbis --enable-libsnappy --enable-libaom --enable-libvidstab --enable-libzimg --enable-libsvtav1 --enable-libharfbuzz --enable-libkvazaar --pkg-config-flags=--static --enable-ffplay --enable-neon --enable-runtime-cpudetect --disable-indev=qtkit --disable-indev=x11grab_xcb
```

ViBatchte itself is proprietary and is not a derivative work of ffmpeg: it
invokes these binaries as separate processes and does not link against them.

Note on checksums: ViBatchte verifies the SHA-256 of the archive above
before extracting. After extraction it re-signs the binaries ad-hoc, so
their on-disk checksums differ from the ones inside the archive.
