MKV Studio

A powerful Android toolkit for Matroska (MKV) media management.

MKV Studio is an Android-focused media utility inspired by MKVToolNix. It aims to make MKV inspection, multiplexing, track management and media extraction easier on mobile devices.

Features

Media Information

- MKV, MKA and MKS file inspection
- Video and audio codec information
- Resolution, duration and frame-rate information
- FPS details, including nominal and average FPS where supported
- HDR10, HDR10+ and Dolby Vision metadata inspection where supported by the media engine

Track Management

- View video, audio and subtitle tracks
- Select All and Deselect All
- Change track order
- Edit track names and language
- Configure default and forced track flags
- Manage supported track properties

Multiplexing

- Combine video, audio and subtitle tracks
- Configure track selection before multiplexing
- Keep the Start Multiplex action easily accessible
- Preserve original streams when compatible

Extraction

- Extract supported video, audio and subtitle tracks
- Extract chapters and attachments where supported

Timestamp and FPS Tools

- Timestamp editing and stream-copy cutting where supported
- FPS and timing information
- Stream-copy operations wherever possible

Important: Changing timestamps is not the same as converting the actual frame rate. Stream-copy cuts may be limited by keyframes. Frame-accurate cuts can require re-encoding, which is not lossless.

Media Compatibility

MKV Studio aims to preserve original stream quality and supported metadata.

Actual compatibility depends on the media engine, source file and selected operation. HDR and Dolby Vision metadata preservation is not guaranteed for every workflow.

User Interface

- Android-focused interface
- Simple track selection
- Easy-to-access multiplexing controls
- Dark-theme-friendly design
- Media engine diagnostics and open-source licence information accessible through Settings

Technology

- Kotlin
- Jetpack Compose
- C++
- FFmpeg and supported native media components

FFmpeg alone is not a complete replacement for MKVToolNix.

Installation

1. Open the Releases section of this repository.
2. Download the APK provided for the required version.
3. Install it on your Android device.
4. Allow installation from your browser or file manager if Android asks.

Only install APKs from releases you trust.

Project Status

MKV Studio is under development. Features may vary between versions. Check the release notes for the functionality available in each build.

Roadmap

- Improve MKV inspection and FPS reporting
- Expand track editing and multiplexing
- Improve timestamp and cutting tools
- Expand HDR and Dolby Vision metadata support
- Improve batch processing
- Add more format compatibility
- Publish screenshots and detailed build instructions

Disclaimer

MKV Studio is an independent project inspired by the functionality of MKVToolNix. It is not an official MKVToolNix application and is not affiliated with its developers.

Third-party components remain subject to their respective licences. Their copyright and licence notices must be preserved.

Contributions

Bug reports, feature requests and contributions are welcome. Please open an issue before submitting major changes.
