Your protection settings blocking files from being written/read at various stages of using GameMaker. is an extremely common source of "bug" reports. This can range from **not being able to log in to the IDE**, through **not being able to download your runtimes**, to **not being able to save projects**, and all the way to things you may not initially think were your OS permissions - such as **sounds/sprites not appearing in-game when you build your projects**.

When installing GameMaker for the first time _and after each update_, it is vital that you confirm your OS folder permissions and also your antivirus clients, firewalls, proxy servers, etc., are all still correctly set up for your GameMaker install.

This is a long article, but one we recommend new users follow from top-to-bottom and ensure they're definitely all good to go before they start using GameMaker, as the information in this guide is so often overlooked and then a support ticket or bug report is created when your answer was here all along; however, if you want to jump to a specific section then you can do so by clicking the links in the sidebar.

**All of this guide can be followed by any user, regardless of GM version.**

<br>

_As we do not have access to your machine, we are unable to determine issues with protection software beyond what is written in this guide. We will not offer any additional guidance on operating system user permissions, proxy server settings/VPNs/firewalls, or anti-virus. For Educational users, this includes situations such as "why one machine or student in a classroom doesn't work when the others do", or "why a teacher can do something and a student cannot" - for these, please ask the person who usually configures the machine instead._

<br>

### Before You Begin...

Confirm your system clock, date and timezone are actually correct, as all file saving/loading relies on accurate timestamps. Your OS clock being wrong can mean that GameMaker will incorrectly think files are/are not modified.

<br>
<hr>

## Installation

