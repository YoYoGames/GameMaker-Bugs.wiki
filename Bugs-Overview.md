There is a dedicated bug-reporting system on the Help menu inside GameMaker

This allows you to tell us what was happening at the time of the bug, then automatically collects all your log files and will also attach a copy of your currently-open project if you allow it. More on how to use the tool can be further down this page.

Public bug reports are shown to all users, reducing duplicates and allowing us to advise if there are workarounds for urgent issues. This more open communication enables us to much more quickly fix issues and also get quicker confirmation on what a problem is and when we have fixed it.

Which should all mean better releases and fewer bugs for you, our much-appreciated users.

Thanks!


**Even if you're chatting directly to a staff member via any form of social media/GMC/Discord you _still_ need to send a _full_ bug report which contains all the information in the report (don't link to any external discussion) and attach your sample project to the issue!**



# Finding Existing Bug Reports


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


## How can I check if my problem has already been reported?

Always search for existing reports by typing suitable keywords which relate to your problem into the search bar at the top of the issues page.

You can see that some default text is already typed in for you to say what type of report you're looking for and that it should be open (unfixed) - you usually want to leave this alone and just type your bit on the end.

For example, here we type in the words "Sprite Editor" and press the Enter key, and then we get a filtered list of matches:

<img width="991" height="711" alt="image" src="https://github.com/user-attachments/assets/c8464c5f-3161-44e8-8c4f-aef4277978a3" />


## What should I do if my problem has already been reported?

If someone else has already reported your problem, do NOT report your own copy. Instead, just open their report and leave a thumbs up to say you have the same issue.

If you think their report is missing valuable information or lacks a sample project that you can provide, then please leave a comment on their existing report with your info - this is always appreciated!

_If you feel an existing issue is a duplicate of another issue (that may or may not have been resolved already), you can submit a comment under that duplicate issue starting with /duplicate and this will flag it for internal review by the GameMaker team. Thanks._


## Can I add additional files onto an existing report?

Do not create a redundant report just to send us files - there is no need.

Inside GameMaker, use the "Upload a Bug/Ticket Sample" Help menu entry and send us your files that way. Then simply paste the download link this tool gives you as a new comment on the existing report.

_You are also able to just add a new comment on the existing report and then drag a .zip containing your additional files onto your comment box before you submit it, but we don't really recommend this route. Files sent via this method ARE downloadable by other users, so ensure you only send small sample projects - and obviously we do not advise sending us logs or other sensitive information this way!_


# Troubleshooting Problems

## Update First!

Always make sure that you have updated and confirmed that the latest version of GameMaker still has the problem, as we can't do anything with bug reports for old releases. (Updating your GameMaker install is the first thing our support teams will ask you to do if you do send us an issue referring to an old release.)

**LTS users: this means you should install the current Monthly/Beta and check that first - your LTS legitimately may be well behind the other releases!**


## Review your log files and external tools before sending any reports

Always check your ui.log for GameMaker in case it tells you roughly what the error is and allows you to confirm whether the problem is not actually a bug (or get more information whether something _is_ a bug or not).

You can find the command to open the log on the Help menu inside GameMaker.

## Problems with internet access or with files not being allowed to be read/found?

See our guide on how to fix permissions issues. Antivirus clients/firewalls/proxy servers/OS account permissions can all deliberately block GameMaker from starting up, downloading your runtimes, and make projects fail to build because files cannot be accessed. Similarly, if the error commands mention that OneDrive has caused a problem because you chose to install GameMaker inside your OneDrive folder, you can fix this yourself by uninstalling and reinstalling to a safe location.

**You do not need to report any issues like this to us, as it's just your other software doing its job and we cannot override that.**

## Builds are failing to start or error during compilation?

External tools must also match what your version of GameMaker actually requires otherwise your builds will often fail. Check **the whole** of your Output window inside GameMaker (not just the final few lines that said there was an error!) for what/where the error is and then see our Required SDKs guide.

**If your issue was fixed by changing your console SDKs, Android Studio, Xcode, Spine, etc., install to match what our guide says, then you do not need to send us a report that you had a machine-setup problem.**
