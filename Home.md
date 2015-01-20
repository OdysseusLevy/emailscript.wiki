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
    user: odysseus@gmail.com
    password: <Odysseus's password>
    smtpHost: smtp.gmail.com

