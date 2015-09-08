## Setting up environment
1. Clone [the repository](https://github.com/TouchScript/TouchScript.git) on your hard drive.
2. Copy _UnityEngine.dll_ , _UnityEditor.dll_ and _UnityEngine.UI.dll_ to [Lib](https://github.com/TouchScript/TouchScript/tree/master/Lib) folder.  
If you are on Windows you can find these DLLs here: _c:\Program Files (x86)\Unity\Editor\Data\Managed\_ and _c:\Program Files (x86)\Unity\Editor\Data\UnityExtensions\Unity\GUISystem\_.   
On OS X they should be here: _/Applications/Unity/Unity.app/Contents/Frameworks/Managed/_.  
Visual Studio solution is configured to look for them in this folder.

## Building
The main Visual Studio solution is called **TouchScript.sln** and resides in the project root.  
To build TouchScript you can either 
- open this solution in Visual Studio or MonoDevelop,
- use **/compile.sh** script.

_compile.sh_ uses **mdtool** on Mac and **msbuild** on Windows.  
You need either to have
- mdtool at _/Applications/Unity/MonoDevelop.app/Contents/MacOS/mdtool_,
- msbuild.exe at _/c/Windows/Microsoft.NET/Framework/v4.0.30319/msbuild.exe_,  
or to update the script accordingly.

## Syncing examples
Examples are stored in _UnityPackages/TouchScript_ project. All other projects are set to ignore _Examples_ folder. To build packages you need to sync all projects in _UnityPackages_ folder with _TouchScript_ project. This is done using **/sync.sh** script.

## Packaging
Use **/package.sh** to package individual projects.  
Usage: ```package.sh <project folder> <package path> <examples package path>```