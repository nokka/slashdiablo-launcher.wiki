Check this list for a problem that you have encountered:
* [I'm getting an error while launching the game](#im-getting-an-error-while-launching-the-game)
* [I'm getting an error while running the DEP fix](#im-getting-an-error-while-running-the-dep-fix)
* [I ran the DEP fix and I'm still getting errors](#i-ran-the-dep-fix-and-im-still-getting-errors)
* [My custom maphack config keeps getting overwritten when the launcher applies patches](#my-custom-maphack-config-keeps-getting-overwritten-when-the-launcher-applies-patches)
* [UNHANDLED EXCEPTION: ACCESS VIOLATION (C0000005)](#unhandled-exception-access-violation-c0000005)
* [CD-Rom drive error](#cd-rom-drive-error)
* [An exception (C000000D) occurred during DllEntrypoint or DllMain in module](#an-exception-c000000d-occurred-during-dllentrypoint-or-dllmain-in-module)

#### I'm getting an error while launching the game
Launching games require privilege to do so, most often the problem is caused if you have installed the game in a folder that requires elevated privileges like `C:\Program Files (x86)`. The problem is solved by starting the launcher in admin mode. Just right click it and click `Run as administrator`.

#### I'm getting an error while running the DEP fix
This has to do with privileges. Start the launcher as an administrator by right clicking it and click `Run as administator`.

#### I ran the DEP fix and I'm still getting errors
Did you forget to reboot? Otherwise run it manually, it's the `DEP_fix.bat` in your Diablo II directory.

#### My custom maphack config keeps getting overwritten when the launcher applies patches
The launcher downloads the default Slashdiablo maphack config if you don't specify that it should be ignored. There's an option on your game install in `Game settings` called `Override maphack config`. If you enable this the launcher won't download new maphack configs and leave your custom config on disk.

#### UNHANDLED EXCEPTION: ACCESS VIOLATION (C0000005)
This is a common error, which is usually caused by DEP issues, try running the DEP fix and rebooting, otherwise try the Slashdiablo Discord for more help.

#### CD-Rom drive error
If you get an error saying that the Game.exe can't be found you have patched the game while running the launcher as admin, and now you're running it without admin privileges. This is causing an error because the launcher isn't allowed to run the Game.exe. Simply run the launcher as admin.

#### An exception (C000000D) occurred during DllEntrypoint or DllMain in module
Sometimes when closing Diablo II on Windows you will encounter this error and it is related to `glide3x.dll` but is caused by the HD mod/Autoinjector, there is no work around available at the moment but as soon as it is, the launcher will automatically make it available for you.