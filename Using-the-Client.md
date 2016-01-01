# Using the client

_Client files can be downloaded from [here](https://github.com/achlubek/gta-iv-multiplayer/blob/gh-pages/miv_alpha_2_bin_rel.7z) or [built from source](https://github.com/achlubek/gta-iv-multiplayer/wiki/building-from-source)._

----

## Installing Client
1. Copy all the files from the `client` directory to your GTA IV installation directory (that which contains GTAIV.exe and paul.dll). _If files already exist there, use those instead of the ones bundled, as yours are probably newer._
2. Edit server.ini in your favourite text/code editor (Notepad++ is recommended for ease). Set the IP and port to your server IP and port, and set your server nickname.
3. Run GTA IV.
4. Press `L` key and MIV will connect to the server. **Make sure you are out of any building or car before doing this.**

## Removing Client
Delete the following files:
* `MIVSDK.dll`
* `server.ini`
* `ScriptHook.dll`
* `ScriptHookDotNet.dll`
* `ScriptHookDotNet.asi`
* `scripts\miv_client.net.dll`

If you didn't have `xlive.dll` before installing, then delete this too if you like.

**WARNING:** If you were using LCPDFR or another mod that uses ScriptHook/ScriptHookDotNet, you'll have to copy the files from that mod back to your game directory after deleting the ones that came with MIV. Deleting all the above files except `ScriptHook.dll` and `ScriptHookDotNet.asi` _might_ work but isn't recommended.