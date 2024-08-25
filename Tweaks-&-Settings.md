### Map Sleep
There's normally a 10 millisecond sleep in the map render code, which makes it very laggy.<br/>
This setting lets you change or remove that.

### Editor Camera
Settings to adjust the speed of the editor free camera. Separate settings for base speed, shift speed, and control speed.

### Disable Placement Support Check
If enabled, disables the check for a supporting surface when placing parts (eg. pipes, wedges don't need to connect).

### Disable Merge Check
If enabled, disables the check for a connecting surface when merging two subgrids (ie. lets you merge grids even if they're not connected)

### Fast Main Menu Fade
Speeds up the main menu fade out/in when loading a save or returning to main menu (speeds up loading since it waits for the transition to end before starting)

### Skip Loading Finish Animation
Normally when loading into or exiting a world, once the loading finishes, the progress bar animates from its current percentage to 100%.<br/>
The animation is purely visual but it waits for it before spawning you in.<br/>
This tweak skips the animation so you start spawning immediately once ready.

### Show Hidden Components
If enabled, the editor component picker will include components marked as hidden (mainly deprecated ones).<br/>
Changing this setting requires reloading the save/world to apply.

### Force Borderless Fullscreen
Changes fullscreen to open as borderless instead of exclusive.<br/>
You need to toggle fullscreen off and on for it to update.

### Disable Minimize on Focus Lost
Disables the window automatically minimizing when it loses focus in fullscreen.<br/>
Turning fullscreen off and back on while this is enabled also fixes the window being forced on top of all other windows.

### Dev Mode
Enables developer tools on the main menu (requires reopening the main menu).