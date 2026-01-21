The rest of this wiki is for how to _make_ your own games using GameMaker, but if you're interested in what operating systems support _playing_ GameMaker-made games (maybe you need to answer a question from one of your players) you'll find that info here.

_Not all platforms GameMaker supports are listed - consoles are obviously fixed specs and GX.games will always support the latest version of the browser, so there is nothing really to document for these._

<br>

> [!NOTE]
> GameMaker exports are 64bit-only (as most platforms/stores only allow 64bit packages), but if you're playing an older Windows game, then it might have been built when 32bit exports was still supported. Always speak to the game's own developer if you have questions about this.

<br>

| Platform | Notes |
| ------------------------------- | -------------------- |
| Android | GameMaker supports a wide range of Android OS versions and devices, but Google Play does not (and Amazon requires fairly recent APIs also). You may find that you can build and test using old devices and old API versions, but you would not be able to publish these on some stores, or you would not be able to enable support for the old devices you would like to support, and there is nothing we can do about any of this. |
| HTML5 | GameMaker supports a wide range of current browsers: <br> * All Chromium-based browsers (such as Opera/OperaGX, Chrome, Edge, and Vivaldi), plus Safari and Firefox <br> * Mobile variants of all of these are supported also <br><br>Internet Explorer is not fully supported because it does not support WebGL, and some older mobile device browsers may have the same issue; however, you can usually run games in these browsers if WebGL was disabled in Game Options when that game was built |
| iOS/iPadOS | * iOS/iPadOS 13.0 or newer <br> * Supports a wide range of devices and functionality |
| macOS | * OS X 10.9 or newer for AppStore games <br> * OS X 10.7 or newer for non-AppStore games <br> * Supports Retina and non-Retina displays <br> |
| tvOS | * tvOS 12.0 or newer <br> * Supports multiple iterations of the Siri Remote and its functionality |
| Ubuntu | * Ubuntu 16 or newer <br> * Note that your players may need to install required libraries before their system will launch your game, so see https://github.com/YoYoGames/GameMaker-Bugs/wiki/Ubuntu-GMS2#playing-games for more <br> * Other distros can usually run the games GameMaker generates with no issues, but we only state support for Ubuntu, so if you have issues playing games on these other platforms you will need to investigate this yourself |
| Windows | * Windows 8 and newer (games will not launch on Windows 7) <br> * Recent "2024" versions of GameMaker require Windows Media Pack also and so may not launch on "Windows N" installs - as of the 2024.14 release, YYC builds will launch on "Windows N" installs again, but will not be able to play video (VM builds will continue to advise there is a problem on startup) <br> * x64 and ARM64 are supported <br> * Third-party extensions you have used in your game could potentially not support Windows 8 support, so please speak to the asset/extension author if you have any issues with Windows 8 support <br> |