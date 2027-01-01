# Watermarker

Put your text, logo or QR code on hundreds of images and videos at once.

![The editor with a name and a QR code on a picture of a motorbike](images/editor.jpg)

**[Download Watermarker.exe](https://github.com/Dulaj007/Watermarker-App/releases/latest/download/Watermarker.exe)**
(58 MB, for 64-bit Windows 10 and 11)

No installation, no account and no internet connection needed.

## What it does

- **Text, logo or QR code.** Up to five on one picture, each with its own look and place.
- **16 fonts included**, and the fonts of your computer too. With colour, outline, shadow, letter
  spacing and a plate behind the text.
- **Place it with the mouse.** Drag, resize and rotate it on the picture. It keeps its place on
  portrait, landscape and square files.
- **Hundreds of files at once.** Export to a folder or a ZIP file. Your originals are not changed.
- **Images and videos together.** JPEG, PNG, WebP, BMP and TIFF, and MP4, MOV, MKV, WebM, AVI and
  other common videos.
- **Private.** Everything runs on your own computer. Files are never uploaded.

### See all files before you export

**All files** shows the finished result for every picture. **Compare** puts the original and the
result next to each other, with a line you can move.

![Three pictures with their watermarks side by side](images/overview.jpg)

### Templates

Start from one of six templates, or save your own. A template can be saved as a file, with its
logos in it, and opened on another computer.

Repeated across the picture, a watermark is harder to crop away than in one corner:

![A name repeated across the picture, and the list of templates](images/repeat.jpg)

### Make it move in videos

Six movement patterns, so it cannot be covered in one spot. **Random** gives each video its own.

![A name moving through a video of a drink can](images/video.jpg)

### Crop

Freely or with a fixed shape such as 1:1, 4:5 or 9:16, for one file or all of them.

![Cropping a picture to 4:5](images/crop.jpg)

### Compress, resize and rename

**Smart** compression makes files smaller while they look the same, and removes details such as
the location and camera. Images can be made smaller for the web, and videos scaled from 360p to
4K. File names can hold the old name, a number and the date, such as `studio-north-{number}`.

![Export finished, with the file sizes before and after](images/export.jpg)

### And more

- **Calm corner** puts the watermark in the corner with the least detail, separately for each file.
- **Balance opacity** makes the watermark stronger where the background hides it and softer
  where it stands out, separately for each file.
- **Blend modes** (multiply, screen, overlay, hard light) let the texture below show through.
- Write `{name}`, `{number}`, `{date}` or `{year}` in a text, and each file gets its own.
- **Undo and redo** for every step.
- Remove all watermarks to only crop, compress or resize.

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

## How to use it

1. **Type your watermark** on the start screen. It is the big text in the middle.
2. **Choose files** or a whole folder, or drop them on the page. **Try it with examples** opens
   three pictures to play with.
3. **Add** another text, a logo or a QR code if you like. A PNG with a transparent background
   works best as a logo.
4. **Place it.** Drag it, pull a corner to resize it, or turn it with the round handle. The settings
   apply to every file.
5. **Export.** Pick a folder or a ZIP file, then click **Open folder** when it is done.

![The start screen, where the big text is the watermark](images/start.jpg)

| Shortcut | Action |
| --- | --- |
| Arrow keys | Move the watermark a little, with Shift a little more |
| Shift while turning | Turn in steps of 15° |
| Alt while dragging | Do not snap to the middle |
| Delete | Remove the chosen watermark |
| Ctrl + Z, Ctrl + Y | Undo and redo |
| Ctrl + V | Add a copied picture |
| Mouse wheel | Zoom |
| Space | Play or pause a video |
| Double-click a slider | Back to its usual value |

Exports are saved in an `output` folder next to `Watermarker.exe`, and your logos in `data`. Your
settings from version 1 are kept.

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

Developed by [Yasitha Dulaj](https://ydulaj.com). Watermarker includes ffmpeg, fonts and other open
source software, see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
