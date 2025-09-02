## Windows IDE

* Windows 8 or newer is required (Windows 7 and Vista support ended with 2024.11)
* Windows Server variants are not officially supported, but may work if you configure them correctly
* GameMaker itself and exported games can be run on x64 and ARM machines
* GameMaker requires NTFS-formatted drives for all save/load locations
* **Windows devices cannot build games for any Apple platforms (you will need a separate Mac for that) or Ubuntu (you will need a separate Ubuntu machine for that)**

<br>

## macOS IDE

**Please don't use macOS/iOS/tvOS/Xcode *developer* and *beta* builds - Apple's beta builds are often subject to large changes and an issue in one version may not be present in the next update. Be aware we will only fix issues present in their release builds.**

* macOS Ventura or newer is required by GameMaker; however, for actually submitting to Apple you will need to be using Sonoma 14.5 or newer, so we obviously recommend that you use a suitable version for this
* Whenever possible, we would recommend you leave case-sensitivity off when setting up your macOS machine (which is the default when installing macOS), as external build tools and SDKs may not support this
* Be aware that Xcode is required to be installed separately before you can build any "Apple platform" packages, and Xcode has its own minimum OS version Apple will allow you to install it on - see the macOS and iOS/iPadOS/tvOS sections below for specifics
* An [Apple Developer account](https://developer.apple.com/) is required before you can use Xcode - and [this developer account will need to have a paid subscription if you want to release your game or run your game on anyone else's devices](https://developer.apple.com/support/compare-memberships/) (only dev-testing on your own machine is free these days)
* **Mac devices cannot build games for Windows platforms or any consoles (you will need a separate PC for that) or Ubuntu (you will need a separate Ubuntu machine for that)**

<br>

## Ubuntu IDE

**The Ubuntu Beta IDE is only released on the Beta channel and is not classed as suitable for a production environment at this time.**

* Ubuntu 24 LTS is the only officially-supported distro - GameMaker may work fine on other distros if you can install the .deb and the other required packages yourself, but we might not accept bug reports found when using these other distros or any customised Ubuntu kernels, etc., as we are only interested in "regular" Ubuntu feedback
* **Ubuntu devices cannot build games for Windows platforms or any consoles (you will need a separate PC for that) or any Apple platforms (you will need a separate Mac for that)**

<br>