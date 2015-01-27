I've included a number of useful scripts as examples. I'm actually using most of these scripts -- my email would be unusable without them.

I'm most comfortable using Groovy so that is what the examples are written in. I would love it if someone did translations of these scripts into other languages.

This page is a general description of what the scripts do. Click on the links to dive into an explanation of the code.

## List

This is a good script to start with because it is so simple. It just logs what is in your inbox.

[List](https://github.com/OdysseusLevy/emailscript/blob/master/examples/list.groovy)

[List-Verbose](https://github.com/OdysseusLevy/emailscript/blob/master/examples/list-verbose.groovy)

## Whitelist
 
This simple script lets you add all of your Google Contacts to your whitelist. It requires that you have a config file that looks something like:

    !GoogleContacts
    account: <myaccount>@gmail.com
    password: <mypassword>                                                                                                                                                                                                  
    nickname: GoogleContacts

[Code](https://github.com/OdysseusLevy/emailscript/blob/master/examples/whitelistContacts.groovy)

## Counting 

I wrote Emailscript because I had an email problem. I had thousands of emails in my Inbox and it was getting harder and harder to actually see what was important.

The very first question to get answered was who is clogging up my inbox?

If you run

    java -jar emailscript.jar counts.groovy

You will get an email report that shows you the top 200 email senders. This script simply counts up how many emails you have in your inbox, so it is pretty safe. Try it. Once you've run it, check your inbox to see the result.

[Code](https://github.com/OdysseusLevy/emailscript/blob/master/examples/counts.groovy)

## Daily cleanup

You run this script daily, hence the name. This script cleans out your inbox and folders.Some emails are treated like notifications. That is, you only see, say, the most recent 2 notifications from any one sender (eg. your bank, or Amazon) all the older ones get moved to a "Notifications" folder. If any emails in the notifications folder are over, say, 3 months old they get deleted. This is all configured in the MailRules bean.

Here is how the script works:

* Uses a config file called "MailRules"
* Uses the MailRules bean to categorize emails. This is primarily done using the sender email, but you can also use the subject.
* Runs through the various folders looking for emails that have been manually moved to that folder, and then recatogerizes them
* If there is a time limit for a folder, deletes any mails older than that time limit
* Runs through the inbox looking for emails that need to be moved.

This script actually moves things around so, I recommend you use the -dryrun flag when trying it out. This flag means that moves and deletes are only logged -- no emails will actually get moved or deleted.

Your can run it like this

    java -jar emailscript.jar -dryrun daily.groovy

[Code](https://github.com/OdysseusLevy/emailscript/blob/master/examples/daily.groovy)

## Continously scan

This script runs continously. It scans three folders: Inbox, Sent, Junk (or whatever your Spam folder is). Any mail that is sent instantly causes all recipients to get whitelisted. Any mail that is manually moved into the Junk folder is instantly blacklisted. 

Any emails that show up in the Inbox that are blacklisted instantly get moved to Junk. If you have MailRules.hardcore == true, then any mails that are not explicitly whitelisted are sent to either Junk or Bulk depending on whether or not they have verified headers.

This is the script I personally use the most. Again, I recommend using the -dryrun flag first.

    java -jar emailscript.jar -dryrun scan.groovy

[Code](https://github.com/OdysseusLevy/emailscript/blob/master/examples/scan.groovy)