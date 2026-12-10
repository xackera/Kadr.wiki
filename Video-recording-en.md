# Video recording

[Русский](Запись-видео) · **English** · [Özbekça](Video-recording-uz) · [Ўзбекча](Video-recording-uz-Cyrl) ·
[Home](Home-en)

Kadr records the selected region of the screen into MP4 (H.264 video, AAC sound) — such a file opens everywhere
and suits messengers. System and microphone sound can be recorded, a webcam can be added to the frame and mouse
clicks can be highlighted.

![Recording an area with the control panel](https://raw.githubusercontent.com/xackera/Kadr/main/assets/demo/video.gif)

## How to record

1. Press `Ctrl+Shift+PrtScr` (or the tray menu → **Record video**).
2. Select a region the same way as for a screenshot, or click the screen to record all of it. The frame can be
   adjusted by the handles.
3. The control panel appears. On it you can turn the webcam, the microphone and the system sound on or off.
4. Press **Start** or `Enter`. `Esc` cancels.
5. During the recording a timer runs on the panel. There are the **Pause**, **Finish recording** and **Cancel
   recording** buttons (cancelling deletes the video).
6. To finish, press **Finish recording** or `Ctrl+Shift+PrtScr` again.

`Shift+Pause` pauses the recording and resumes it.

A frame outlines the region being recorded. Neither the frame nor the control panel gets into the video.

If you turn on **Settings → Video → Start recording right after the region is selected**, the recording starts
without pressing "Start".

The finished video is saved into the folder from the settings (the Desktop by default), and the name follows the
`Video-{YYYY}{MM}{DD}-{hh}{mm}{ss}` template. The substitutions are the same as for screenshots, see
[Screenshots](Screenshots-en#where-a-screenshot-is-saved). A click on the "The video has been saved" notification
opens the folder.

## Quality

**Settings → Video → Recording quality**:

| Option | Frame height, at most | Frames per second |
|---|---|---|
| Low | 480 | 15 |
| Medium (the default) | 720 | 25 |
| High | 1080 | 30 |
| High+ | 1080 | 60 |
| Maximum | 2160 | 30 |

If the selected region is taller than that value, the video is scaled down proportionally; small regions are
recorded as they are. The 1080p 60 fps and 4K modes load the processor heavily without a hardware encoder on the
graphics card.

## Sound

In **Settings → Video → Sound sources** you choose:

- **Microphone** — "The default microphone", a particular device or "No microphone";
- **System sound** — what is heard in the speakers or the headphones: an output device or "No system sound".

If Windows has forbidden programs to use the microphone, Kadr shows a notification; a click on it opens the right
section of the Windows settings.

## Webcam

Choose the camera in **Settings → Video → Webcam** and turn it on by the button on the panel before the start.
The camera window:

- is dragged by the mouse inside the region being recorded;
- is resized by the bottom right corner;
- switches its shape on a double click — a rectangle with rounded corners or a circle.

The position, the size and the shape of the window are remembered.

## The cursor and the clicks

- **Show the mouse cursor** — the cursor is visible in the video.
- **Show the mouse cursor highlight** — a coloured spot around the cursor, so that the viewer can follow it more
  easily.
- **Show the mouse click highlight** — clicks are marked with a circle.

## Duration and disk space

- **Maximum duration** — 180 minutes by default, can be set from 1 to 600. On reaching it the recording finishes
  by itself.
- If there is less than 100 MB on the drive, the recording will not start. With less than 300 MB left Kadr warns
  you, and with less than 90 MB left it finishes the recording itself, so that the video has time to be saved.
- If the folder for videos is unavailable (a network drive has been disconnected, for example), the video is
  saved to the Desktop.
