You will find in this page detailed instructions to install PVSnesLib latest release on Windows or Linux (ubuntu or other debian distribution) environment.

Before continuing, please keep in mind that PVsneslib works only on 32 bits system for now.

To follow this guide, you will need :

- the latest release of PVsneslib

and these required dependencies
- msys if you are on Windows environment
- GCC for some tools
- python 3
- text editor
- emulator to test the roms

All other required dependencies to use it are provided in the archive to download.
If you want to go further and build the latest version from sources, you can follow this page which explain how to do it : 

Required dependencies

MSYS

PVsneslib need application to run scripts and makefiles like on Linux environments.
If you are on Linux environment, you can ignore this step but on Windows, you will need a tool to do it : MSYS

Other tools as git bash or cygwin are not compatible for now.

GCC




Python 3

On Windows, download and install the latest version of python 3 compatible with your OS version :
https://www.python.org/downloads/windows/

On Linux, depending your distribution, you probably have a package management installed and you can install it easily from command line.
For example, if you package manager is apt, just run 
sudo apt install python3

Python is used to optimize the code produced, it needs to be added in your path and accessible directly from the python command. If the command python --version does not work on your computer, you will have issues while using the script in PVsneslib.

Please note that the code is still compatible with Python 2 but we do not recommend to use this old version.


Text editor

Any text editor will allow you to write your code but you will need to use a terminal beside to execute the make commands to build your project.

For convenience reasons, we recommend to use Visual Studio Code which is cross platform. To do it, you can follow this wiki page.

Emulator

A lot of emulators for the Super Nintendo SNES are available and the behaviour of your code can be different depending the one you use.
If you are on Windows, we directly recommend to use no$snes https://problemkaputt.de/sns.htm which contains usefull functionalities.

Otherwise, you can use Mesen-S https://www.mesen.ca/ which is a high-accuracy emulator for Windows and Linux.

You can use any other emulator you want but in all cases, it is important to test you rom on different one which wich works as nearest possible than the real hardware.

Installing PVSnesLib

From the version 3.5.0 (May 2022), PVsneslib is now packaged in one zip to ease the installation.

The first thing you need is to download the latest version of PVsneslib then extract it where you want.
For example, if you are on Windows, you could extract it under C:/snesdev directory.

Then, you need to create a new environment variable PVSNESLIB_HOME to provide the path to this directory.
On windows, you can set PVSNESLIB_HOME to /c/snesdev by using this command line: setx PVSNESLIB_HOME "/c/snesdev", or you can set it manually like it is shown below:

Be careful: the path must be in Unix style (/c/ instead of c:\) on Windows too ! Do not forget that if you change your environment variable, you will probably need to launch a new command prompt to take it into account.


On Linux, depending your distribution, you have different ways to create this variable.



Now everything is installed correctly, you can validate that it works correctly by compiling the hello world sample. Just go under your installation path, snes-eamples>hello_world and run the make command.


If you encounter an issue or for any remark, please join us on Discord !
