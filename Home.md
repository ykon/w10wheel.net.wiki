## Installation:
Download `W10Wheel.NET-<version>.zip` from [Releases](https://github.com/ykon/w10wheel.net/releases), extract it and run `W10Wheel.exe`.  
Since v2.8.0, no .NET installation is required.  
Since v2.9.1, the release also has `W10Wheel.NET-<version>-no-runtime.zip`, a build without the .NET runtime. It requires the [.NET 11 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/11.0) (x64) to be installed, which you can then keep up to date yourself (e.g. with Microsoft Update), without waiting for a new W10Wheel when .NET has a security fix.  
See the README for the [SmartScreen warning](https://github.com/ykon/w10wheel.net#download) and [upgrading from 2.7.x](https://github.com/ykon/w10wheel.net#upgrading-from-27x).

## Usage:
Since v2.9.0, the settings are in a settings dialog: right-click the tray icon and choose **Settings...** (the other items of the tray menu are Remap Settings... (since v2.11.0), Pause, About and Exit; a double click on the tray icon switches Pause). A change is applied and saved at once. The pages of the dialog are General, Trigger, Scroll, Accel Table, Real Wheel Mode, VH Adjuster, Excluded Programs (since v2.10.0) and H-Scroll Compatibility (since v2.14.0), and the tooltips explain each setting, with its name in the properties file.  
**Pause** passes all the input as it is: since v2.13.0, the mouse and keyboard hooks are removed while it is on, and installed again when it is turned off (`W10Wheel.exe --sendPause [true|false]`, `--sendPassMode` before v2.13.0).  
The properties file is stored in the user directory (`.W10Wheel.properties` for Default). Only the settings changed in W10Wheel are written to it: the other lines (settings edited by hand, comments) are kept. After editing it while W10Wheel is running, click **Reload** in the settings dialog (or run `W10Wheel.exe --sendReloadProp`).  
Since v2.10.0, scrolling is disabled in the programs added in the **Excluded Programs** page: all the triggers work as the buttons and the key usually do. The window under the cursor when a trigger is pressed is judged. **Add from Window...** (since v2.12.0) lists the open windows and adds the program of the one chosen: a UWP app (such as Calculator or Settings) or a packaged app (such as the Notepad of Windows 11) by its ID (AUMID), so it stays excluded after the app is updated, and another program by the full path of its .exe. Since v2.13.0, the list of the open windows can be narrowed by typing in **Filter** (by the title, the program or the path), and shows the path or AUMID to be added for the window chosen. **Browse...** adds a program (.exe) by its full path. An entry that is not found (an uninstalled app, or a program moved to another folder by an update) has a warning icon. The list is saved beside the properties file (`.W10Wheel.exclusions` for Default, `.W10Wheel.<name>.exclusions` for the others), a full path or `aumid:<AUMID>` on each line. It replaces `excludeAvast`: to exclude Avast, add `AvastUI.exe`.  
Since v2.14.0, the horizontal scroll also works in programs that do not scroll with the horizontal wheel, such as the file list of Explorer: in the programs added in the **H-Scroll Compatibility** page, W10Wheel scrolls the horizontal scroll bar of the window under the cursor (when the scroll starts) instead. Explorer is in the list by default, and the list is used when Horizontal Scroll is enabled. In a window where no horizontal scroll bar is found, or more than one (such as a window with several panes), the horizontal wheel is sent as before. The amount scrolled follows the Windows setting for the horizontal wheel (the characters scrolled at a time). Programs are added and removed as in Excluded Programs, and the list is saved beside the properties file (`.W10Wheel.hscroll` for Default, `.W10Wheel.<name>.hscroll` for the others).  
Since v2.15.0, Real Wheel Mode can play a click for each notch of the vertical wheel, like the notches of a real wheel: check **Notch Sound** in the Real Wheel Mode page, and choose the sound (Ratchet, Click or Plastic) and its volume there (`notchSound`, `notchSoundType` and `notchSoundVolume` in the properties file). A change of them plays the sound once. It is off by default.  
Since v2.11.0, the mouse buttons can be remapped, as X-Mouse Button Control assigns them (for example Right as Middle, or X1 as Right): choose **Remap Settings...** in the tray menu. Each button can become Left, Right, Middle, X1 (Back), X2 (Forward) or Disable (does nothing); a blank item keeps the button as it is. Unlike the other settings, the changes are saved and take effect only when you click **Apply**. Remapping works only while W10Wheel runs as administrator (the dialog offers **Restart as administrator**).  
Left and Right must each be assigned to some button, or Apply shows an error. A button used as the Middle, X1 or X2 trigger cannot be used as Left or Right, as it scrolls; if a trigger change leaves Left or Right only on the trigger, remapping is paused until the trigger is changed back. The triggers are judged on the physical buttons: with RightDrag and Right as Middle, dragging with Right scrolls and a click without dragging sends Middle. The buttons are also replaced over excluded programs, but not the buttons sent by other software or the middle click of Send MiddleClick. The remap settings are shared by all properties and saved in `.W10Wheel.remap` in the user directory, read at startup (not by Reload).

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

The default is RightDragTrigger (RightDrag in the settings dialog): hold the right button and move to scroll, or release it without moving for a right click.

## Recovery:
If W10Wheel stays in scroll mode, hold down **Escape** and click. This initializes the state and ends scroll mode (`W10Wheel.exe --sendInitState` does the same).

In Pause (Pass Mode), the buttons are not remapped. If a wrong remap setting makes the buttons hard to use, double-click the tray icon to turn on Pause and use the original buttons.

If the mouse or the keyboard stops responding, press **Ctrl+Alt+Delete** and open the Task Manager. In most cases, this alone gives you back control; if it does not, try it a few times. If it still does not work, find W10Wheel in the Task Manager and end its process (`W10Wheel.exe --sendExit` also exits it).

When W10Wheel runs together with WheelBall or similar software, it may become impossible to exit for an unknown reason. In that case, the only way is to restart Windows.

## Additional Use Notes

- W10Wheel.NET, like any Windows program, is constrained by privileges and can't manipulate apps that run with higher privilege levels. In other words, in order to work in admin windows, which range from Windows Computer Management (Device Manager, Disk Management, Task Scheduler, Event Viewer, Task Manager, etc) and "How do you want to open this file?" pop-ups to any app run as administrator by the user, W10Wheel must be running as an administrator. Since v2.9.0, W10Wheel asks at startup whether to restart as administrator (UAC asks for permission), and the General page of the settings dialog has a **Restart as administrator** button. To start it as administrator automatically when you sign in, the easiest and best way is by doing the following:

  1. Create a shortcut to it (right-click -> Create Shortcut)
  2. Place the shortcut in the startup folder (open file explorer and enter %appdata%\Microsoft\Windows\Start Menu\Programs\Startup into the location bar and press enter, or use C:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp to add it to startup for all users, then put the shortcut there)
  3. _Then_ (this sometimes, though not always--so best to just be safe--has to be done _after_ moving the shortcut) open the shortcut's properties (Alt+double-click or right-click -> Properties (at the bottom of the pop-up)
  4. Set it to run as administrator one of two ways (not sure what the difference is, but either should work, though I _think_ the second is necessary to make it work for all users; UAC may pop up asking for confirmation, so just say yes if it does)

     - Shortcut tab -> Advanced (Alt+d) -> Check "Run as administrator" (Alt+r) -> OK -> OK
     - Compatibility tab -> "Run this program as an administrator" (Settings section) -> OK
  5. This can also be done via the registry, but this should only be done by advanced users who know what they're doing and with a particular need to do so, and is only included to show the necessary locations and values. First, create the proper value (string where the name is whatever you want (e.g. W10Wheel.NET) and the data is the path of W10Wheel, including the exe) under HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Run or HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run (to add to startup for current user or everyone, respectively), then set to run as admin by creating values in HKCU\SOFTWARE\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Layers or HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Layers (string with name=path including exe and data=RUNASADMIN).

- Browsers have an "autoscroll" feature that can cause unexpected and unwanted behavior when scrolling with the middle mouse button (MMB). With this enabled, if the MMB is pressed while the cursor is _completely_ still, it will activate a fast scrolling method which can be difficult to control and can't be deactivated unless the MMB is pressed while the cursor is again _completely_ still (which can be difficult sometimes due to TrackPoint drift). To disable this in Firefox and its forks, depending on the version, go into Options > General > Scroll down to "Browsing" section > uncheck "use autoscrolling" or Options > Advanced > General > uncheck "Use autoscrolling." In Chrome/Brave/Vivaldi use the ["No smooth scroll 2"](https://chrome.google.com/webstore/detail/no-smooth-scroll-2/hmnphcnjmmddnocmhmdmlgbdkabcccho) extension (no need to activate it and it doesn't have any settings, but note extensions don't work on the store page, so switch to another tab _and reload it_ to test).

by @vertigo220  
https://github.com/ykon/w10wheel.net/issues/4#issuecomment-766172628

