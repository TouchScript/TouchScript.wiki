## Setting up environment
1. Clone [the repository](https://github.com/TouchScript/TouchScript.git) on your hard drive.
2. Copy _UnityEngine.dll_ and _UnityEditor.dll_ to [Lib](https://github.com/TouchScript/TouchScript/tree/master/Lib) folder.  
If you are on Windows you can find these DLLs here: _c:\Program Files (x86)\Unity\Editor\Data\Managed\_.  
On OS X they should be here: _/Applications/Unity/Unity.app/Contents/Frameworks/Managed/_.  
Visual Studio solution is configured to look for them in this folder.

## Building
The main Visual Studio solution is called **TouchScript.sln** and resides in the project root.  
To build TouchScript you can either 
- open this solution in Visual Studio or MonoDevelop,
- use _/compile.sh_ script.

_compile.sh_ uses **mdtool** on Mac and **msbuild** on Windows.  
You need either to have
- mdtool at _/Applications/Unity/MonoDevelop.app/Contents/MacOS/mdtool_,
- msbuild.exe at _/c/Windows/Microsoft.NET/Framework/v4.0.30319/msbuild.exe_,  
or to update the script accordingly.

## Packaging
