Welcome to the OpenSpace-IntelMac wiki!

## Compiling on Intel Macs
### The problem
OpenSpace 0.21.0 needs some changes to the codebase before it will compile on XCode 15, since XCode does not support all the features in the C++ standard version 20. A version which does compile on XCode 15.4 is at https://github.com/hn-88/OpenSpace/tree/ToCompileOnMacOS and all the issues which had to be overcome to reach that point can be seen [in the closed issues](https://github.com/hn-88/OpenSpace-AppleSiliconMac/issues?q=is%3Aissue%20state%3Aclosed). But this will not compile cleanly on XCode 15.2, which is the highest version of XCode available on [Github Intel Mac runners](https://github.com/actions/runner-images/blob/main/images/macos/macos-13-Readme.md) due to incomplete support for C++ 20 features - [many of which require XCode 15.3 or later](https://developer.apple.com/xcode/cpp/). Writing workarounds for each of these missing features is likely to take time.

A possible workaround may be for Intel Mac users to install XCode 15.3 (or higher, if available) and compile OpenSpace on their own machines. 

How to install XCode 15.3 - https://developer.apple.com/support/xcode/

A script which will do the install - TODO


