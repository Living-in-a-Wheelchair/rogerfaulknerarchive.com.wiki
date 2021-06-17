Welcome to the rogerfaulknerarchive.com wiki!

This is a guide on how to contribute to the project and how deployment works.

Currently, I am running the site http://rogerfaulknerarchive.duckdns.org// off of one of my machines in an nginx webserver.

However, we have determined this is overkill and will be moving to GitHub Pages as the website is now static. To use GitHub Pages, at least for contribution, it is very simple. First, create a fork of the project, then edit the .MD Markdown files for the wiki as you want. Then, under the pull requests tab, create a pull request between your fork and this main LIAW repository.

Once the request is approved, a GitHub Actions hook will be triggered, the site will be built using, "npx honkit build", and the static files will be found in _book, which will be served through GitHub pages.