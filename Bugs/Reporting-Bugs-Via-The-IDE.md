The Help menu inside GameMaker contains a tool you can use to quickly and easily send us bug reports for a variety of different categories:

<img width="280" height="185" alt="image" src="https://github.com/user-attachments/assets/9c35c15f-e24f-4f16-bfeb-9fb126e06778" />

Plus, using the `Upload a Bug/Ticket Sample` tool you can privately upload files you can then attach to existing bug reports.

<br>

> [!IMPORTANT]
> Do NOT use the bug-reporter to report any sign-in problems, missing platforms, or purchasing enquiries, anything relating to our helpdesk documentation, or anything on our various websites. For all of these, contact our Customer Service team via the the "Contact Us" option shown in the image above.
>
> Also, staff will not respond to emails, tickets, social media DMs, etc., asking for personalised progress reports on issues - if you need to check the progress of an issue, please open it in your browser.

<br>
<hr>

## How do I use the "Report A GameMaker Bug" tool?

Clicking the `Help` menu command will open a new dialog:

<img width="428" height="688" alt="image" src="https://github.com/user-attachments/assets/37dd1abd-320c-48ae-89fd-6abc67e92f13" />

At the top are links (in yellow) to our various websites - they're very useful!

Fill in each field with all pertinent information you can provide. Missing information means there will often be a delay fixing the issue while we request what's missing.

A number of fields must be filled-in before the `Submit` button will become active. Also, there is a 20-character minimum on the tile and 30-character minimum on the description in order to encourage users to add some information into their reports, so please always think about _helpful_ ways of describing your issues.

> [!CAUTION]
> Please do not swear or use any other forms of undesirable language and do not give any personal contact information in your report, as your bug report will be public-facing. (Abusive language may cause your report to be simply closed/deleted.)

