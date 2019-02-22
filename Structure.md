# Project Structure

* **build-tool** - The source for the tool to build the maps
  * **Source.Build.CMD** - The source of the commandline-tool
  * **Source.Build.Pipeline** - The source of the library that finally compiles the maps
  * **Source.Build.UI** - The source of the windows UI
* **src** - The source for the vpk (maps, models, materials, etc.)
  * **maps** - The folder containing the maps

## Naming

The maps follow the naming convention A_B_C where

* A = the id of the campaign
* B = the id of the map
* C = the title of the map

# Build tool

The build tool is written in C# and follows .Net-Standard 2.0 with a command line tool written in .Net-Core 2.0. The UI is written in WPF and as such is only working on Windows. 

Maybe someone wants to write a UI for other platforms at one point in the future, however, the team working on and with the tool only uses windows, so there is no reason in developing it for another platform.