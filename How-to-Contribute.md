> Warning, this page is about TouchScript version 5.

Hi.  
We are glad that you decided to contribute to **TouchScript**.  
Even if you are here just to build the library from sources, it's always the first step to a pull request!

This page contains everything you should know to build **TouchScript** and start contributing.

## Project Structure
The project is split into several sub-projects and sections.

When you first clone the repository (and we recommend to use current [develop branch](https://github.com/InteractiveLab/TouchScript/tree/develop) to be up-to-date with ongoing development) you will see the following folder structure:
- **Docs**  
_Sources to generate docs._
- **Lib**  
_The folder where other projects are looking for UnityEngine.dll and UnityEditor.dll._
- **TouchScript**  
_Core sources._
- **TouchScript.Editor**  
_Core editor scripts sources._
- **TouchScript.Inputs**  
_Various additional input sources TouchScript supports._
- **TouchScript.Other**  
_Stuff which is not part of core sources but is needed for some specific functionality._
- **UnityPackages**  
_Build scripts, Unity projects for different platforms, examples._

## Building TouchScript
First of all (as you might already noticed) you will need to provide _UnityEngine.dll_ and _UnityEditor.dll_ by copying them to _Lib_ folder. Visual Studio solution is configured to look for them in this folder, and it would be a really bad idea to commit these DLLs into the repository.

If you are on Windows you can find these DLLs here: _c:\Program Files (x86)\Unity\Editor\Data\Managed\_.  
On OS X they should be here: _/Applications/Unity/Unity.app/Contents/Frameworks/Managed/_.

The main Visual Studio solution is called **TouchScript.sln** and resides in the project's root. To build TouchScript you can either use this solution or _build script_ at _UnityPackages/build.sh_ which also copies examples from _UnityPackages/TouchScript_ project.

## How does TouchScript Work?
If you want to know how TouchScript internals work we got several documents just for you:
- [Main Ideas Behind TouchScript](Main-Ideas-Behind-TouchScript),
- [Architectural Decisions](Architectural-Decisions),
- [The Journey of a Touch Point](The-Journey-of-a-Touch-Point).

## How to Contribute?
**TouchScript** is an open source project, like all the other open source projects out there it needs your support!  
You can contribute in several ways:
- **Fix bugs in code** — if you found a bug and know how to fix it, it will be very helpful for the project if you fixed it and submitted a pull request;
- **Add features** — if you need a specific feature for your project and think that it could be useful for others, feel free to submit a pull request;
- **Write tutorials** — if you are not a developer or are not experienced enough to read TouchScript's code, you can still help by updating the docs and writing tutorials. Because good documentation is what makes an open source project alive;
- **Test it on devices** — TouchScript can be used on various devices but we don't have all of them nor we have time to test the library everywhere, so we would be really glad if you could run examples or test your project using TouchScript on devices you have.

If you fixed a bug, added a feature or corrected a typo in comments and want to contribute this fix, before doing a pull request please do the following:
- Read [Main Ideas Behind TouchScript](Main-Ideas-Behind-TouchScript).  
Unfortunately, if your code conflicts with general vision of what TouchScript is and what it isn't, your code will not be accepted.
- Read [Architectural Decisions](Architectural-Decisions).  
There might be a reason why this or that feature is implemented this way.
- Read [Code Conventions](Code-Conventions) and make sure that your code follows them. We try to keep the repository clean and uniform.

With all these steps done your awesome new feature or fix of a hard-to-find bug is more than welcome!