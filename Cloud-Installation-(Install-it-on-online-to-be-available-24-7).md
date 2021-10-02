# Foreword
This method is completely free, if you end up with massive amount of traffic to your heroku backend, then it will stop working unless you pay for extra hours, you get a fixed amount of processing time each month, should be enough for generic use.

I decided to host my own testing site privately, you can only do so if you have the pro version of github, the site is public, but repository is private.

# Prerequisites
- GIT [https://git-scm.com/downloads](https://git-scm.com/downloads)
- A github account [https://github.com/](https://github.com/)
- A heroku account [https://dashboard.heroku.com/](https://dashboard.heroku.com/)
- Github desktop to make the process a bit easier, especially if you're not used to GIT at all [https://desktop.github.com/](https://desktop.github.com/)

# Installation

### Front-End
- Go to the `osrs-gimp-tracker-frontend` repository and click fork
![](https://i.imgur.com/mdkughX.png)

- Now open up github desktop, login with your github account, and clone the forked repository anywhere you'd like by clicking this button showed in the image below
![](https://i.imgur.com/j6ozaYi.png)

- Once you have forked & cloned the repository, you should end up with a cloned repository of the front-end in your own repositories on your profile, go to that repository, and open up settings, select pages, and set the repository to `main` branch and click save, the URL to your website should be displayed above as it does in the screenshot after a while.
![](https://i.imgur.com/RHhy42r.png)

- Open up the root folder of this repository on your PC, open up the `public` folder, and move everything inside of that folder, to the root folder, so basically move everything one step up. After that you may remove files such as `.gitignore`, `LICENSE`, `start_http_server.bat`, `package-lock.json`, `README.md`, you wont be needing them. Also remove the empty `public` folder.

- Now you need to add a `.nojekyll` file, which is just an empty file with no name under the extension .nojekyll. Simply create a new file and just call it `.nojekyll`. Nothing less, nothing more, and place it in the root directory of the repository

- Next, head over to the `osrs-gimp-tracker-frontend` repository again, and go to releases to download all the required assets for the frontend, download them, extract them into the root folder `img`

The folder structure should look like this:

>- osrs-gimp-tracker-frontend/img/map
>- osrs-gimp-tracker-frontend/img/world
>- osrs-gimp-tracker-frontend/img/ui
>- osrs-gimp-tracker-frontend/img/items

If everything went according to plan, your root folder look something like this

![](https://i.imgur.com/RsyY1mk.png)

If it does, open github desktop, and commit your changes, then push, this might take a while (took 15 minutes for me) as there is thousands of item and map images being uploaded

![](https://i.imgur.com/ZI3T5Rt.png)

### Back-End
- First head over to the `osrs-gimp-tracker-backend` repository and fork it, just like you did with the front-end

- Open up your heroku dashboard, and create a new application, call it whatever you want, and select your closest region.
![](https://i.imgur.com/HAmT0El.png)

- Go to `Settings` tab and scroll down to `Domains`. This is the URL you will input into the runelite plugin settings later on (aka the back-end). This URL will also be used at the end of this page to connect the front-end to the back-end
![](https://i.imgur.com/jXpbL6L.png)

- While you're in the `Settings` tab, you can add a password for the back-end like in the image below, make sure the `KEY` is set to `GIMPTRACKER_PASSWORD` and the `VALUE` can be whatever you'd like, this is the password the user has to enter in the runelite plugin.
![](https://i.imgur.com/IBzUaA6.png)

- If you don't set a password, it will default to `password123`, or whatever the password is set to in the `config.js` file of the `osrs-gimp-tracker-backend` repository.

- In the `Deploy` tab, set the `Deployment Method` to GitHub and authorize yourself through github on heroku

- In the `Connect to GitHub` section in the `Deploy` tab select your own github account and the name of the forked backend repository, hit search and connect the repository it finds

![](https://i.imgur.com/Nju24r5.png)

- Scroll down a bit and hit `Deploy Branch` under `main` branch
![](https://i.imgur.com/j3tZ678.png)

- Wait for it to build and run, it should end up looking like the image below
![](https://i.imgur.com/bs7dImM.png)

- Make sure there was no errors building it, and that its running, you can check that the app is running by going into the logs, make sure theres a print
`Listening at http://localhost:10350`

![](https://i.imgur.com/uVUOvQJ.png)

### Making it all work
- Head over to your `config.js` file in the front end repository you cloned, the `config.js` file should exist in the root folder since you moved everything around, open it up and change the value of `CONFIG_BACKEND_URL` to the URL you found in the `Settings` tab in your heroku backend app.

- Save this file and commit and push that change to your front end repository using github desktop
![](https://i.imgur.com/mmjaIiV.png)

- If there was no errors in your backend, you can head over to your website (front-end repository Pages section should display the URL for this website), login on runelite, open up `GIMP Tracker` settings, and set the URL field to whatever the URL was under the Domain section in the `Settings` tab, and the password to whatever you set the `GIMPTRACKER_PASSWORD` key to. Or `password123` if you decided to not set a password.

### Troubleshooting
- If your website is not showing anything, make sure you added the `.nojekyll` file, and that its named properly
- If your website is working, but you're not seeing any maps, make sure you put the images in the right folders, a folder structure example is showcased above in the front-end section of this page
- If your website is working, but its showing just some random text, that might be because you did not delete the `README.md` file, remove it and commit & push your changes
- Give it a couple minutes after you commit a change to your website, as it usually takes some time to take effect