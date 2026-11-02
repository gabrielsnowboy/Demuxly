# Video-to-Audio Extractor

Pull any audio track out of a video and save it as M4A, MP3, WAV or the original format. Runs entirely in your browser; nothing is uploaded.

**[Open the app](https://YOUR-USERNAME.github.io/video-to-audio-extractor/)**

![Video-to-Audio Extractor with a video open, showing its six audio tracks and the save options](docs/screenshot.png)

## What it does

Open an MP4, MOV, M4V, MKV or WebM video and the app lists every audio track it contains, with language, track name, codec, channels and sample rate. That makes it easy to pick the right one in videos with several languages or a commentary track. Press **Listen** to hear 15 seconds of any track, then save it as:

| Option | What you get |
|---|---|
| **Original** | An exact copy of the track, with no quality loss. AAC is saved as `.m4a`; FLAC, MP3, AC-3, E-AC-3, DTS, TrueHD and PCM keep their own format. Fastest option. |
| **WAV** | Uncompressed 16-bit audio, ready for editing. Surround tracks can be kept as-is or mixed to stereo. |
| **MP3** | Stereo MP3 at 128, 192, 256 or 320 kb/s. |

## How to use it

1. Open the app link above in **Chrome** or **Edge**, or download `index.html` and double-click it. It works offline.
2. Drop a video onto the page, or click to choose one.
3. Pick an audio track, choose a format, and click **Extract audio**.

## Privacy

The video is read directly from your computer by your browser. Nothing is sent to a server, and large files are fine because the app reads them in pieces.

## Limits

- Chrome and Edge can't decode Dolby Digital, DTS or TrueHD, so those tracks can only be saved as the original file. That file plays in VLC and opens in most video editors.
- AVI and MPEG-TS (`.ts`, `.m2ts`) files aren't supported yet.
- Firefox and Safari can save original tracks, but WAV, MP3 and Listen need Chrome or Edge.

## License

The app is released under the [MIT License](LICENSE). The bundled MP3 encoder, lamejs, is under the LGPL; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
