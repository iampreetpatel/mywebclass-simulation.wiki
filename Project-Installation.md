# Installation

 In order to install the project on a Windows or Mac computer, the following steps need to be taken.

### Download the following:
   1. [GIT](https://git-scm.com/downloads) 
   2. [Docker](https://docs.docker.com/get-docker/)
   3. [Nodejs](https://nodejs.org/en/download)
   4. [Pycharm](https://www.jetbrains.com/pycharm/)

# Steps

1. Fork the main repository to create your own repository.
2. In the settings under Secrets and variables, select actions and enter your DOCKER_USERNAME and DOCKER_PASSWORD as individual secrets.
3. On the mywebclass-simulation repository, click on the `Code` button near the top right corner of the repository's homepage. There are three options in the `Code` button: HTTPS, SSH, and GitHub CLI.
4. Open PyCharm and click on Check out from Version Control on the welcome screen or select `VCS > Get from Version Control` from the menu bar.
5. In the Get from Version Control dialog box, select `Git` as the version control system. Enter the URL of the GitHub repository you want to clone into PyCharm. Choose a directory on your local machine where you want to save the repository.
6. Once the cloning is complete, on the bottom of the page, click on `Terminal`. This will open the terminal.
7. Install the project dependencies. In the terminal, use the following command:` npm install`
8. Start the project by running the following command:` npm start`
9. Browser will open your project.
