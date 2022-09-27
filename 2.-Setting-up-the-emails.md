# Setting up the emails

As of writing this, the only supported method of sending emails is via [SendGrid](https://app.sendgrid.com). They feature a free plan which allows you to send "100 emails/day forever".

While this does work for me, if you would like a different way of sending emails, do let me know through an [issue](https://github.com/AntoniosBarotsis/Rss2Email/issues/new/choose).

## What Do I Need?

First, you need to [create a SendGrid account](https://signup.sendgrid.com/). This might take some time. I exchanged a few emails with SendGrid's customer support for two or three days before getting access to my account. You will most likely be asked some basic questions about some personal information and the purpose of your SendGrid account.

You will need to add an email account, I chose the [Single Sender Verification](https://app.sendgrid.com/settings/sender_auth/senders/new) option and inputted my Gmail as both the `from` and `to` address. This step here might cause some problems as the emails sent are considered spam by Gmail so make sure to check your spam folder and click `Mark as not spam` to avoid issues. If you are using a more security-oriented email provider such as [Proton Mail](https://proton.me/) you might not even see them in your spam folder (at least I did not) in which case I am not sure how to help with that. If you have any ideas please do let me know!

After that is done you want to head to the [API keys page](https://app.sendgrid.com/settings/api_keys) and generate an API key.
