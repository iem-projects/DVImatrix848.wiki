#DVImatrix848

![DVImatrix848](https://raw.githubusercontent.com/iem-projects/DVImatrix848/master/media/DVImatrix848.svg)

Remote Control for an 8x8 DVI routing matrix

##Introduction
`DVImatrix848` allows you to remote-control a DVI routing matrix via an RS232 (aka *serial line*).

Currently supported devices

- Gefen EXT-DVI-848

If you do not have one of the supported devices, `DVImatrix848` is of *very limited* use (if any)

## Setup

Connect you DVI matrix device to your computer via a serial cable.

##Usage

On start, the application will scan for available serial ports.
It will try to connect to the port it used last time, and - if that fails - will chose one of the available ones.

Once you are connected to the serial port, you can then choose an *input* (listed in the left-most column) for an *output* (as listed in the top-most row) (and repeat ad lib).

### Changing the serial port
The used serial port can be changed via the "Configuration" menu.
If the desired serial port does not show up, select <kbd>Rescan</kbd> to scan for newly attached serial devices.

### Changing inputs and outputs
You can change the labels for the inputs and outputs by pressing <kbd>Ctrl</kbd>+<kbd>E</kbd>,
which will make the labels modifiable.
Once you have edited all labels to your satisfaction, press <kbd>Ctrl</kbd>+<kbd>E</kbd> again.
The new labels will be saved when you quit the application via <kbd>Ctrl</kbd>+<kbd>Q</kbd>.

The number of inputs and outputs can be changed by editing the [configuration file](#configuration-file), and appending (or deleting) new labels in the input (resp. output) section.

### Getting the status from the device
The application will query the current routing state from the device either when the user clicks on the <kbd>Get State</kbd> button in the upper-left corner or when the application connects to a new serial port (either on application startup or when the user selects a new serial port via the menu).

This can be configured via the `fetchstate` value in the [configuration file](#configuration-file) (in the `generic` section).
Possible configurations are:
- `never` (do not fetch the routing state from the device)
- `automatic` (fetch the routing state on startup and when a new serial port is selected)
- `interactive` (fetch the routing state when the user requests it via the <kbd>Get State</kbd> button)
- `always` (both *automatic* and *interactive* fetching of the routing state)

### Emergency Routing

If the terminal you are running `DVImatrix848` on is controlled via a DVImatrix,
it is very easy to lock yourself out (by simply un-routing your terminal).

To prevent such situations, you can store an `emergency routing matrix`
via `File->Store`.
This special routing can be activated using the `File->Restore` menu, or via 
<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>.

If you don't want to prevent the emergency matrix from being accidentally overwritten
with something less usable, you can set the `emergencystore` value in the [configuration file](#configuration-file) (in the `generic` section) to `false`.

#### Global Hotkey

If you accidentally switched away the monitor used to interact with `DVImatrix848`,
you might not be able to run the keyboard shortcut in the correct window.

If you still have keyboard access to the machine, you can use the *global* hotkey (if enabled, see below),
by double-pressing <kbd>ScrollLock</kbd>-<kbd>ScrollLock</kbd>.

This will restore the emergency matrix if `DVImatrix848` is running.
If `DVImatrix848` is not running, it will be started.

To enable a *global* hotkey (that works from any application), add the `DVImatrix848key.exe` to the *autostart* applications:

- start the Windows explorer
- find the hotkey application
 - navigate to the `DVImatrix848` folder (e.g. `C:\Programs\DVImatrix848`)
 - select `DVImatrix848key.exe`
 - press <kbd>Ctrl</kbd>-<kbd>C</kbd> to copy it
- put it int the `Autostart` folder:
 - navigate to `%AppData%`
  - in the address bar, simply enter `%AddData%` and hit <kbd>Enter</kbd>
  - **OR** go to `C:\Users\USERNAME\AppData\Roaming` (replace *USERNAME* with your username); this works for a standard installation on *Win7*; check the help/internet if you are running a different system.
 - from there, navgiate to `Microsoft\Windows\Startmenu\Programs\Autostart`
 - *right-click* and select `Paste Shortcut`
- if you want, you can rename the created shortcut to something like *DVImatrix848 hotkey*


# Configuration File

On W32 you can find the configuration file in `%AppData%\iem.at\DVImatrix848\setup.json` (the actual value of `%AppData%` depends on your setup, but is typically something like `C:\Users\fudel\AppData\roaming`).
On unix-like systems (like Linux), the configuration is stored in `~/.config/iem.at/DVImatrix848/setup.json` (with `~` being your home directory)

Most features of `DVImatrix848` are configured directly from the application itself,
so you might never need to access this file.

However, some expert settings, can only be changed by editing the configuration file directly.