The rest of this wiki is for how to make your own games using GameMaker, but if you're interested in what operating systems GameMaker-made games support (maybe you need to answer a question from one of your players) you'll find that on this page.

<br>

### Android

GameMaker itself supports a wide range of Android OS versions and devices, but Google Play does not (and Amazon requires fairly recent APIs also). You may find that you can build and test using old devices and old API versions, but you would not be able to publish these on some stores, or you would not be able to enable support for the old devices you would like to support, and there is nothing we can do about any of this.

All games are 64bit-only.

<br>

### HTML5

* Games support a wide range of current browsers: all Chromium-based browsers (such as Opera/OperaGX, Chrome, Edge, and Vivaldi), plus Safari and Firefox.
* Mobile variants of all of these are supported also
* Please note that old IE 11 is not fully supported, because it does not support WebGL, and some older mobile device browsers may have the same issue; however, you can usually run games in these browsers if WebGL was disabled in Game Options when that game was built

<br>

### iOS/iPadOS

* iOS/iPadOS 13.0 or above is required

<br>

### macOS

* OS X 10.9 or later is required for AppStore games
* OS X 10.7 or later is required for non-AppStore games
* All games are 64bit-only

<br>

### tvOS

* tvOS 12.0 or above is required

<br>

### Ubuntu

* Ubuntu 16 or later is required - other distros can usually run the games GameMaker generates with no issues, but we only state support for Ubuntu, so if you have issues playing games on these other platforms you will need to investigate this yourself
* All games are 64bit-only

<br>

### Windows

* Windows 8 and newer only (games will not launch on Windows 7)
* Recent "2024" versions of GameMaker require Windows Media Pack also and so may not launch on "Windows N" installs - as of the 2024.14 release, YYC builds will launch on "Windows N" installs again, but will not be able to play video (VM builds will continue to advise there is a problem on startup)
* All games are always 64bit
* x64 and ARM64 are supported
* Third-party extensions you have used in your game could potentially not support Windows 8 support, so please speak to the asset/extension author if you have any issues with Windows 8 support