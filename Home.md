# Getting Started

First make sure you have java 1.8 installed. Run the following to check the version:

    java -version

If you don't have java installed or if the version is less than 1.8 than please [Install Java](https://java.com/en/download/)

Next, download the zip file
[Go here](https://github.com/OdysseusLevy/emailscript/releases) to get the latest emailscript.zip

Unzip the zip file and cd into the emailscript folder.

Edit the config/MyEmail.yml file:

    !EmailAccount
    nickname: MyEmail
    imapHost: <ImapHost>
    user: <User@MyDomain>
    password: <Password>
    smtpHost: <SmtpHost>

For example, if you have a gmail email account the settings would look something like:

    !EmailAccount
    nickname: MyEmail
    imapHost: imap.gmail.com
    user: your-account@gmail.com
    password: Your password
    smtpHost: smtp.gmail.com

# Running scripts

Your are now ready to run a script. Make sure you are in the emailscript folder and then run the command:

    java -jar emailscript.jar list.groovy  

You should see a listing of the ten most recent emails in your inbox. Something like:

    11:18:23.831 INFO  o.emailscript.helpers.ScriptHelper$ - Executing list.groovy with engine groovy
    11:18:26.786 INFO  org.emailscript.mail.MailUtils$ - fetching 10 email(s) from Inbox
    11:18:27.004 INFO  org.emailscript.mail.MailUtils$ - finishing fetch for Inbox
    weeks ago: 0 days ago: 0 from: Spam Report<noreply@1and1.com> subject: Subject: Daily report mailbox   odysseus@cosmosgame.org folder Spam
    weeks ago: 0 days ago: 0 from: DailyGood.org<clubs@charityfocus.org> subject: Firsts Are The Antidote To Stuck
    weeks ago: 0 days ago: 0 from: Meetup<info@meetup.com> subject: New Meetup Group:  Lafayette Single Moms Support Network
    weeks ago: 0 days ago: 0 from: Susan Fuller susanrfuller@gmail.com [phch-main]<phch-main-noreply@yahoogroups.com> subject: [phch-main] Fwd: Your phone co can block the robocalls!
    weeks ago: 0 days ago: 0 from: Facebook<notification+otoy4a_c@facebookmail.com> subject: Katharina Woodworth updated her status: "My beloved daughter Quena, whom I was..."
    weeks ago: 0 days ago: 0 from: SHARON E ENRIGHT<senright1@mac.com> subject: tomorrow night's meal
    weeks ago: 0 days ago: 0 from: American Express<AmericanExpress@welcome.aexp.com> subject: We processed your    payment.
    weeks ago: 0 days ago: 0 from: Darren Hedges<Darren.Hedges@MadisonMarquette.com> subject: RE: D'oh!
    weeks ago: 0 days ago: 0 from: Patricia McBroom patricia@phch.org [phch-main]<phch-main-noreply@yahoogroups.com> subject: Re: [phch-main] March Wednesday against "Citizens United
    weeks ago: 0 days ago: 0 from: Barbara Lynch<dancerbarb@phch.org> subject: PHCH Calendar
    11:18:27.094 INFO  org.emailscript.Emailscript$ - finished processing; result: null
    11:18:27.122 INFO  org.emailscript.mail.MailUtils$ - closing connections

Congratulations! You have run your first script. 

Let's take a look at the actual script:

    def emails = MyEmail.getEmails(10)                                                                                                                                                   
    for(email in emails){
    println("weeks ago: ${email.weeksAgo} days ago: ${email.daysAgo} from: ${email.from} subject: {email.subject}")
    }

Now try changing it to print out more emails, or emails from a different folder.

