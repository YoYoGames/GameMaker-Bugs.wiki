You are able to report bugs for GameMaker, the manual, official templates/tutorials, prefabs and extensions, plus crashes. Reports can be sent via the IDE or here on this website and then are shown publicly (we recommend using the IDE in most cases, as it guarantees any attached files are private). 

Existing bug reports are shown to all users, reducing duplicate reports and allowing us to quickly advise everyone if there are workarounds for urgent issues. This more open communication enables us to much more quickly fix issues and also get quicker confirmation on what a problem is and when we have fixed it.

Which should all mean better releases and fewer bugs for you, our much-appreciated users.

Thanks!

<br>

**Even if you're chatting directly to a staff member via any form of social media/GMC/Discord you _still_ need to send a _full_ bug report which contains all the information in the report (don't link to any external discussion) and attach your sample project to the issue!**

<br>
<hr>
<br>

# Finding Existing Bug Reports

<br>

## Where can I see the existing bugs?

Public bugs live in the same place you're reading this wiki. Note that not all bugs are public, but if they are, then they live here.

To see the actual bug reports, click the Issues tab near the top.

<img width="451" height="135" alt="image" src="https://github.com/user-attachments/assets/e27b94e4-33d6-4b01-bcf3-8e21e9741ab2" />

This will take you to a page with up to 3 of the pinned "current headline issues" at the top:

<img width="1575" height="151" alt="image" src="https://github.com/user-attachments/assets/93a37df1-c30c-4ba9-9a4c-8d5de7c48fcc" />

And then all the other public bug reports appear lower down the page:

<img width="1582" height="145" alt="image" src="https://github.com/user-attachments/assets/4bb5bc0d-21e4-407a-8ea8-d3828a94312f" />

The two headings in the green boxes in that image above are buttons and so you can click them to toggle between the list of Open and Closed issues.

* Open = yet to be fixed
* Closed = a developer thinks they have fixed this now, but note that YOU may not have access to this fix yet, so do see the details in the report!

<br>

## How can I check if my problem has already been reported?

Always search for existing reports by typing suitable keywords which relate to your problem into the search bar at the top of the issues page.

You can see that some default text is already typed in for you to say what type of report you're looking for and that it should be open (unfixed) - you usually want to leave this alone and just type your bit on the end.

For example, here we type in the words "Sprite Editor" and press the Enter key, and then we get a filtered list of matches:

<img width="991" height="711" alt="image" src="https://github.com/user-attachments/assets/c8464c5f-3161-44e8-8c4f-aef4277978a3" />

<br>

## What should I do if my problem has already been reported?

If someone else has already reported your problem, do NOT report your own copy. Instead, just open their report and leave a thumbs up to say you have the same issue.

If you think their report is missing valuable information or lacks a sample project that you can provide, then please leave a comment on their existing report with your info - this is always appreciated!

_If you feel an existing issue is a duplicate of another issue (that may or may not have been resolved already), you can submit a comment under that duplicate issue starting with /duplicate and this will flag it for internal review by the GameMaker team. Thanks._

<br>

## Can I add additional files onto an existing report?

Yes, absolutely! Inside GameMaker, use the "Upload a Bug/Ticket Sample" Help menu entry and send us your files that way. Then simply paste the download link this tool gives you as a new comment on the existing report.

_You are also able to just add a new comment on the existing report and then drag a .zip containing your additional files onto your comment box before you submit it, but we don't really recommend this route. Files sent via this method ARE downloadable by other users, so ensure you only send small sample projects - and obviously we do not advise sending us logs or other sensitive information this way!_

**Do not create a redundant/duplicate report just to send us files - there is no need.**

<br>
<hr>
<br>

# Recommended Troubleshooting Before You Report A Bug 

<br>

## Update First!

Always make sure that you have updated and confirmed that the latest version of GameMaker still has the problem, as we can't do anything with bug reports for old releases. (Updating your GameMaker install is the first thing our support teams will ask you to do if you do send us an issue referring to an old release.)

**LTS users: this means you should install the current Monthly/Beta and check that first - your LTS legitimately may be well behind the other releases!**

<br>

## Review your log files and external tools before sending any reports

Always check your ui.log for GameMaker in case it tells you roughly what the error is and allows you to confirm whether the problem is not actually a bug (or get more information whether something _is_ a bug or not).

You can find the command to open the log on the Help menu inside GameMaker.

<br>

