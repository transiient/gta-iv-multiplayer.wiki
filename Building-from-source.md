# Building the MIV client and server from source

The MIV server and client can easily be built from the source if you're into that. Here's how.

1. Go into your favourite folder, and `git clone` the repository. `git clone https://github.com/vhexs/gta-iv-multiplayer`
2. Open up Visual Studio, go into the root folder of the project, and open the `.sln` file.
3. Click build. If you get errors, follow the next steps. If you don't, it's all done.

4. Expand `MIVSDK` in the solution explorer.

If one of the errors shows `SharpDX.dll`, follow steps 5-7.

5. Open the NuGet Package Manager by clicking `Tools > Library Package Manager > Manage NuGet Packages For Solution`.
6. Click Online in the left sidebar and use the search bar in the top right to search for `SharpDX`. Click Install beside the first package.
7. Make sure all the options are selected on the popup, and click OK. Once it's done installing, close the package manager.
8. 

_To be completed_