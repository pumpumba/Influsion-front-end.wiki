# Required software

## Git

### 1.1 MacOS and Linux
Git is preinstalled on many Linux-distributions and MacOS sometimes have Git preinstalled. Write `git --version` in the terminal to verify that Git is installed. If Git was not installed, you should now get instructions in the terminal about how to install Git. Your Mac might ask you to install the *Xcode Command Line Tools* – do this, these tools contains Git.

### 1.2 Windows
Windows does not have Git preinstalled. There are two alternatives to install Git in Windows:
- Git for Windows: Download and install *Git for Windows* https://gitforwindows.org. This is a terminal that contains all the Git functionality.
- Windows 10 Linux Subsystem: If you use Windows 10 you can install a Linux terminal in Windows that works just like a normal Linux terminal with all its features. This means that you can run Git, SSH, Docker etcetera from it. Search for Windows 10 Linux Subsystem for installation instructions.


## Node & NPM
To develop in front-end you’ll need NodeJS and NPM installed, download the LTS version from here https://nodejs.org/en/download/ 

## YARN 
Yarn is the package manager used by the front-end crew, and is also recommended by them in this project. After you’ve installed Node & NPM, install yarn through your terminal by typing “npm install yarn -g”

# How to get started
When you have installed all the software you need to download the Pumba development git repository. In the terminal, go to the folder you want to download the project in. You could call this folder *repos* for example and clone the repository into that folder. Clone the repository with the following command: `git clone https://github.com/pumpumba/Influsion-front-end`.

The first time you use Git it might ask you to set some information such as your name etcetera. You will also have to connect to Github via SSH if you want to be able to push to the repository, here is a guide: https://help.github.com/articles/connecting-to-github-with-ssh/

If you use the Windows 10 Linux Subsystem, make sure that you stand in a folder that is accessible by Windows.

This is what it could look like after getting started:
[Getting started MacOS](https://raw.githubusercontent.com/pumpumba/Influsion-back-end/master/readme_files/Gettingstartedmac.png)