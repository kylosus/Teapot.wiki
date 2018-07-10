### Requirements
- `git` https://git-scm.com/
- `npm` https://www.npmjs.com/get-npm
- `node` https://nodejs.org/en/
- `GitHub account` (optional) https://github.com/join
- `Heroku` (optional)
  - [Heroku account](https://signup.heroku.com/)
  - [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#download-and-install)

***
1. If you are familiar with GitHub, clone the repo, and skip to step 5
2. Either fork this repository (requires a GitHub account), or clone right away
3. Go to an empty directory and launch the terminal line there. Alternatively, run `cd directoryPath` on terminal (also known as the command prompt on Windows)
4. Run `git clone git@github.com:jokersus/Teapot.git`, and wait for it to finish
    * If you cloned a .zip package, extract it
5. Run `npm install`. This will get the dependencies needed to run the bot.
6. Go to your newly created cloned directory, and find `config.json`
7. Open it with any text editor, you should see something like this

![](https://files.catbox.moe/c8e311.png)

8. Enter your bot token,  and the ID of the account you want to get notified on. Your config.json file should now look like this. Read [this](https://support.discordapp.com/hc/en-us/articles/228383668-Intro-to-Webhooks), if you don't know how to create a webhook.

![](https://files.catbox.moe/yztr5d.png)

9. Save the file, and exit the file

10. Run `start.bat`, or enter `node .` on the terminal to start the bot.