## Problems with internet access or with files not being allowed to be read/found?

See our guide on how to fix permissions issues. Antivirus clients/firewalls/proxy servers/OS account permissions can all deliberately block GameMaker from starting up, downloading your runtimes, and make projects fail to build because files cannot be accessed. Similarly, if the error commands mention that OneDrive has caused a problem because you chose to install GameMaker inside your OneDrive folder, you can fix this yourself by uninstalling and reinstalling to a safe location.

**You do not need to report any issues like this to us, as it's just your other software doing its job and we cannot override that.**

<br>

## Builds are failing to start or error during compilation?

External tools must also match what your version of GameMaker actually requires otherwise your builds will often fail. Check **the whole** of your Output window inside GameMaker (not just the final few lines that said there was an error!) for what/where the error is and then see the Required SDKs guide specific to your installed version of GameMaker.

**If your issue was fixed by changing your console SDKs, Android Studio, Xcode, Spine, etc., install to match what our guide says, then you do not need to send us a report that you had a machine-setup problem.**

<br>
<hr>
<br>

# Why Do You Ask Me To Send A Sample Project?

We do get a lot of bug reports, so stopping to create a project for the non-obvious ones reduces our time to actually fix other bugs also.

If you always send us a project that you know causes the problem you're reporting, then we can test it in our source builds right away and see if the issue has already been fixed (and so that's why we're not getting the problem ourselves right now) or to immediately repeat your issue. We ask for a small sample, rather than your full game, as we only need the bits required to recreate the problem and a small sample is much quicker to learn than "all of your code" - just like you, we very rarely want you to have to send us your full, real game projects.

While, yes, we _could_ follow the steps to attempt to always recreate these reports from scratch, we would then need to:

* install the exact IDE/runtime versions you used (plus any extensions or marketplace assets, etc.)
* create a project and see if we can make it trigger the issue that was reported - which might of course involve guesswork and therefore may not actually be the problem reported
* confirm the problem still exists in the current versions of GameMaker - and in many cases the issue is fixed already for another bug report, so this is very often an unproductive task
* go back-and-forth with you on the issue if we have any questions to do with how you originally did the above steps

...and only _then_ can we start work on fixing anything.

It should be noted that our QA team do actually frequently do all of the above in a large number of cases where the repro steps are straightforward - however, guesswork and complex issues in bug reports do not mix.

And, no offense, but if your problem is a coding mistake or some other problem with the project content itself, rather than a bug for us to fix, then we're probably unlikely to accidentally recreate your problem anyway, and so we might get into a situation where you keep telling us your bug still exists each GameMaker release, when it was never a bug in the first place.

So you can hopefully now see it's much faster, safer, and far more reliable for everyone if you just send us the project that you already know shows the problem.

<br>

## Who can access my files?

If you reported your bug via the IDE all files are always private. The download links which get added into your bug report are usable only by select members of development staff who actively work on GameMaker - no-one else is ever able to access your files.

If you used the web form, then it's up to you how publicly you shared them.

* If you used our _Upload a Bug/Ticket Sample_ tool and you just pasted the URL GameMaker gave you into your issue. then all of your files are private and safe - **this is the correct route!**
* If you are hosting the file on some other service elsewhere (E.g., Dropbox/Google Drive/OneDrive) and have just put a link on the report, then the permissions are however you set them on the external site - make sure these permissions allow us to download the file!
* **Simply dragging a file onto the GitHub website will make it entirely public**, so please only do this with screenshots and dedicated small sample projects you made to show the bug.

<br>
<hr>
<br>

# More About Our Processes / Privacy

<br>

## Why do you collect this info?

Well, rather than requiring you to create a Helpdesk ticket and us have a back-and-forth asking you to attach files, etc., as we did in the past, this GitHub-based system makes things far quicker and easier for everyone, as now it's simplified to only one quick dialog for you and yet we know all the info we require should get reliably sent that first time.

We also now publicly show the majority of issues and add comments about the progress of these issues onto the reports - which saves us a tremendous amount of time each day responding to lots of tickets about the same problems with identical responses.

This also allows users to help identify the causes for obscure issues or to join in discussions on how a problem might be fixed - resulting in a better outcome for everyone.

<br>

## What will you actually do with my report?

Each morning we triage all the new reports from the day before to determine if each one is an issue we need to investigate further or if we already know the answer and so can close the report sooner. If you have not provided all the info the form requested, we will leave a comment saying so - note that in most cases nothing further will be done with the report until you have supplied the requested information.

