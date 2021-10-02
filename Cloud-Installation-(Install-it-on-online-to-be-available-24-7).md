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