ALL files sent via this form are always attached privately, so always strongly consider sending a small sample project, please. For why, see [Why-Send-Sample-Projects](https://github.com/YoYoGames/GameMaker-Bugs/wiki/Why-Send-Sample-Projects).

If you click `Submit`:

* GameMaker gathers the info we require, zips it up, and sends it to us. This process typically takes less than a minute (depends on your internet connection speed and the size of any files you chose to attach).
* After a short delay, you will see a confirmation that we received your bug report successfully.
* The clickable link on that dialog will open your web browser and show your new report, and of course you can then bookmark the page if you wish.

If you click `Cancel` the dialog is closed. That's all.

<br>

### Enterprise Users Can Choose Private Or Public

Be aware that if you're an Enterprise subscriber then you will also see the `Issue Visibility` dropdown shown on the screenshot slightly higher up this page. (If you're not, you won't...)

Enterprise users have this dropdown so they can choose whether the issue should go into a public repo (which includes any of the restricted console ones you have access to) or into a private repo that is accessible only by you and GameMaker staff.

If the issue is a general IDE/in-game bug and not specifically to do with NDAs/sensitive stuff inside your project, always leave the visibility as public, as then your issue can go in the release notes, etc., as normal. (Again, all of your attached files will be private anyway.)

When submitting as "Private" for the first time your private repo mentioned above will be created automatically.

> [!TIP]
> If you try to send a private issue and get an error about needing to authenticate your account, this is not a bug. See [the Enterprise Users section of how to link your GM and GitHub accounts](https://github.com/YoYoGames/GameMaker-Bugs/wiki/Bugs-Overview#enterprise-subscribers)

<br>

### Do I need to be online all the time because of this new bugs system?

No. Obviously, GameMaker will need to be online in order to successfully send us your bug report (or to upload a sample project) and your machine as a whole will need to be online in order to open a bug issue link in your browser, but that's it.

If you try submitting a bug report when you are offline, GameMaker will realise the upload failed, tell you it couldn't send the report because you are offline, and will keep your bug report information handy so you can try again once you have restored your connection. Note that only the most-recent failed submission is remembered (so you can't write a second bug while offline).

<br>
<hr>

## How To Report GameMaker Auto-Detected Crashes

<br> 

### Why does GameMaker say it detected a crash?

There must have been some problem during your _previous_ run of GameMaker (not the one that's asking you to send the report now) and so GameMaker wrote out an error and saved all of its memory at that time into a "dump file". GameMaker now wants you to send that memory file to us for analysis, so that we can prevent this crash from happening again in future GameMaker releases.

<br> 

### What information should I provide about what happened at the time of the crash?

Please, please do try to recall what you were doing at the time of the crash and supply sensible, _useful_ information in your report, rather than simply  saying "Crashed" or "IDK?!" (actual examples of bug titles).

Beyond that, use the information given above as to how to fill in the form. You will not be able to change the Category.

Reproduction steps are ideal if you know them, but obviously we understand if there was a time delay and so you no longer recall the details. _Please don't guess whenever you don't actually remember, as you might send us looking in the wrong places._

We would also strongly recommend you attach the source file(s) you were importing/editing at the time of the crash, plus a .zip of the project, as we may need your original files in order to recreate the issue.

<br>
<hr>

## What actually gets sent in a bug report?

A zip file, containing the following files:

| File/Folder | What It Contains |
| ------------------------------- | -------------------- |
| ui.log | GameMaker's own log file |
| licence.plist | Your current licensing file |
| um.json | Your current user manager file |
| local_settings.json (potentially) | Your current user Preferences file so we can (e.g.) determine if the problem is caused by  custom values for DPI, invalid SDK settings, theme values, or problems with the audio hardware you're using for sound output. Note that if you have not edited your Preferences, this file will not exist. |
| bugreport.json | The text you typed and the checkbox values you selected on the bug-reporter form |
| Any additional files you attached to the bug-reporting form | Any screenshots, sprites, sound files, etc., that you chose to send us |
| meta.json | * CPU and GPU model name <br> * GameMaker account username and which GameMaker modules you own <br> * Which version numbers of GameMaker you found the problem in <br> * A quick/explicit clarification whether it was Beta/Monthly/LTS you were using at the time (even though we could tell this from the version numbers) |
| output.txt (potentially) | If you had an Output Window log at the time you filed the bug, then the whole of this will be added also so we can (e.g.) determine the reason why a build failed or see what logging a game did before it gave an error |
| Project .yyz file (optionally) | If you said yes to including your current project as a sample, then it will be added as a compressed GameMaker .yyz archive file |
| ProjectLayout folder (optionally) | If you said yes to including your current project as a sample, then the layout files for this project will be sent also in case the issue relates to displaying the project inside the IDE or your debugger settings |
| ProjectTool log (potentially)	| If you had a ProjectTool log at the time you filed the bug, then the whole of this will be added also so we can (e.g.) determine the reason why a project or package failed to load or convert between project versions |
| GmlServer log (potentially) | If you have Code Editor 2 enabled and you have previously loaded at least one project, then this file will have been created. The whole file will be included so that we can see if the LanguageServer application was blocked by permissions on your machine, or whether it contains any errors which explain why CE2 is not colouring your code properly or isn't showing syntax errors, etc. |
| .dmp crash log file (potentially) | If this is an IDE Crash report which GameMaker asked you to send to us, then there will be a file containing GameMaker's memory at the time of the crash so we can analyse this |

If you would like to open this .zip file and confirm exactly what is going to be be sent on your machine for a given report, simply create your report as normal, but disconnect your internet momentarily before you click the Submit button. You will then see the dialog saying we will try to send the report when you're back online. Look in your Output Window and it will tell you the path where the .zip file was created. Find that path in Explorer/Finder/etc. and you can then view the contents of the archive using your chosen zip manager tool.

It will look a lot like this:

<img width="655" height="351" alt="image" src="https://github.com/user-attachments/assets/a5586bdf-784e-4205-8ec5-7389e5e22e4c" />

Assuming you're happy, turn your internet back on and wait a few minutes so GameMaker detects you're back online, then click the `Submit` button on the bug-reporting form again and the zip should be sent to us as per normal.

<br>