Assuming the information is all added properly, the triage team will typically assign the issue to one of the core tech team who is responsible for the GameMaker functionality area mentioned in your report.

At the same time, the issue may be allocated to an upcoming Milestone (a GameMaker release), otherwise it will be sent to the Backlog for further investigation at an unspecified date later on.

When it comes time for them to work on your issue, the core tech team will then investigate the problem by using your sample project to try recreating the issue for themselves. If you supplied logs with a crash/error message, then they may also use this to give them an advantage in knowing where to look in the code. _Please note issues may not get detailed updates before/while they're being worked on._

Once the team member has confirmed the issue, they will make an attempted fix and likely use your sample again in order to confirm all now works well for them. At this point, their fix goes into GameMaker and they close the report and leave a comment saying what was changed. **This does not mean your GameMaker install suddenly gets the fix - you will need to wait until the next release and then update your install!**

Next up, someone in the docs team will review the change which the developer made and will determine if they need to update the manual to match the new/changed behaviour. They may potentially use your sample also in order to confirm they are wording things correctly and that they have understood the change properly.

And finally someone in our QA team will verify the changes made to GameMaker and to the manual which came from your bug are actually correct. They will run your sample to confirm the fix works (and probably check it on more platforms also) and extend your project as they see fit in order to confirm the change didn't accidentally break something unexpected.

Each person mentioned above would typically download a copy of your .zip package for the time period in which they actively work on the problem, but then delete it immediately afterwards.

On the odd occasion in which we claim something is fixed and you find that it is not fixed in the Monthly release it is supposed to have gone into, you are also able to add a comment asking that we reopen the issue and giving us updated info at the same time. **Please do not comment before you know you have a GameMaker release in which we have actually said the bug is fixed!**

<br>
<hr>
<br>

# Why should I link my GameMaker account to a GitHub account?

This allows the bug-reporter tool inside GameMaker to be able to link your report to your account, meaning you can very easily get notifications and monitor the progress of your public bugs and feature requests later on. (There is no ability to link anonymous reports to your account after they are sent.)

If you do not do this, your reports from the IDE will be anonymous and sent by the bot, like so:

<img width="497" height="112" alt="image" src="https://github.com/user-attachments/assets/a2ba49ea-1521-45e0-ab2d-3c61506131cc" />

If you want your own account to be used instead, you link your account on [your GameMaker accounts panel](https://gamemaker.io/account) by clicking the "Authorise" button shown below and then signing-into your GitHub account:

<img width="707" height="408" alt="image" src="https://github.com/user-attachments/assets/5d2a0ba7-63e4-474f-a04f-cb368e1aa7a0" />

Once your accounts are linked, future reports you send will have your GitHub name and avatar on them, but also you will be able to find them easily on your GitHub menubar:

<img width="122" height="150" alt="image" src="https://github.com/user-attachments/assets/5f728e96-9126-4e32-8bc6-1dcb6d033f31" /> **->** 
<img width="201" height="196" alt="image" src="https://github.com/user-attachments/assets/be027482-520d-44dd-b4fb-298d6e53695c" /> **->** 
<img width="249" height="313" alt="image" src="https://github.com/user-attachments/assets/f6ab32aa-b8bc-4cbf-a677-899a97b402e9" />

This will then show you all of the reports you created, whether those have had recent updates, plus any reports where mentioned you, and you can toggle between the Open and Closed lists via the search filter in the main panel. (You're unlikely to ever have any in the Assigned list.)

**Note that if for some reason you change the visibility of your GitHub account at any time, you may need to repeat this linking in order to ensure future bug reports still get associated to your account. GitHub will also periodically revoke the link and require you to re-link.**

Similarly, temporary licensing issues inside GameMaker can mean that your reports are suddenly sent anonymously (especially in versions before 2024.13). Simply signing-out and then in again inside GameMaker will **usually** fix this, but if it doesn't then it's worth also checking the authorisation is still working.

<br>

### Enterprise Subscribers

If you're an Enterprise subscriber, then you will also have the second "Enterprise" button shown above. You need to click **both** buttons and follow through the process twice before you will be able to report console bugs or issues to your private repo.

After going through the link process twice, you will also need to then open on your GitHub user profile and accept any pending invites to our GameMaker teams - if you do not, the IDE bug reporter will advise you that you're missing a step.

<br>