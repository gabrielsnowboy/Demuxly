<p align="center"><img src="docs/logo.png" alt="Demuxly logo" width="220"></p>

# Demuxly

**Video to Audio Extractor**

Pull any audio track out of a video, or open an audio file directly, then cut the part you want, set the volume, and save it as M4A, MP3, WAV or the original format. Open a file from your computer or paste a link. Runs entirely in your browser; nothing is uploaded.

**[Open the app](https://gabrielsnowboy.github.io/Demuxly/)**

![Demuxly with a video open from a link, showing its audio tracks and the save options](docs/screenshot.png)

## What it does

Open an MP4, MOV, M4V, MKV or WebM video and the app lists every audio track it contains, with language, track name, codec, channels and sample rate. That makes it easy to pick the right one in videos with several languages or a commentary track. Press **Listen** to hear 15 seconds of any track, then save it as:

| Option | What you get |
|---|---|
| **Original** | An exact copy of the track, with no quality loss. AAC is saved as `.m4a`; FLAC, MP3, AC-3, E-AC-3, DTS, TrueHD and PCM keep their own format. Fastest option. |
| **WAV** | Uncompressed 16-bit audio, ready for editing. Surround tracks can be kept as-is or mixed to stereo. |
| **MP3** | Stereo MP3 at 128, 192, 256 or 320 kb/s. |

### Audio files too

Open an audio file to cut it, check its level or change its volume, with no video needed. MP3, WAV, M4A, AIFF, FLAC, OGG, Opus and AAC all work.

- **MP3, WAV, AIFF and M4A** are read in pieces, so long files open quickly. **Original** can save a part of them without re-encoding.
- **FLAC, OGG, Opus and AAC** are decoded by your browser, up to 250 MB. **Original** saves these files unchanged, so use WAV or MP3 to save a part or a new volume.

### See the audio

The selected track is drawn as a waveform, so you can spot speech, music and silence at a glance. Click anywhere on it to listen from that point; a line follows the audio as it plays. Tracks up to an hour long are drawn as soon as you open the video; for longer tracks and for video links, click **Draw waveform** (with links this downloads the track's audio).

### Set the volume

Under **Volume**, drag the slider to make the audio louder or quieter, up to ±48 dB. Demuxly shows the **peak** (the loudest point), the **average** level, and how much room is left before the **limit**, the loudest level a file can hold. Anything louder than that distorts.

- The waveform is drawn at its real level. The dashed red lines mark the limit, and any part pushed past it turns red.
- **Normalize** sets the volume so the loudest point sits at −1 dB, just under the limit. It's an easy way to make clips from different videos play at a similar volume.
- Previews play at the new volume, and WAV and MP3 files are saved with it. **Original** copies the audio unchanged, so it's available only at 0 dB.

### Save just part of a track

Above the waveform, switch **Whole track** to **Part of it**. Then drag the two handles under the waveform, drag the edges of the orange part on the waveform itself, or type a start and end time such as `1:23.5`. While a part is chosen, every preview plays only that part. **Play part** plays the whole selection, and the two **Hear** buttons play its first and last 4 seconds, so you can check the cut before saving.

## How to use it

Open **[Demuxly](https://gabrielsnowboy.github.io/Demuxly/)** in **Chrome** or **Edge**. To use it offline, download [`index.html`](index.html) and double-click it instead.

### 1. Open a video or audio file

- **From your computer:** drag a video or audio file onto the page, or click the drop zone and choose it.
- **From the web:** paste a direct link to a video or audio file, such as `https://example.com/talk.mp4`, and click **Open link**. See [Video links](#video-links) for which links work.

Demuxly shows the file's size, length and resolution, and lists its audio tracks.

### 2. Pick the audio track

- Each track shows its language, name, codec and channels. The track marked **Default** is the one players use.
- Press **Listen** to hear 15 seconds of a track, or **click anywhere on the waveform** to listen from that point.

### 3. Choose how to save it

| Choose | When to use it |
|---|---|
| **Original** | You want the best quality and the fastest save. The audio is copied exactly as it is. |
| **WAV** | You'll edit the audio in Audacity, Premiere, DaVinci Resolve or similar. |
| **MP3** | You want a small file that plays everywhere. 192 kb/s suits most uses. |

**To change the volume:** move the **Volume** slider or click **Normalize**. Keep the peak below 0 dB, and check that the message under the readouts is green before saving.

**To save only part of the track:** above the waveform, choose **Part of it**. Then drag the handles or the edges of the orange part, or type exact times such as `1:23.5`. Use **Play part** and the **Hear** buttons to check the cut.

Change the **File name** if you like, then click **Extract audio**. The file goes to your browser's Downloads folder. **Save again** downloads another copy, and the player under it lets you listen to the result.

> **Tips**
> - Dolby Digital, DTS and TrueHD tracks can only be saved as **Original**. The file plays in VLC.
> - For video links, Demuxly shows how much it will download before you save.
> - Nothing is uploaded: the video is read by your browser on your own computer.

## Video links

Paste a link that points straight to a video file, such as `https://example.com/videos/talk.mp4`.

- When the site allows it, the app downloads only the parts it needs. For many MP4 files that is little more than the audio itself; the app shows how much it will download before you save.
- MKV and WebM files mix their audio through the whole video, so saving a track from a link downloads the whole file.
- If a site only sends whole files, the app downloads the video first, then works on it.

Links that **won't** work:

- **YouTube, TikTok, Instagram, Facebook, X, Vimeo, Twitch and similar sites.** Their links open a web page with a player, not a video file, and those sites don't allow other apps to save their videos. For your own uploads, download the video from the site (on YouTube: YouTube Studio → Content → ⋮ → Download), then open the file.
- **Sites that block other pages from reading their files.** Most websites do this. Download the video and open the file instead.
- **`http://` links** when the app is opened from GitHub Pages, because secure pages can't load insecure links.

## Privacy

Videos on your computer are read directly by your browser. Nothing is sent to a server, and large files are fine because the app reads them in pieces. Links are fetched straight from the video's own site.

## Limits

- Chrome and Edge can't decode Dolby Digital, DTS or TrueHD, so those tracks can only be saved as the original file. That file plays in VLC and opens in most video editors.
- AVI and MPEG-TS (`.ts`, `.m2ts`) files aren't supported yet.
- Firefox and Safari can save original tracks, but WAV, MP3 and Listen need Chrome or Edge.

## License

The app is released under the [MIT License](LICENSE). The bundled MP3 encoder, lamejs, is under the LGPL; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
