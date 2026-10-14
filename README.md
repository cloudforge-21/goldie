# goldie.scr
Archive of the original **Show me Goldie** screensaver

<img width="438" height="485" alt="goldie" src="https://github.com/user-attachments/assets/b0765b79-ca5c-4938-8e0b-5d09bfdc8e08" />

> [!TIP]
> Want to run Goldie on your modern PC - [Show me Goldie for Windows 10/11](MODERN.md)

<details>
  <summary>Just Show me Goldie already!</summary>
<img width="1024" height="770" alt="What Goldie does best... " src="https://github.com/user-attachments/assets/38d9f75e-74f2-48a4-986a-f8cf3bc7bada" />
</details>

## Download
You can download from the releases on the right or via this direct link  <br>
https://github.com/cloudforge-21/goldie/releases/download/1.0/Goldie.scr


## Identification

| Item | Finding |
|---|---|
| Display name | **Show me Goldie** |
| Internal module | `GOLDIE` |
| Executable description | `SCRNSAVE :Show me Goldie` |
| File size | 339,264 bytes (331.3125 KiB) |
| File last-write time as reported by the filesystem | 23 June 1992, 14:07:10; timezone/provenance of this preserved timestamp unknown |
| Executable format | DOS MZ stub followed by Windows NE, 16-bit x86 |
| Target OS | Windows (NE target OS 2) |
| Expected Windows version in header | 3.10 (Windows 3.1) |
| Linker version in header | 5.50 |
| Imports | `KERNEL`, `USER`, `GDI` |
| Code segment | 8,682 bytes at file offset `0x380` |
| Initialized data segment | 1,951 bytes at file offset `0x2900` |
| SHA-256 | `b1d6de2c28381a921a67560eaa290a714aee76cdb982aec59cb98cfabddca5a2` |

The 1992 filesystem date is consistent with the Windows 3.1 target, but it is not a verified release or compilation date. NE executables do not supply a PE-style build timestamp. No version-information resource, author/company credit, copyright notice, website, email address, registration instructions, or license statement was found. Ownership and the identity of the depicted person remain unknown.

The DOS stub says: `This program requires Microsoft Windows.` It is not a DOS screensaver.

## What it displays

Eleven intact frames named `GOLDIE1` through `GOLDIE11` depict a nude adult woman shifting her pose. They are monochrome, heavily dithered images on a black rectangular background.

Each frame is **128 × 230 pixels**, stored as an uncompressed, bottom-up Windows DIB with a 40-byte BITMAPINFOHEADER. An unusual detail: the pixels use an **8-bit index format**, but the palette contains only **two colors**, black and white. The pixel data uses only indices 0 and 1. These are not true grayscale or 256-color pictures, and a generic decoder that assumes a full 256-entry palette can decode them incorrectly.

Each resource occupies 29,488 bytes: 40 bytes of header, 8 bytes of palette, and 29,440 bytes of pixels. Together they occupy 324,368 bytes, approximately 95.6% of the entire executable. This redundant 8-bit storage explains why a very small-looking animation has a relatively large executable.

Recovered assets:

- `resources/GOLDIE1.png` through `resources/GOLDIE11.png`: correctly decoded original frames.
- Corresponding `.bmp` files and original `bitmap_GOLDIE*.bin` DIB resources.
- `contact-sheet.png`: all eleven frames in order.
- `extracted-sequence.gif`: the recovered forward/reverse animation at the default requested 50 ms per frame; this previews the frame cycle, not the complete moving screensaver.
- `goldie.ico` and `icon.png`: the original 32 × 32, 4-bit icon, showing a colorful abstract figure on a transparent background.

<details>
  <summary>Goldie Assets</summary>
contact-sheet.png
<br>
<img width="512" height="762" alt="contact-sheet" src="https://github.com/user-attachments/assets/942cd42b-55ac-4955-8fc0-c018094e77d5" />
<br>
extracted-sequence.gif
<br>
<img width="128" height="230" alt="extracted-sequence" src="https://github.com/user-attachments/assets/4a2406f6-5372-452a-8588-8cf915a3e16d" />
<br>
goldie.ico - icon.png
<br>
<img width="32" height="32" alt="icon" src="https://github.com/user-attachments/assets/f096a1fe-c5fa-4a9c-9a7d-82a88b498cab" />
<br>
</details>


## Animation and motion

The exported `ScreenSaverProc` is at code-segment offset `0x1BCC`. On creation it reads settings, loads all eleven bitmap resources with `LoadBitmap`, and starts timer ID **200** using the configured interval. On destruction it releases the bitmaps and kills that timer.

The update routine starts at `0x1F42`. It reads the current bitmap's dimensions, advances the image position, reverses movement when the sprite reaches an edge, and draws the image with `BitBlt` using **SRCCOPY (`0x00CC0020`)**. It erases exposed strips with a black brush. The images are drawn at their original pixel size rather than scaled to the screen.

The frame counter starts at zero and reverses at zero and ten. The repeating resource sequence is:

`1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2, ...`

