# Deploying project

1. First, ensure that your code is up-to-date and that all dependencies are installed by running the following commands in your project's root
directory:

**`git pull origin master`**

**`npm install`**

2. Once all dependencies are installed, build your project by running the following command:
  
**`npm run build`**

3. You need to set up a development server to test your project locally, following command will start development server and your project will 
be opened in browser.

**`npm start`**

4. Follow the exact deployment instructions provided by the hosting service in order to deploy your project to one, such as GitHub Pages. Typically, you must establish a new branch or repository and push your built project files to that branch or repository.


# Github pages

1. Go to your GitHub repository's settings page and scroll down to the GitHub Pages section.

2. Choose the branch or directory that houses the project files for your constructed project under "Source." Select the gh-pages branch or the master branch with the build directory as the source if you selected the default build directory for your production build.

3. Click the "Save" button after choosing the proper source. Now, GitHub Pages should be hosting your project. Simply commit and push your changes to the relevant branch or directory to update GitHub Pages when you want to push changes to your GitHub Pages site.
