## Project file structure
TODO

## Building new releases
- Branch off master when working towards a new version of the software.
- Tag all completed releases starting with "exp-" (experimental) and then the version number.

## Version Numbers
Litrl version numbers can be interpreted as follows: StableIteration, ExperimentalIteration, Revision, Patch. A stable version of the software is never expected to be released so StableIteration will always be 0. If ExperimentalIteration is incremented, you can assume the new version will not work with the old version, or that it saves data differently.
  
Example: 0.10.0.1 means: Unstable, Experimental Iteration 10, no revisions, one patch.

## Building the software
Litrl Browser was written in C# (User Interface) and Python 2.7 (Detectors).

Tools needed: Visual Studio Community 2017, PyScripter, pip install of the libraries used by Litrl (see the Install.cmd batch file)

The user interface of the project was built using Visual Studio 2017 Community. There is a .sln solution file in the LITRL folder. The detectors (clickbait, satire, and falsifications) are separate from this Visual Studio project since PyScripter was used to work on them individually. There are PyScripter project files in each detector folder.

After you open the Visual Studio solution, set the Project Build Type to Debug|x64 if you are making frequent changes, or Release|x64 if you are planning on building the installer. Press "Start" and the software should throw an exception. The software will build properly, but the Python virtual environment (using virtualenv) is not setup where the project was built, causing the exception. Open up the build location (.\litrl\vs_solution\LITRL\Decoy\bin\x64\Debug) and run the Install.cmd batch file. This will create the Python environment which the browser depends on. You also need the dependencies (VC++ 2017 redistributable: https://aka.ms/vs/15/release/vc_redist.x64.exe, .NET 4.6.2 (minimum) runtime: https://dotnet.microsoft.com/download/thank-you/net462). You may not need to install these because VS Community will probably install versions of these that will work.

Press "Start" in Visual Studio again and the browser should launch correctly.

## The Installer
NSIS was used to create the installer, with Zip2Exe. The normal process is to ZIP everything in the Debug or Release folder after building the project in Visual Studio (make sure you EXCLUDE the PyDeps folder if you set up the Python environment, something that you probably will do for Debug). Zip2Exe was used with a custom Modern.nsh config file found under "working_installer_info" in our repository. Copy that into the config folder for Zip2Exe (normally C:\Program Files (x86)\NSIS\Contrib\zip2exe).

Installer name should always be: "Litrl Browser <VersionNumber as described above> Experimental"
