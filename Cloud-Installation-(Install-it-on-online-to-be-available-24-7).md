# Foreword
This method is completely free, if you end up with massive amount of traffic to your heroku backend, then it will stop working unless you pay for extra hours, you get a fixed amount of processing time each month, should be enough for generic use.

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

- Now first thing you need to add to this repository is a `.nojekkyll` file, which is just an empty file with no name under the extension .nojekkyll. Simply create a new file and just call it `.nojekkyll`. Nothing less, nothing more, and place it in the root directory of the repository, so it should be on the same folder level as the `public` folder

- Next, head over to the `osrs-gimp-tracker-frontend` repository again, and go to releases to download all the required assets for the frontend, download them, extract them into `public/img`

The folder structure should look like this:

>- osrs-gimp-tracker-frontend/public/img/map
>- osrs-gimp-tracker-frontend/public/img/world
>- osrs-gimp-tracker-frontend/public/img/ui
>- osrs-gimp-tracker-frontend/public/img/items


### Back-End