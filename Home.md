## Installation:
Download one of these from [Releases](https://github.com/ykon/w10wheel.net/releases):

* `W10Wheel.NET-<version>-setup.exe` (since v2.16.0): the installer. It installs W10Wheel.NET in Program Files and adds it to the Start menu (administrator rights required). To update, run the new `setup.exe` (a running W10Wheel, the zip too, is closed). If you registered the auto start from the zip, run the installed W10Wheel as administrator and turn the auto start on in the General page (the old registration is replaced). Uninstall it from Settings > Apps: the auto start registered by W10Wheel is removed too, and the properties files stay in the user directory.
* `W10Wheel.NET-<version>.zip`: extract it and run `W10Wheel.exe`.

Since v2.8.0, no .NET installation is required.  
Since v2.9.1, the release also has `W10Wheel.NET-<version>-no-runtime.zip`, a build without the .NET runtime. It requires the [.NET 11 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/11.0) (x64) to be installed, which you can then keep up to date yourself (e.g. with Microsoft Update), without waiting for a new W10Wheel when .NET has a security fix.  
See the README for the [SmartScreen warning](https://github.com/ykon/w10wheel.net#download) and [upgrading from 2.7.x](https://github.com/ykon/w10wheel.net#upgrading-from-27x).

## Usage:

### Settings (since v2.9.0)
Right-click the tray icon and choose **Settings...** to open the settings dialog. A change is applied and saved at once.

The pages of the dialog are General, Trigger, Scroll, Accel Table, Real Wheel Mode, VH Adjuster, Excluded Programs, H-Scroll Compatibility and About. Each setting is shown with its explanation; hold the mouse over a switch, a number and the like to see its name in the properties file. The dialog can be resized (since v2.19.0). Type in the box at the top left to find a setting by its name, its explanation or its name in the properties file (Ctrl+F goes to the box, Esc ends the search; since v2.19.1). A setting that has no use with the current choices is not shown (since v2.19.3): Dragged Lock, for example, appears when a drag trigger is chosen.

The other items of the tray menu are Remap Settings..., Pause, About and Exit. A double click on the tray icon switches Pause.

The properties file is stored in the user directory (`.W10Wheel.properties` for Default). Only the settings changed in W10Wheel are written to it: the other lines (settings edited by hand, comments) are kept. After editing it while W10Wheel is running, click **Reload** in the settings dialog (or run `W10Wheel.exe --sendReloadProp`).

### Triggers
The mouse triggers (Mouse in the Trigger page, `firstTrigger` in the properties file):

* LRTrigger: Press Left to Right, or vice versa. (simultaneously)
* LeftTrigger: Press Left to Right. (simultaneously)
* RightTrigger: Press Right to Left. (simultaneously)
* MiddleTrigger: Press Middle.
* X1Trigger: Press X1.
* X2Trigger: Press X2.
* LeftDragTrigger: Press Left and Drag. (lock-free)
* RightDragTrigger: Press Right and Drag. (lock-free, the default)
* MiddleDragTrigger: Press Middle and Drag. (lock-free)
* X1DragTrigger: Press X1 and Drag. (lock-free)
* X2DragTrigger: Press X2 and Drag. (lock-free)
* LX1Trigger: Press Left to X1, or vice versa. (simultaneously, since v2.20.0)
* LX2Trigger: Press Left to X2, or vice versa. (simultaneously, since v2.20.0)
* RX1Trigger: Press Right to X1, or vice versa. (simultaneously, since v2.20.0)
* RX2Trigger: Press Right to X2, or vice versa. (simultaneously, since v2.20.0)

The default is RightDragTrigger (RightDrag in the settings dialog): hold the right button and move to scroll, or release it without moving for a right click.

With LX1 and LX2 a right click is not delayed, and with RX1 and RX2 a left click is not delayed (LR delays both, as it waits for the other button). Some trackballs switch to a slow mode when Right and X2 are held down together for a while. In that case, release them soon to lock the scroll mode (`scrollLocktime`), or choose another trigger than RX2.

**Drag threshold** (since v2.17.0): a Drag trigger can ignore a small move. Set it in the Trigger page (`dragThreshold` in the properties file, 0 - 500 pixels). A move up to it does not scroll, and releasing the button sends a click (so does a move outward from an edge of the screen). This helps when the slight drift of a pointing stick (a TrackPoint, for example) turns clicks into drags. It is 0 by default: any move is a drag, as before. With LeftDrag, 3 or more is recommended: at 0, a left click is lost if the mouse moves even slightly.

**Not with** (since v2.18.0): a Drag trigger pressed while holding a key checked in **Not with** of the Trigger page (Shift, Ctrl, Alt, Win; `ignoreDragWithShift`, `ignoreDragWithCtrl`, `ignoreDragWithAlt` and `ignoreDragWithWin` in the properties file) does not scroll: the button works as it is (as remapped, if Button Remapping changes it). This lets you use Alt + right drag and the like of another tool with a Drag trigger. All are off by default.

### Pause
**Pause** passes all the input as it is: the mouse and keyboard hooks are removed while it is on, and installed again when it is turned off (since v2.13.0). Switch it in the tray menu, by a double click on the tray icon, or with `W10Wheel.exe --sendPause [true|false]` (`--sendPassMode` before v2.13.0).

### Other mouse tools
A tool that also hooks the mouse, such as X-Mouse Button Control, gets the input before W10Wheel when it installs its hook after W10Wheel. Then the mouse triggers may stop working, as its remapped buttons reach W10Wheel as input from another program, which W10Wheel ignores. By default, W10Wheel installs its hooks again after a resume from sleep or an unlock (since v2.10.1), so it gets the input first again. Since v2.18.0, turn off **Install the hooks again after a resume or an unlock** in the General page (`reinstallHooks` in the properties file) to let a tool started after W10Wheel stay ahead. Turning Pause on and off also installs the hooks again.

**PowerToys Grab and Move** (Alt + left drag moves a window, Alt + right drag resizes it) clashes with the LeftDrag and RightDrag triggers while W10Wheel gets the input first. Either of these lets you use it (since v2.18.0):

1. Check Alt in **Not with**, and in PowerToys turn off "Prevent Alt from activating the window menu after a drag or resize operation" (under "Activation modifier key" in "Behavior"). Some programs then show their window menu when Alt is released. This does not work when the modifier key of Grab and Move is Win, nor when the button is remapped.
2. Turn off **Install the hooks again after a resume or an unlock**, and start PowerToys after W10Wheel (with a delay in Task Scheduler, for example), or turn Grab and Move off and on again in PowerToys after W10Wheel starts (its hook then comes first). After turning Pause off, turn Grab and Move off and on again.

### Excluded Programs (since v2.10.0)
Scrolling is disabled in the programs added in the **Excluded Programs** page: all the triggers work as the buttons and the key usually do. The window under the cursor when a trigger is pressed is judged.

* **Add from Window...** (since v2.12.0) lists the open windows and adds the program of the one chosen. A UWP app (such as Calculator or Settings) or a packaged app (such as the Notepad of Windows 11) is added by its ID (AUMID), so it stays excluded after the app is updated; another program by the full path of its .exe.
* The list of the open windows can be narrowed by typing in **Filter** (by the title, the program or the path), and shows the path or AUMID to be added for the window chosen (since v2.13.0).
* **Browse...** adds a program (.exe) by its full path.
* An entry that is not found (an uninstalled app, or a program moved to another folder by an update) has a warning icon.

The list is saved beside the properties file (`.W10Wheel.exclusions` for Default, `.W10Wheel.<name>.exclusions` for the others), a full path or `aumid:<AUMID>` on each line. It replaces `excludeAvast`: to exclude Avast, add `AvastUI.exe`.

### H-Scroll Compatibility (since v2.14.0)
The horizontal scroll also works in programs that do not scroll with the horizontal wheel, such as the file list of Explorer: in the programs added in the **H-Scroll Compatibility** page, W10Wheel scrolls the horizontal scroll bar of the window under the cursor (when the scroll starts) instead.

* Explorer is in the list by default, and the list is used when Horizontal Scroll is enabled.
* In a window where no horizontal scroll bar is found, or more than one (such as a window with several panes), the horizontal wheel is sent as before.
* The amount scrolled follows the Windows setting for the horizontal wheel (the characters scrolled at a time).
* Programs are added and removed as in Excluded Programs, and the list is saved beside the properties file (`.W10Wheel.hscroll` for Default, `.W10Wheel.<name>.hscroll` for the others).

### Custom Table (since v2.19.0)
The acceleration can use a table of your own: click **Edit...** in the Accel Table page and enter the thresholds of the move and the multiplier of each, starting from a copy of another table if you like (**Copy from**). **OK** saves the table and chooses it (`customAccelTable`, `customAccelThreshold` and `customAccelMultiplier` in the properties file).

* The thresholds are numbers of 0 or more in ascending order, the multipliers numbers of 0 or more.
* **Custom Table** is then chosen among the other tables. **Reset to defaults** keeps its numbers.

### Notch Sound (since v2.15.0)
Real Wheel Mode can play a click for each notch of the vertical wheel, like the notches of a real wheel: turn **Notch Sound** on in the Real Wheel Mode page, and choose the sound (Ratchet, Click or Plastic) and its volume there (`notchSound`, `notchSoundType` and `notchSoundVolume` in the properties file). A change of them plays the sound once. It is off by default.

### Button Remapping (since v2.11.0)
The mouse buttons can be remapped, as X-Mouse Button Control assigns them (for example Right as Middle, or X1 as Right): choose **Remap Settings...** in the tray menu. Each button can become Left, Right, Middle, X1 (Back), X2 (Forward) or Disable (does nothing); a blank item keeps the button as it is.

* Unlike the other settings, the changes are saved and take effect only when you click **Apply**.
* Remapping works only while W10Wheel runs as administrator (the dialog offers **Restart as administrator**).
* Left and Right must each be assigned to some button, or Apply shows an error.
* A button used as the Middle, X1 or X2 trigger cannot be used as Left or Right, as it scrolls; if a trigger change leaves Left or Right only on the trigger, remapping is paused until the trigger is changed back.
* The triggers are judged on the physical buttons: with RightDrag and Right as Middle, dragging with Right scrolls and a click without dragging sends Middle.
* The buttons are also replaced over excluded programs, but not the buttons sent by other software or the middle click of Send MiddleClick.
* The remap settings are shared by all properties and saved in `.W10Wheel.remap` in the user directory, read at startup (not by Reload).

## Recovery:
If W10Wheel stays in scroll mode, hold down **Escape** and click. This initializes the state and ends scroll mode (`W10Wheel.exe --sendInitState` does the same).

In Pause (Pass Mode), the buttons are not remapped. If a wrong remap setting makes the buttons hard to use, double-click the tray icon to turn on Pause and use the original buttons.

If the mouse or the keyboard stops responding, press **Ctrl+Alt+Delete** and open the Task Manager. In most cases, this alone gives you back control; if it does not, try it a few times. If it still does not work, find W10Wheel in the Task Manager and end its process (`W10Wheel.exe --sendExit` also exits it).

When W10Wheel runs together with WheelBall or similar software, it may become impossible to exit for an unknown reason. In that case, the only way is to restart Windows.

## Additional Use Notes

- W10Wheel.NET, like any Windows program, is constrained by privileges and can't manipulate apps that run with higher privilege levels. In other words, in order to work in admin windows, which range from Windows Computer Management (Device Manager, Disk Management, Task Scheduler, Event Viewer, Task Manager, etc) and "How do you want to open this file?" pop-ups to any app run as administrator by the user, W10Wheel must be running as an administrator. Since v2.9.0, W10Wheel asks at startup whether to restart as administrator (UAC asks for permission), and the General page of the settings dialog has a **Restart as administrator** button. Since v2.16.0, it can start as administrator automatically when you sign in: turn **Auto start** on in the General page (while W10Wheel runs as administrator). This registers a task of Task Scheduler, which starts W10Wheel without the confirmation of UAC. As W10Wheel cannot run twice, the other auto starts of W10Wheel that are found (such as a shortcut in the Startup folder or a Run value of the registry) are offered to be deleted first. Turning it off deletes the task. As it starts without the confirmation of UAC, a folder that only administrators can change, such as Program Files (where the installer puts it), is recommended for `W10Wheel.exe`.

- Browsers have an "autoscroll" feature that can cause unexpected and unwanted behavior when scrolling with the middle mouse button (MMB). With this enabled, if the MMB is pressed while the cursor is _completely_ still, it will activate a fast scrolling method which can be difficult to control and can't be deactivated unless the MMB is pressed while the cursor is again _completely_ still (which can be difficult sometimes due to TrackPoint drift). To disable this in Firefox and its forks, depending on the version, go into Options > General > Scroll down to "Browsing" section > uncheck "use autoscrolling" or Options > Advanced > General > uncheck "Use autoscrolling." In Chrome/Brave/Vivaldi use the ["No smooth scroll 2"](https://chrome.google.com/webstore/detail/no-smooth-scroll-2/hmnphcnjmmddnocmhmdmlgbdkabcccho) extension (no need to activate it and it doesn't have any settings, but note extensions don't work on the store page, so switch to another tab _and reload it_ to test).

by @vertigo220  
https://github.com/ykon/w10wheel.net/issues/4#issuecomment-766172628

