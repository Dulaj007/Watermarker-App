# Watermarker

Put your text or logo on hundreds of images and videos at once.

![The editor with a watermark on a landscape](images/editor.jpg)

**[Download Watermarker.exe](https://github.com/Dulaj007/Watermarker-App/releases/latest/download/Watermarker.exe)**
(55 MB, for 64-bit Windows 10 and 11)

No installation, no account and no internet connection needed.

## What it does

- **Text or logo.** Use any font on your computer with colour, outline and shadow, or your own PNG logo.
- **Place it with the mouse.** Drag, resize and rotate it on the picture. It keeps its place on
  portrait, landscape and square files.
- **Hundreds of files at once.** Export to a folder or a ZIP file. Your originals are not changed.
- **Images and videos together.** JPEG, PNG, WebP, BMP and TIFF, and MP4, MOV, MKV, WebM, AVI and
  other common videos.
- **Private.** Everything runs on your own computer. Files are never uploaded.

### Repeat it across the picture

Harder to crop away than a watermark in one corner. Set the size, angle and spacing.

![Watermark repeated across a landscape](images/repeat.jpg)

### Make it move in videos

Six movement patterns, so it cannot be covered in one spot. **Random** gives each video its own.

![Watermark moving through a video](images/video.jpg)

### Crop

Freely or with a fixed shape such as 1:1, 4:5 or 9:16, for one file or all of them.

![Cropping an image to 4:5](images/crop.jpg)

### Compress and resize

**Smart** compression makes files smaller while they look the same, and removes details such as
the location and camera. Videos can be scaled from 360p to 4K.

![Export finished, with the file sizes before and after](images/export.jpg)

### And more

- **Auto balance opacity** makes the watermark stronger where the background hides it and softer
  where it stands out, separately for each file.
- **Blend modes** (multiply, screen, overlay, hard light) let the texture below show through.
- **Hold to compare** shows the original.
- Choose **None** as the watermark to only crop, compress or resize.

## Get started

1. Download `Watermarker.exe` and put it in a folder of its own, for example `Documents\Watermarker`.
2. Double-click it. A small console window opens, and a few seconds later the editor appears in
   your browser.
3. To quit, close the console window.

**Windows shows a warning?** The app is not signed with a paid certificate, so Windows may say
"Windows protected your PC". Click **More info**, then **Run anyway**. To check that your download
is the original file, compare its SHA-256 with the one on the
[release page](https://github.com/Dulaj007/Watermarker-App/releases/latest):

    certutil -hashfile Watermarker.exe SHA256

![The start screen](images/start.jpg)

## How to use it

1. **Import** files or a whole folder, or drop them on the page.
2. **Choose the watermark**: type a text, or switch to **Logo** and pick an image. A PNG with a
   transparent background works best.
3. **Place it.** Drag it, pull a corner to resize it, or turn it with the round handle. The settings
   apply to every file.
4. **Export.** Pick a folder or a ZIP file, then click **Open folder** when it is done.

| Shortcut | Action |
| --- | --- |
| Arrow keys | Move the watermark a little |
| Shift while rotating | Turn in steps of 15° |
| Alt while dragging | Do not snap to the middle |
| Space | Play or pause a video |

Exports are saved in an `output` folder next to `Watermarker.exe`, and your logos in `data`.

## Good to know

- Videos are saved as MP4 with their sound: H.264, or HEVC for HDR. An NVIDIA card is used when
  there is one, otherwise the processor, which takes longer.
- Subtitles are not kept. HDR videos look paler in the editor than in a video player.
- Making a video larger cannot add real detail.
- Imported files are copied to a temporary folder while the app runs, so large videos need some
  free disk space.

## Problems or ideas?

[Open an issue](https://github.com/Dulaj007/Watermarker-App/issues) and describe what happened.

---

© 2026 [Yasitha Dulaj](https://github.com/Dulaj007). Watermarker includes ffmpeg and other open source
software, see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