That is a 20-tick cycle, with no duplicated endpoint frames. With a requested 50 ms timer interval, the intended pose cycle is about **one second** (20 frame updates per second). Actual timing depends on the old Windows timer and system load.

The initialized motion variables are **+5 pixels horizontally** and **+4 pixels vertically per update**, so the default motion is diagonally down and right, approximately 100 horizontal and 80 vertical pixels per second at the requested interval. The initial position defaults to X = -110, Y = 0: most of the 128-pixel-wide image initially sits beyond the left edge and slides into view. Edge handling flips the relevant velocity sign; it does not clamp the coordinates to the boundary.

### An apparent original bug

The configuration dialog reads, displays, and saves an `xVelocity` value in data variable `0x3BE`, defaulting to 5. However, the motion routine uses the separate initialized horizontal velocity at `0xD8`. No instruction copying the configured value into that motion variable was found. The vertical velocity at `0xD6` is initialized to 4 and has no corresponding configuration field.

**Static-analysis conclusion:** the “Speed to move” field appears to have no effect on movement in this binary. Changing “Time interval” should still alter both the movement rate and the animation rate. This should be confirmed by running the original in a compatible environment if exact behavioral fidelity matters.

## Configuration and persistence

<img width="357" height="211" alt="goldie-settings" src="https://github.com/user-attachments/assets/c724952e-0b5d-4197-88f6-e1cbefbdf31b" />

The settings dialog is resource **2003**, titled **Goldie**, with 8-point **Helv** font. Its controls are:

| Label | Control ID | Storage key | Default |
|---|---:|---|---:|
| Time interval (ms) | 101 | `Speed` | 50 |
| Initial X position | 102 | `xPosition` | -110 |
| Initial Y position | 103 | `yPosition` | 0 |
| Speed to move | 104 | `xVelocity` | 5 |
| Password Protected | 108 | `PWProtected` | 0 / off |
| Set Password… | 109 | Password dialog | — |

The code reads and writes **`control.ini`**, under section **`[ScreenSaver.Goldie]`**. Note that the `Speed` key means timer interval, not pixels of travel.

Equivalent default configuration:

```ini
[ScreenSaver.Goldie]
Speed=50
xPosition=-110
yPosition=0
xVelocity=5
PWProtected=0
```

The binary also contains the generic `ScreenSaver` section name and `Password` key used by its legacy password support. The settings use Windows profile APIs rather than the modern registry. There is no saved `DIBNum` setting read by the Goldie-specific settings routine, even though that string appears in the data segment.

Other dialog resources:

- **2000:** Change Password, with old/new/retyped password fields, OK, Help, and Cancel.
- **2001:** Password prompt, with the original placeholder caption `<name of screensaver>` in the resource template.
- **2002:** Incorrect-password notice, with placeholder caption `<name of screen saver>`.

The password dialogs use 8-point MS Sans Serif. The program includes error messages for mismatched new passwords and incorrect old passwords, plus references to `control.hlp`. A Goldie-specific Help-message handler displays the developer placeholder **“Insert your call to WinHelp() here.”** This suggests unfinished custom help integration; it is not an author credit.

## Exported routines

| Ordinal | Name | Code offset |
|---:|---|---|
| 1 | `SCREENSAVERPROC` | `0x1BCC` |
| 2 | `SCREENSAVERCONFIGUREDIALOG` | `0x1CB6` |
| 3 | `ARROWCONTROLPROC` | `0x074A` |
| 4 | `DLGCHANGEPASSWORD` | `0x0CBC` |
| 5 | `DLGGETPASSWORD` | `0x11CC` |
| 6 | `DLGINVALIDPASSWORD` | `0x13D8` |
| 7 | `HELPMESSAGEFILTERHOOKFUNCTION` | `0x0504` |

The surrounding program includes traditional screen-saver command-line handling, mouse/keyboard exit handling, Windows screen-saver window-class strings, and password support. Microsoft C runtime messages, the linker version, and the standard-looking screensaver support routines suggest a Microsoft C/Windows SDK toolchain; the exact compiler and SDK release are not established.

## Historical traces

A German personal site's entry dated **7 August 1999** explicitly mentions **“show me goldie”**, a **`goldie.scr`** download compressed to roughly **39 KB**, and selecting that title in Windows display properties. Its author says they had used it for years and describes it as a classic. This independently corroborates the title and late-1990s circulation, but does not establish who made it or prove that the downloadable binary matches this specimen.
Source: [worldwidewolf's 1999 updates](https://www.worldwidewolf.de/neu99.html). 

A **24 October 2012** post on an aviation forum recalls a “Show me Goldie” screensaver on a 1312 Flight crewroom computer. This is an anecdotal later recollection, not a publisher or release record.
Source: [PPRuNe, Nicknames, page 13](https://www.pprune.org/military-aviation/641192-nicknames-13.html?nojs=1).

## Compatibility and remaining unknowns

This is a Windows 3.1-era 16-bit Windows application. It cannot run directly on 64-bit Windows using the ordinary Windows application loader.