Installation may be required by your system to be performed by an administrator account (in general, we don't recommend this), as:

* On Windows, the installer will detect if additional external software packages are required to be installed in Windows in order to have a working GameMaker install
* On macOS and Ubuntu, the installers will run a post-install shell script to ensure the folders and tools GameMaker just installed are able to be used

**Do not run GameMaker itself in admin mode after you have successfully installed it, as this can cause permission problems during routine use.**

You can choose your install location during the installer, however be aware GameMaker does not support remote/portable drive installations or any form of thin-client systems. Be aware also that this only affects the location of GameMaker itself - it does not affect the default locations of GameMaker's various tools/settings folders or your project save areas (which are all documented further down on this page).

_Educational Users: There is no distributed/automated installation facility and so initial installation, licensing and runtime installation will have to be carried out at each machine. You can, however, download your runtimes once and then pass these around on your network - see [this FAQ on how to download your runtimes as a .zip](https://gamemaker.zendesk.com/hc/en-us/articles/115001342672)._

<br>
<hr>

## GameMaker's Default Folders You Must Allow Full Access To

All users on the machine will need full read+write access to all of the locations given in the blow sections, otherwise GameMaker may fail to authenticate or may not be able to build projects.

<br>

### GameMaker's System Settings

GameMaker's own settings, the tools it uses to build your projects, and information on your testing devices lives in the following location:



| OS | Folder Path |
| ------------------------------- | -------------------- |
| Windows | C:\ProgramData\GameMakerStudio2 |
| macOS | /Users/Shared/GameMakerStudio2/ (Macintosh HD > Users > Shared > GameMakerStudio2) |
| Ubuntu | /var/opt/GameMakerStudio2 <br><br> OR some newer Ubuntu versions use ~/.local/share/GameMakerStudio2 |

<br>

### Your User Settings

Each user's own preferences and settings, plus information on the projects they have worked on, lives here:

| OS | Folder Path |
| ------------------------------- | -------------------- |
| Windows | %AppData%\GameMakerStudio2 (AKA C:\Users\\[Windows username]\AppData\Roaming\GameMakerStudio2) |
| macOS | ~/.config/GameMakerStudio2/[your GameMaker username]/ (Note that .config is hidden by default, so you need to open Finder and then press Shift + Cmd + . to toggle showing hidden files and folders.) <br><br> OR newer macOS versions use /Users/[your Mac username]/Library/Application Support/GameMakerStudio2/[your GameMaker username]/ instead  |
| Ubuntu | /opt/GameMakerStudio2 (note that this path is very similar to GameMaker's program data path mentioned above, so be careful that you're looking at the correct one) <br><br> OR some newer Ubuntu versions use /home/.config/GameMakerStudio2 |

Each GM account which uses the machine will create a separate user settings folder within the location above.

<br>

### GameMaker Preferences For Project Save Locations And Folders Used During Building Your Projects

A number of locations can be configured by you after GameMaker has been installed and started once. You will find these settings in `Preferences > Paths`.

Each user's own project save locations default to:

| OS | Folder Path |
| ------------------------------- | -------------------- |
| Windows | C:\Users\\[OS username]\GameMakerProjects |
| macOS | /Users/[OS username]/GameMakerStudio2 |
| Ubuntu | /home/[OS username]/Documents/GameMakerStudio2 |

GameMaker's build locations default to: 

| OS | Temp Path | Build Cache Path |
| ---- | ---- | -------- |
| Windows | %LocalAppData%\GameMakerStudio2 | %AppData%\GameMakerStudio2\Cache |
| macOS | Specific to the OS user and uses randomly-generated values, so we can't document yours here <br><br> (open Preferences in GameMaker and get the location from there) | /Users/[OS username]/.config/GameMakerStudio2/Cache |
| Ubuntu | /tmp/GameMakerStudio2 | /home/[OS username]/.config/GameMakerStudio2/Cache |

Note that after following this guide you might need to clean your project cache via the button inside GameMaker or by manually removing the cache files in the folders mentioned above before you try building it again, so you may wish to clear any stale files out just now.

<br>

### GameMaker Preferences For Package Manager Download Locations

The location where Package Manager will download your IDE tools, the GMRT runtimes, all plugins, and all prefabs can be configured by you after GameMaker has been installed and started once. You will find these settings in `Preferences > Paths` and `Preferences > Package Manager`.

Package Manager's download and configuration folder defaults to:

| OS | Folder Path |
| ---| ------------|
| Windows | C:\Users\[OS username]\gmpm |
| macOS | /users/[USERNAME]/gmpm |
| Ubuntu | /home/[USERNAME]/gmpm |

<br>
<hr>

## Setting Antivirus Exceptions For GameMaker Locations/Files

If you're using an antivirus client, then likely you will need to add all of the folders mentioned earlier in this page to your antivirus client's exclusions list also, as your protection software locking your project/build files will often increase build times and will occasionally cause build failures.

Always try to make the exceptions as high-level as you can and for a whole folder whenever possible, as that saves you having to micro-manage individual files.

<br>

### Whitelisting The GMS2 Runtime Tools

GameMaker relies on three essential executables in your GMS2 runtimes installation folder in order to compile your projects and deploy/run your game for any GMS2 target. These are GMAssetCompiler, Igor, and Runner.

Although the previous section of this guide talked about ensuring access to GameMaker's folders, if you find your projects still fail to build and run correctly you may need to configure your antivirus/firewall for these applications individually.

| OS | Folder Path | Application Names |
| ---| ------------| ------------| 
| Windows | C:\ProgramData\GameMakerStudio2\Cache\runtimes\\[your runtime version number]\ | bin\assetcompiler\windows\x64\GMAssetCompiler.exe <br> bin\assetcompiler\windows\x64\GMAssetCompiler.dll <br> bin\igor\windows\x64\Igor.exe <br> bin\igor\windows\x64\Igor.dll <br> windows\x64\Runner.exe <br> |
| Mac IDE | /Users/Shared/GameMakerStudio2/Cache/runtimes/[your runtime version number]/ | mac/Mac-YoYoRunner-Release.dmg <br> mac/Application-Oven-1.0.dmg <br><br> M-series Macs: <br> bin/assetcompiler/osx/arm64/GMAssetCompiler.exe <br> bin/assetcompiler/osx/arm64/GMAssetCompiler.dll <br> bin/igor/osx/arm64/Igor.exe <br> bin/igor/osx/arm64/Igor.dll <br><br> Intel Macs: <br> bin/assetcompiler/osx/x64/GMAssetCompiler.exe <br> bin/assetcompiler/osx/x64/GMAssetCompiler.dll <br> bin/igor/osx/x64/Igor.exe <br> bin/igor/osx/x64/Igor.dll <br> |
| Ubuntu | /var/opt/GameMakerStudio2/Cache/runtimes/[your runtime version number]/ | bin/assetcompiler/linux/x64/GMAssetCompiler.exe <br> bin/assetcompiler/linux/x64/GMAssetCompiler.dll <br> bin/igor/linux/x64/Igor.exe <br> bin/igor/linux/x64/Igor.dll <br> linux/runner.zip (just in case your AV provider really needs this one) |

If you are already having issues where your project compiles stop early in the build process, then ensure your antivirus client has not already removed any of these tools - for more info on how to do this, please see [Fixing Quarantine Issues In Antivirus Products](https://gamemaker.zendesk.com/hc/en-us/articles/13492174668573).

<br>

### Whitelisting Plugins/Prefabs and The GMRT Runtime Tools

Any plugins/prefabs downloaded via Package Manager, plus all the tools used for the GMRT runtime, will live inside the location already discussed higher up this page. This includes ProjectTool (for importing old-format packages or for downgrading projects edited in newer GameMaker versions so you can open them in older versions again) and the Windows IDE Updater.

Although an earlier section of this guide talked about ensuring access to GameMaker's folders, if you find trying to perform these sorts of tasks fails you may need to configure your antivirus/firewall for these applications individually.

It would be impossible for us to document every package you might have installed here, but in general you should review the subfolders inside your "gmpm" folder and determine any that you need to whitelist in your protection software whenever you run into a problem.

As a minimum, we'd recommend always allowing all executables inside these two folders:

| Plugin Name | Folder Path |
| ---| ------------|
| IDE Updater | \gmpm\GMTools\IDE-Updater-Windows |
| ProjectTool | \gmpm\GMTools\project-tool-win-x64 |

_Mac IDE and Ubuntu IDE users, the packages obviously have their own folder suffixes and this depends on the architecture of your machine, but you'll still find them in the GMTools folder, so they're easy to determine._

And if you're building using GMRT, then be aware you will likely need to allow multiple executables inside `\gmpm\GMRT\Release\bin`

<br>
<hr>

## Network / Internet Access

Installation is not complete until you have downloaded your GMS2 runtime files, and in order to do this you will also have to successfully log in to our accounts server to complete a licensing request. If you need to configure a firewall in order to achieve this, please read this section carefully.

If you can, we would recommend you simply allow access to *.gamemaker.io, *.yoyogames.com, *.opera-api.com, and api.mixpanel.com

Ports 80 and 443 are required to run GameMaker, so you should also ensure that these are open in any firewall.

If you have to specify all addresses individually you will always need to allow access to:

* https://accounts.yoyogames.com
* https://accounts.yoyogames.com/api/health-check  
* https://marketplace.yoyogames.com/api/health-check 
* oauth2.opera-api.com/*
* api.mixpanel.com/*
* https://www.yoyogames.com
* https://releases.gamemaker.io
* https://gamemaker.io/accounts
* https://marketplace.yoyogames.com if you want to download the demo/tutorial projects offered on the Start Page within GameMaker

GameMaker does also use a small handful of third-party websites in order to confirm if the machine has internet access. We would recommend that you allow at least one of these, as it helps GameMaker confirm if there is internet access but that our server is offline, and it will avoid unnecessary authentication attempts during these situations.

* https://www.google.com  Please note that Google then performs its own redirection to your "local" Google domain (e.g., here in the UK we are redirected from .com to .co.uk) and you will need to allow this also in order for Google to register as online for you.
* https://www.baidu.com (if you're in China)
* https://www.yandex.ru (if you're in Russia)

Depending on your chosen IDE(s) installed, you will also need to allow the relevant IDE update feed and the accompanying GMS2 runtime update feed:

| Install Type | IDE Feed | Runtime Feed |
| ---| ------------| ------------| 
| Monthly | https://gms.yoyogames.com/update-win.rss (Windows) <br> https://gms.yoyogames.com/update-mac.rss (macOS) | https://gms.yoyogames.com/Zeus-Runtime.rss |
| LTS | https://gms.yoyogames.com/update-win-LTS.rss (Windows) <br> https://gms.yoyogames.com/update-mac-LTS.rss (macOS) | https://gms.yoyogames.com/Zeus-Runtime-LTS.rss |
| Beta | https://gms.yoyogames.com/update-win-NuBeta.rss (Windows) <br> https://gms.yoyogames.com/update-mac-NuBeta.rss (macOS) <br> https://gms.yoyogames.com/update-linux-NuBeta.rss (Ubuntu) | https://gms.yoyogames.com/Zeus-Runtime-NuBeta.rss | 

<br>

### The Online Manual

You always need to allow the English manual, which can be found at [https://manual.gamemaker.io/monthly/en/#t=Content.htm](https://manual.gamemaker.io/monthly/en/#t=Content.htm)

There are a number of other languages which we translate the manual into - you can find these by opening the English manual and then toggling at the top of the page. If you want to use one of these as your preferred manual inside GameMaker, then of course you should add its URL to your exceptions also.

Also see the Micro Web Server section further down this guide for more details about the manual.

<br>

### Proxy server users

Please see [our FAQ for this](https://gamemaker.zendesk.com/hc/en-us/articles/115000334971), as your proxy settings may need to be configured before you will be able to authenticate successfully.

<br>

### Steam Client's Online/Offline Setting Affects Connectivity

Please note that if you're using the Steam version of GameMaker it will honour Steam's own settings for whether online activity is allowed or not. Whilst this is usually fine nowadays, offline mode can cause issues with licensing and with downloading files - especially if using older versions of GameMaker and/or not the current version of Steam itself.

If you have any issues please set your Steam client to be online, as in general our advice remains if Steam is set to offline mode then GameMaker will also be in offline mode.

<br>
<hr>

## The In-IDE Debugger

There is no separate module for the debugger - it's the GameMaker executable itself, but if you have to open specific ports for GameMaker, then be aware that for the debugger to connect to devices you will need to allow this also. Remember that you may need to apply the same firewall rule to the game application if it is installed on this machine also, otherwise you won't have two-way traffic.

The default Preference is configured to use TCP 6509, but if you want to change this before you configure your firewall, you can. Whichever port you set here will always be the first one the IDE attempts to use, but it will try the next three sequential ports if it can't connect (e.g. 6509 - 6513):

You'll know if this is your issue, because your Output Window will have something like the following text and the debugger won't connect:

`Start debug server`
`Creating Debugger server port:6509`
`Error: Can't listen to socket`
`cannot listen on selected port`
`Creating Debugger server port:6510`
`Error: Can't listen to socket`
`cannot listen on selected port`
`Creating Debugger server port:6511`
`Error: Can't listen to socket`
`cannot listen on selected port`
`Creating Debugger server port:6512`
`Error: Can't listen to socket`
`cannot listen on selected port`
`Creating Debugger server port:6513`
`Error: Can't listen to socket`
`cannot listen on selected port`
`[DbgServer]Failed`

<br>
<hr>

## The Micro Web Server

You may see a network access request by the micro web server application the first time you try to open the manual or build any project for HTML5 or GX.games - you must allow this otherwise your system will block the web server from working.

Similarly, if you are using a firewall you may see a warning on starting GameMaker that the webserver port you have set in Preferences is currently blocked - you must manually add a firewall rule to allow GameMaker to access the ports required, as GameMaker will not dynamically create these rules for you.

For HTML5 and GX.games, that should be all you need to do; however, if your network setup blocks any of this, then you can customise the settings for the webserver in your Preferences for the relevant platform. (Here, we show HTML5.)

<br>
<hr>

## The MQTT Server

GameMaker also runs a server in the background so you can deploy your GX.games projects automatically on any Android and iOS mobile devices you have connected to GameMaker. If the MQTT server is blocked, then you will not be able to detect Android/iOS phones to deploy GX.games builds onto at the end of your builds (which is entirely up to you).

This will likely cause a local network access firewall prompt the first time you start GameMaker.

If you have any network/firewall issues with trying to use this functionality, please see [our guide about this server](https://gamemaker.zendesk.com/hc/en-us/articles/7961446360221).

<br>
<hr>

## The Manual

There is an important distinction to make here before we begin:

* Online websites will always use the content for the _current_ Monthly/Beta/LTS release (depending on which URL you visited)
* Offline manuals will always be _the latest version available at the time you last chose to download a manual_

So bear this in mind if you want to use older or newer GameMaker releases, as in both cases you might not be viewing the manual that matches your older GameMaker version.

Be aware we will generally only publish an updated copy of the downloadable zips each time we do a major release, but on the odd occasion there is a major change required to the manual to correct wrong/missing information then we will of course do an interim release - at which point GameMaker will notify you a new manual is available for download.

<br>

### Offline Manual Port Setting

The offline manual is a .zip file and each page you open is loaded into your default web browser via the micro web server. The default port used for serving the offline manual is 51290, but this can be changed in `Preferences > General > Help`.

<br>
<hr>

## Changing Your Project Save Locations

If you change your default save location, we recommend using a folder on the main OS drive (likely the same disk GameMaker is installed on).

Be aware your choice of save location can impact on build times and can in some extreme cases cause saving issues, so we do NOT recommend any of the following:

| Location/Device | Why You Should Not Use |
| ---| ------------|
| Network Drives | The extra latency involved in this will impact build times (potentially substantially) and may also cause issues for the file watcher, as described in the next section of this FAQ |
| USB Drives | We do not recommend using detachable USB drives for build folders at all (even if they are high-speed devices) |
| OneDrive <br> Dropbox <br> Google Drive <br> iCloud <br> and similar | We strongly advise against using these external applications to host your project source, as they will lock your files in order to do their own job of syncing your files with the cloud.<br><br>This can often cause: builds to fail or have stale content, newly-created assets "disappearing" after you close GameMaker, changes made to your project being undone/removed stuff coming back, and in extreme circumstances can result in entire project corruption errors.<br><br>These are all beyond GameMaker's ability to fix, as it's an external program correctly editing the files as you asked it to do (in some cases when GameMaker isn't even open), so it's far safer to just not use these locations.<br><br>Be aware that in Windows 11 and 10, following various Windows Updates versions, OneDrive will ask you if you want it to manage parts of your user folder, and if you say yes your "My Documents" is placed inside your OneDrive folder and becomes cloud storage. GameMaker has already been changed to avoid saving files in "My Documents", but if your GM Preferences point to "My Documents" then we would recommend you move your projects to a different place and then you change GameMaker's Preferences to match wherever you chose. |

If you want a shared location to work together in a team, we would always suggest a proper online source control service like Github (other providers are also available, but we use GitHub ourselves within GameMaker for bug-reporting).

If for some reason you cannot use these free and reliable online hosting services, team members should always instead work on copies of the project locally on their machines, then Export and place only GameMaker's .yyz archive files in these shared/networked locations.

<br>
<hr>

## The File Watcher

GameMaker can monitor your project's save area on disk for external changes (such as you editing your sprites or sounds in an external editor of your choice). It does this via monitoring the timestamps on when your files were last edited.

This dialog looks like this (your paths will be different, so we have just pixelated ours):

<img width="752" height="684" alt="image" src="https://github.com/user-attachments/assets/bcb4c564-9835-4eb0-9613-3f5b37bd2c8b" />

If you see this dialog after editing your files outside GameMaker, then all is correct. You now have the option to Reload (pull in your external changes) or Save the version GameMaker has in memory (discard the change you made externally).

However, if you have not followed the recommendations and steps higher up in this guide yet, then you may see that dialog when you're not expecting to, because the timestamps on your files may be beyond the range the file watcher is set to tolerate before it thinks the file has been edited externally.

If you have that problem, we would recommend you follow all of the above sections of this guide first, so any AV client is configured properly and you're saving your files in a suitable location, and if that still fails to fix it, then you should try relaxing the timings for the file watcher so it scans the folders less frequently.

Do this by typing **larger** values in the Preferences field shown below:

<img width="804" height="220" alt="image" src="https://github.com/user-attachments/assets/62dfcb39-7687-4f03-90c7-cb9a4d780c47" />

If you find that doing this still isn't resolving the issue, or you don't want the ability to edit your files outside GameMaker anyway, then you can turn the file watcher off by simply unticking the checkbox and restarting GameMaker.

<br>
<hr>

## Running System Scans Or Backups Whilst Using GameMaker

If you perform a drive backup (such as Time Machine on a Mac), a drive encryption option, a full-system antivirus scan, or any other drive-access intensive processes which will affect the location where your files are being stored, then these may cause your builds to fail or even for the file watcher to lock GameMaker while it waits for files to become available.

We would of course suggest you pause these jobs before you start to work in GameMaker, or reschedule them to start another time, as there is no way GameMaker can run as fast as normal if your entire system is running slow at that time.

<br>