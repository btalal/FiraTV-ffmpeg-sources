# FiraTV FFmpeg sources

This repository distributes only the open-source components used by FiraTV. The FiraTV application is proprietary and its source is not included here.

The release contains the corresponding FFmpeg/Media3 decoder sources, exact build scripts, modifications, build information and dynamically linked Android AAR.

FFmpeg is licensed under LGPL 2.1 or later. Media3 is licensed under Apache 2.0. See the accompanying license texts. No GPL or nonfree FFmpeg configuration is enabled.

## Rebuild and replace

Extract `build-sources.tar.gz` on Linux. Use the versions and configure options in BUILD_INFO.txt and the supplied build script; apply media3-changes.patch to the pinned Media3 source before linking JNI. The dynamically linked libraries are `libavcodec.so`, `libavutil.so`, `libswresample.so` and `libffmpegJNI.so` for each Android ABI.

To test a modified LGPL library, replace its corresponding `lib/<abi>/*.so` in an unsigned APK using the same library names and ABI. Re-align using Android SDK zipalign and sign using apksigner with your own test key. The modified package cannot update an installation signed by the FiraTV publisher: use a separate test device or uninstall the original first, after backing up any needed settings. No FiraTV production signing key is necessary. For split APK installs, replace and sign all matching splits consistently.

Recipients may modify the LGPL libraries and reverse engineer the combined work for debugging such modifications under the LGPL. FiraTV terms must not restrict those rights.

This source distribution provides no channels, playlists, credentials or audiovisual subscription content.
