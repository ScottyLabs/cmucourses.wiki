## Critical installations
- [ ] Install [Git](https://git-scm.com/downloads). Verify that it has been installed by running `git --version`.
- [ ] Sign up for a [GitHub account](https://github.com/signup?source=login)
- [ ] Install Node.js. The preferred way is to use Node Version Manager (NVM)  
  * Mac/Linux: https://github.com/nvm-sh/nvm
    1. Run the `curl` command specified in the above link to download and run the installation script.
    2. Run `nvm install node` to install the latest version of Node.js. You may need to run this in a new terminal.
    3. Run `nvm use node`.
    4. Run `npm --version` to verify that Node.js and NPM has been installed.
  * Windows: https://github.com/coreybutler/nvm-windows
    1. Follow the instructions in the above link to install NVM.
    2. Run `nvm install node` in a new terminal to install the latest version of Node.js.
    3. Run `nvm use node`.
    4. Run `npm --version` to verify that Node.js and NPM has been installed.
- [ ] Install an IDE such as [Visual Studio Code](https://code.visualstudio.com/), or have some other text editor (Vim, Emacs, Sublime Text, etc.) that you are comfortable working with. Notepad or Word or Wordpad does **NOT** count.

## Setting up your development environment
1. Go to the Course Tool repository on [GitHub](https://github.com/ScottyLabs/course-tool).
2. Create a fork of Courses Tool using the button on the top right.
![image](https://github.com/ScottyLabs/course-tool/assets/8581729/4ffc0458-586a-407f-8ff2-3ab880d57d1e)
3. Leave all the settings on default and create the fork.
![image](https://github.com/ScottyLabs/course-tool/assets/8581729/56beb3a8-13d8-4687-9b34-f012ecbc3107)
4. You should get redirected to a personal repository. Click the code button and copy the HTTPS url.
![image](https://github.com/ScottyLabs/course-tool/assets/8581729/d70fd8cb-7e94-41a9-9caa-8a9faa6801eb)
5. Go to a parent directory for where you are fine with putting this project' directory in. Open a terminal in this directory. [Instructions for Mac](https://support.apple.com/guide/terminal/open-new-terminal-windows-and-tabs-trmlb20c7888/mac) / [Instructions for Windows](https://www.lifewire.com/open-command-prompt-in-a-folder-5185505)
6. Run the command:
```bash
git clone URL_COPIED_IN_STEP_4
```
7. `cd` into the cloned directory.
8. Run the commands:
```bash
npm install
npm run bootcamp-setup
```
9. To run the front end server, run:
```bash
cd frontend
npm run dev
```

## Making a change
1. Go to [github.com/ScottyLabs/course-tool/issues](https://github.com/ScottyLabs/course-tool/issues) and find an issue to work on. It is highly recommended to find one tagged as `bootcamp` or `good first issue`.
2. Create a new branch for you to work on the changes. Name the branch something sensible based on the feature you are working on.
```bash
git checkout -b ANDREW_ID/BRANCH_NAME
```
3. Edit your changes in the `frontend/` directory.
4. Once you're confident of your changes, [create a **pull request**](https://github.com/ScottyLabs/course-tool/pulls).
5. If you want to return to the main branch, you can do:
```bash
git checkout main
```