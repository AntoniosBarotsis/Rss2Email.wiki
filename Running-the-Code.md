After having gained your Sendgrid API key, you are now ready to run the code.

## Creating the `.env` File

Copy the contents of [`.env.example`](https://github.com/AntoniosBarotsis/Rss2Email/blob/master/.env.example) into a new `.env` file.

- `SENDGRID_API_KEY` is unsurprisingly meant for your API key
- `EMAIL_ADDRESS` is for your sender and receiver email address specified in your SendGrid account
- `DAYS` is an optional parameter (defaults to `7`) that tells the code how many days before the time of execution it should look for blog posts.

Right now, emails are sent to and from the same account as that works fine for me, if you have a separate email that you want to use then let me know by creating an [issue](https://github.com/AntoniosBarotsis/Rss2Email/issues/new/choose) and I'll implement that!

## Adding RSS Feeds

Create a file `feeds.txt` and place some links inside of it like so:

```txt
https://antoniosbarotsis.github.io/index.xml
https://blog.rust-lang.org/feed.xml
https://blog.rust-lang.org/inside-rust/feed.xml
https://github.blog/feed
```

### Tips for Finding RSS Feeds

Not all blogs tell you where their RSS feed is stored but I found that almost all of them have one.
In the blogs that I tried this with, the XML file was usually in one of the following locations:

- `./index.xml`
- `./rss`
- `./feed`
- `./feed.xml`

If these don't work, try using *Inspect Element* in your browser and look for `rss`

Example: 

```html
<link 
  rel="alternate" 
  type="application/rss+xml" 
  title="The GitHub Blog » Feed" 
  href="https://github.blog/feed/"
>
```

## Actually Running the Code

Running `cargo run` will run the code in Debug mode in which case no emails are sent. Instead, the HTML you would receive in your email is printed in the console. Feel free to place that in an HTML file or in a website like [this](https://html.onlineviewer.net/) to see what it would look like.

If you instead run it in release mode `cargo run -r`, the email will also be sent.