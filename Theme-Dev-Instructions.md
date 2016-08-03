Welcome to the theme for the DevProgress OpenOpportunities instance.

Here's how to get started making changes:

1. Follow the setup steps for getting OpenOpps running, [starting from here](https://github.com/openopps/openopps-platform/blob/dev/INSTALL.md#clone-the-git-repository). If you are on a mac, it's recommended you install [postgres.app](http://postgresapp.com/).
2. Once you have `npm run watch` running in the openopps-platform directory, open a new terminal tab or window and `cd` to the directory above `openopps-platform`.
3. Fork the theme repo and clone it next to the directory that holds `openopps-platform`. 
    `git clone https://github.com/{YOUR_USERNAME}/open-opportunities-theme.git`. `openopps-platform` and `open-opportunities-theme` should be siblings in the same parent directory.
4. Go to [your running OpenOpps instance](http://localhost:1337) and find changes you want to make. Once you have something you want to change, search for it in the [OpenOpps repo](https://github.com/openopps/openopps-platform/search)
5. When you find the file or files where the code you want to change lives, see if that file exists in your local copy of the theme repo. If it does, make the changes you want to make. If it does not, create the file, including all the needed directories. It's ok if the directories are empty except for the file you want to change. If you're adding a new file, make sure to copy what's in the OpenOpps version of the file first, then make your changes.
6. In your terminal, `cd` into the `openopps-platform` directory.
7. Run `npm run import --openopps-platform:dir=../open-opportunities-theme`. This will copy your changes into the working openopps instance, and the `npm run watch` should automatically notice your changes and recompile
8. Refresh the server, play around, and see if your changes are what you want.
9. When you're ready, create a commit with your changes, push them to your copy, and file a pull request against this theme repo.
10. Ping phildini if you have any issues, or ask questions in the #proj-volunteer-board slack channel!
