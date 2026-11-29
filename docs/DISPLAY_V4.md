# Z7 V4 photo-monitor display

V4 adds remaining charge inside the battery icon on the original Nikon Z7 C 3.80 photo monitor. The display uses the native BatteryCheckService reading and draws 11×19 glyphs with four coverage levels. The digit 1 follows the stock shooting readout's short flag and unfooted stem. At 20% and below, the numerals and battery frame are red. The camera draws its original icon when the active battery reading is unavailable.

The Type A horizon follows the 720×480 Z8 C 3.12 monitor profile. The fixed guides and roll stroke have a 120×120 center cutout. The pitch segments rotate with the roll angle and use the pitch channel selected by the camera's orientation. The foreground is two pixels wide over a four-pixel translucent backing. Each axis turns green independently after rounding to whole degrees. Pitch travel reaches 58 pixels at 30°. The display becomes visible below 55° and stays visible through 60°.

Use a new output directory for each build. The current V1.6 playback revision includes photo-playback joystick navigation alongside the menu and display changes below. [Linux and WSL build](../README.en.md#build-v16-on-linux-or-wsl) · [Native Windows build](../README.en.md#build-v16-on-native-windows)

The source for V3 is available at commit `f779db4`. Its hashes and hardware report are in the [V3 notes](../DISPLAY_TYPE_A.md).

V4 changes the MAIN engine's monitor drawing code. The battery feature handles the native LCD battery icon submission at `0x10430256` and reads the active slot from the camera's battery service. The horizon shares the existing paint and clear entry points.

The battery feature follows the approach documented in the Z5 project. The Z7 drawing and battery-service integration are implemented against the Z7 interfaces. [Z5 battery implementation](https://github.com/WonderLantern/wonder-lantern-z5/blob/cfa33e7d1f67439bf443606db321f67f8f2bf7bf/src/card_module/vui_card.inc#L1524-L1580)

## Standalone Windows patcher

Open `Z7_FirmwarePatch_V1.6.exe` on 64-bit Windows, select your copy of the original `Z_7_0380.bin`, and choose an existing output folder. Click **生成V1.6固件** and accept the confirmation. The tool checks the stock SHA-256, then verifies the complete generated EG's SHA-256 and CRC before renaming it to `EG161080.BIN`. Choose another folder when that filename already exists. [Nikon Download Center](https://downloadcenter.nikonimglib.com/zh-cn/download/fw/558.html) · [V1.6 reference hashes](../evidence/v1.6-reference.json)

The EXE is an independent project build. It runs offline with its bundled Python, Tcl/Tk, Keystone, Capstone, and precompiled renderer. The stock Nikon firmware is supplied locally at runtime.

To reproduce the single-file EXE, run these commands after the native Windows setup. The packaging step uses the original update to verify that the bundled renderer reproduces the reference EG. The package contains the renderer and its dependency notices.

```powershell
.private\venv-v4\Scripts\python.exe -m pip install 'PyInstaller==6.22.3'
.private\venv-v4\Scripts\python.exe tools/package_windows_v16.py --source .private/stock/Z_7_0380.bin
```

The default output is `.private/dist/z7-v1.6-playback/Z7_FirmwarePatch_V1.6.exe`. Use `--output` with a new folder for additional builds. Use `--llvm-bin` to select the Clang and LLD 23.1.5 directory explicitly.

## Verification

Native Windows setup reproduced the V1.6 playback revision's EG and MAIN hashes. The QEMU input validator independently rebuilt and accepted the MAIN with photo playback enabled in the manifest. The EXE opened on Windows 11 x64 with a Windows-only PATH and a cleared Python and Tcl environment. The extracted patcher and renderer generated a byte-identical EG with zero CRC residue in a folder whose name contained Chinese characters and a space. The patcher rejected invalid stock input and preserved an existing output. All 24 root, 27 firmware, and 23 QEMU Python tests passed. These checks cover build, packaging, and QEMU input validation. [V1.6 reference hashes](../evidence/v1.6-reference.json)

The native setup reproduced both hashes of the original V1.5 build, and the QEMU input validator independently rebuilt and accepted the MAIN. On Windows 11 x64, the packaged EXE opened from a separate directory with a Windows-only PATH. The code and renderer extracted from that EXE generated a byte-identical EG with zero CRC residue in a directory whose name contained Chinese characters and a space. They also rejected invalid stock input and preserved an existing output. All 24 root, 27 firmware, and 23 QEMU Python tests passed. This run covered build, packaging, and input validation. It did not boot V1.5 in QEMU or flash a camera.

On 2026-11-23, the author reported successfully installing V4 on a Nikon Z7 and confirmed that it worked as expected.

Native Windows builds used CPython 3.12.16 and Clang/LLD 23.1.5. Two builds from the original Nikon update produced the same 33,061,030-byte EG with SHA-256 `b4c5d8ce38cbda332aa0fa24bfdc5e833ee17bcb2f7fe56be4895d8386e2c006`. The EG CRC residue was zero, and its payload matched the MAIN file byte for byte. The emulator input validator independently rebuilt and accepted the MAIN.

Both PowerShell scripts parsed. All 24 root tests, 23 QEMU Python tests, and 16 firmware tests passed, including the two firmware integration tests using original stock.

The native QEMU 10.2.4 build used MSYS2 UCRT64. The firmware-free QMP smoke test, 292 synthetic renderer checks, and 398 synthetic ISP checks passed. `Run-Z7.ps1` selected the verified V4 MAIN and returned a photo-mode monitor frame after 35.3 seconds. The isolated test guest then stopped through the controller.

The V4 standalone EXE was tested on Windows 11 x64 from a separate folder with the system PATH and a cleared Python and Tcl environment. Both file pickers worked with a destination containing Chinese characters and a space. The app generated a byte-identical `EG161080.BIN` and displayed the full SHA-256. Declining closed the app. Separate checks rejected an invalid input and preserved an existing output.

Emulator validation covers the LCD in photo mode. Isolated ARM execution compares the Z7 line coordinates with stock Z8 AArch64 widget outputs. Z7 QEMU runs the native monitor with synthetic pose, image and battery inputs. The six histogram comparisons against stock Z7 produced zero differing pixels in the histogram region. [Validation summary](../evidence/v4-validation.json) · [Nikon Z8 d17](https://onlinemanual.nikonimglib.com/z8/en/csmd_virtual_horizon_type_247.html)

- [Type A horizon and histogram](../evidence/qemu-type-a-histogram.png)
- [Type A horizon in portrait orientation](../evidence/qemu-type-a-portrait.png)
- [100% battery reading](../evidence/qemu-battery-100.png)

## ISO button double-click

In **Custom Settings Menu → f Controls → f8 ISO button double-click**, choose
**On** and press **OK** to enable the shortcut. The first-use default is **Off**.
The camera saves each confirmed choice through its native settings worker and
restores it on the next startup. In the shooting view, two short taps on the
body ISO button then toggle Auto ISO. Each press must be released within
250 ms, with no more than 350 ms between releases. The shortcut uses the
photo setting in P, S, A, and M and the separate movie setting in M. Turning
either command dial cancels a pending double-click. [Nikon ISO button](https://onlinemanual.nikonimglib.com/z7_z6/en/06_shooting_controls_02.html) · [Nikon Controls menu](https://onlinemanual.nikonimglib.com/z7_z6/en/09_menu_guide_05.html)

```sh
python tools/build_display_type_a.py --source /path/to/Z_7_0380.bin \
  --iso-double-click --output .private/build/display-v4-iso
```

The source build generates a separate EG, MAIN and manifest. The QEMU
validator independently rebuilds this profile from the original Nikon update.
The list uses Nikon's purple f8 number bitmap and its translated On and Off
rows. The Simplified Chinese title is `连按ISO按钮切换ISO AUTO`.

The added MAIN code observes native switch reports in the shooting task at
`0x1012C5AC`. The body ISO button is bank 1 bit 29. A completed gesture calls
the same settings service as the On and Off rows of the original shooting
menus for properties `0x508` and `0xB07`. Boot initializes the four gesture
words in volatile RAM at `0xA29F8FD0`. The switch uses an alignment halfword
inside native journal record 55. Only the exact On marker enables the gesture.
The original 89-record schema, startup loader and writer handle storage.

```sh
python tools/audit_iso_double_click_storage.py --source /path/to/Z_7_0380.bin \
  --build .private/build/display-v4-iso --output .private/iso-storage.json
```

The storage audit executes the native worker, journal and startup on ARM
with supplied OS and in-memory flash boundaries. It verifies first-use Off,
both choices across fresh RAM, the original loader's ability to read the
saved journal, and preservation of the last committed choice on a supplied
program failure. Assisted QEMU exercises the menu and the shortcut with
native flash writes disabled in the test fixture. The Z7 QEMU board lacks the
flash command used by the save worker. The body ISO shortcut was also
confirmed on a physical Nikon Z7.

## AF-ON focus mode

The combined build includes the f8 ISO switch and **f9 Use AF-C with AF-ON**
under **Custom Settings Menu → f Controls**. The Simplified Chinese title is
`AF-ON对焦使用AF-C`. f9 defaults to Off on first use. Confirming a choice
requests a save through the native settings worker.

With the setting On and focus mode set to AF-S, the camera applies AF-C
on the AF-ON press edge and restores AF-S on release. The interval is the
time the button is held. AF-C and manual focus stay as selected if already
active at the time of the press. [Nikon AF-ON control](https://onlinemanual.nikonimglib.com/z7_z6/en-nsg/02_getting_to_know_the_camera_02.html)

```sh
python tools/build_display_type_a.py --source /path/to/Z_7_0380.bin \
  --af-on-af-c --output .private/build/display-v4-af-on
```

f9 uses an aligned halfword at `0xA24F2DCE` in native journal record 55.
The storage audit checks both shortcuts in the combined build. The original
photo and movie AF-ON assignments both bind the body switch to bank zero,
bit 21. The stock queue forwards this switch to the shortcut. In assisted
QEMU, the photo AF task read AF-C after the press-edge write.

The corrected combined build passed the user's physical Nikon Z7 C 3.80
check after the AF-ON input mapping was fixed. This report applies to the
combined EG with SHA-256
`322cb50592600b7bee206233d598d48d6c81385fc82e079cac95eae30c06bc71`.

## d9 grid menu

The original V1.5 d9 menu used shared dynamic text slots 40 and 41 for
3x3 and 2x2. Stock code also writes to these slots. For example, native code
at `0x10391D7E` writes a formatted integer to slot 40. The two grid rows
now use fixed UTF-16 resources through the stock menu text and font path.
The selection marker and native grid values use the same four control IDs.

Assisted QEMU at `icount shift=0` exercised each grid choice with native
menu input. Each choice stored the expected value and remained selected on
menu re-entry. Both grid labels rendered with a blank right column in all
five captured d9 frames. The revised build awaits camera verification.

## Lens focal length

Add `--focal-length` to the source build to enable **d12 Lens focal length
display** under Custom Settings → d Shooting/display. The list uses
Nikon's d12 number bitmap and the same right-edge dashes as d10. The camera
remembers the selected mode through its native settings journal. **Always display**
is the default and includes the full, simplified, histogram, combined
histogram and horizon, and horizon-only live views. Its Simplified Chinese
label is `全部取景页面`. **Detailed view only**
uses the full-indicator live view, the first DISP page. **Off** disables
the focal-length indicator for lenses reporting a valid CPU focal length.
All three modes apply to both PZ and non-PZ lenses. [Nikon DISP modes](https://onlinemanual.nikonimglib.com/z7_z6/en/02_getting_to_know_the_camera_02.html)

```sh
python tools/build_display_type_a.py --source /path/to/Z_7_0380.bin \
  --af-on-af-c --focal-length --output .private/build/display-v15-focal
```

The Z5 C 1.50 implementation enables its focal widget `0x3C`. The Z7 C 3.80
reads its own property `0x1C01` via the native PTP `0x5008` getter at
`0x1034231A`. The Z7 build uses element 2 of its existing widget `0x32`
with Nikon's original millimetre font, coordinates, and output-specific
placement. d12 manages that element whenever the native getter reports a
valid CPU reading, including when Nikon requests a draw while d12 is set
to hide it. The stock callback runs when the CPU reading is unavailable.
The focal-length-only variant has its own EG hash. The V1.6 release build
also uses `--playback-joystick`, as shown below.

On the QEMU photo monitor, ordinary and simulated PZ lenses both displayed
the focal length in the first live view and hid it when switched off. A
simulated PZ lens displayed the focal length in all five live views in
the default mode. The ARM tests covered all display states for both lens
types and restored each of the three selections from the native journal.
Physical PZ verification remains pending.

## Joystick menu navigation

`--menu-joystick` adds **f10 Joystick menu navigation** under Custom Settings →
f Controls. With the switch on, the sub-selector moves the menu selection up,
down, left or right. Pressing its center acts as **OK**. The remap follows the
menu opened by the MENU button and its nested pages. The native camera keeps
its existing inputs in live view, playback and the i menu. The default is Off.
The camera saves the selection through its native settings journal.

```sh
python tools/build_display_type_a.py --source /path/to/Z_7_0380.bin \
  --af-on-af-c --focal-length --menu-joystick --output .private/build/display-v15-joystick
```

### Joystick navigation in photo playback

`--playback-joystick` enables both settings and photo playback navigation in
the build. Turn on the existing **f10 Joystick menu navigation** setting to
use the four sub-selector directions in photo playback. Pressing the center
acts as **OK** in both the settings menus and photo playback.

```sh
python tools/build_display_type_a.py --source /path/to/Z_7_0380.bin \
  --af-on-af-c --focal-length --playback-joystick --output .private/build/display-playback-joystick
```
