Welcome to the OpenSpace-IntelMac wiki!

## Compiling on Intel Macs
### The problem
OpenSpace 0.21.0 needs some changes to the codebase before it will compile on XCode 15, since XCode does not support all the features in the C++ standard version 20. A version which does compile on XCode 15.4 is at https://github.com/hn-88/OpenSpace/tree/ToCompileOnMacOS and all the issues which had to be overcome to reach that point can be seen [in the closed issues](https://github.com/hn-88/OpenSpace-AppleSiliconMac/issues?q=is%3Aissue%20state%3Aclosed). But this will not compile cleanly on XCode 15.2, which is the highest version of XCode available on [Github Intel Mac runners](https://github.com/actions/runner-images/blob/main/images/macos/macos-13-Readme.md) due to incomplete support for C++ 20 features - [many of which require XCode 15.3 or later](https://developer.apple.com/xcode/cpp/). Writing workarounds for each of these missing features is likely to take time.

A possible workaround may be for Intel Mac users to install XCode 15.3 (or higher, if available) and compile OpenSpace on their own machines. For running the script below, Homebrew would also need to be installed, to make the installation of other required packages easier.

### Prerequisites

How to install XCode 15.3 - https://developer.apple.com/support/xcode/

How to install Homebrew - https://brew.sh/

The compile process may take half an hour or several hours, depending on how fast your computer and internet connection are. Many GB of packages would be downloaded during this process, so please be prepared with at least 20 GB of free disk space and a fast internet connection. 

After installing Homebrew, download this script (right-click and save as) which will do the install - [compileopenspace.sh](https://raw.githubusercontent.com/hn-88/OpenSpace-IntelMac/refs/heads/main/compileopenspace.sh)

**Please note: This script does not work if XCode version is 15.2 or lower. Also, this is for Intel Mac only, not for Apple Silicon Macs.**

(Someone who knows how to create homebrew scripts can help us create a single unified homebrew install script which can do all the steps here automatically.)

To run the script, open Terminal, cd to the folder where the script resides, and type `bash compileopenspace.sh` and then `Enter`

If you run the script within your Downloads folder, it will create an OpenSpace folder there, and continue to compile there. 



