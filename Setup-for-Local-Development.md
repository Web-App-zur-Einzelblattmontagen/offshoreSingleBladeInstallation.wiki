# Requirements
### **Git**
#### Installing on Linux
If you want to install the basic Git tools on Linux via a binary installer, you can generally do so through the package management tool that comes with your distribution. If you’re on Fedora (or any closely-related RPM-based distribution, such as RHEL or CentOS), you can use dnf:
```
$ sudo dnf install git-all
```
If you’re on a Debian-based distribution, such as Ubuntu, try apt:
```
$ sudo apt install git-all
```
#### Installing on macOS
There are several ways to install Git on a Mac. The easiest is probably to install the Xcode Command Line Tools. On Mavericks (10.9) or above you can do this simply by trying to run git from the Terminal the very first time.
```
$ git --version
```
If you don’t have it installed already, it will prompt you to install it.
If you want a more up to date version, you can also install it via a binary installer. A macOS Git installer is maintained and available for download at the Git website, at https://git-scm.com/download/mac.

#### Installing on Windows
There are also a few ways to install Git on Windows. The most official build is available for download on the Git website. Just go to https://git-scm.com/download/win and the download will start automatically. Note that this is a project called Git for Windows, which is separate from Git itself; for more information on it, go to https://gitforwindows.org.
To get an automated installation you can use the Git Chocolatey package. Note that the Chocolatey package is community maintained.

<hr/>

### Node
The easiest and operating system-independent way is to download Node.js from the following link.
https://nodejs.org/en/download/

<hr/>

### Browser
Google Chrome is a fast and free web browser.
#### Install Chrome on Windows
1. Download the installation file https://www.google.com/chrome/
2. If prompted, click Run or Save.
3. If you chose Save, double-click the download to start installing.
4. Start Chrome:
<ul>
<li>Windows 7: A Chrome window opens once everything is done.</li>
<li>Windows 8 & 8.1: A welcome dialog appears. Click Next to select your default browser.</li>
<li>Windows 10: A Chrome window opens after everything is done. You can make Chrome your default browser.</li>
</ul>
If you've used a different browser, like Internet Explorer or Safari, you can import your settings into Chrome.

#### Install Chrome on Mac
1. Download the installation file https://www.google.com/chrome/
2. Open the file called "googlechrome.dmg."
3. In the window that opens, find Chrome Chrome.
4. Drag Chrome to the Applications folder.
<ul>
<li>You might be asked to enter the admin password.</li>
<li>If you don't know the admin password, drag Chrome to a place on your computer where you can make edits, like your desktop.</li>
</ul>
5. Open Chrome.
6. Open Finder.
7. In the sidebar, to the right of Google Chrome, click Eject Eject.

#### Install Chrome on Linux

Use the same software that installs programs on your computer to install Chrome. You'll be asked to enter the administrator account password.

1. Download the installation file https://www.google.com/chrome/
2. To open the package, click OK.
3. Click Install Package.

Google Chrome will be added to your software manager so it stays up-to-date.

<hr/>

# Installation of the project
Execute the following commands in a shell to start the web app frontend on your local development environment.

```
$ git clone https://github.com/Web-App-zur-Einzelblattmontagen/offshoreSingleBladeInstallation.git
$ cd offshoreSingleBladeInstallation
$ npm install
$ npm build
$ npm run start

open http://localhost:3000/ 
```

Execute the following commands in a second shell to start the web app backend on your local development environment.
 
```
$ cd offshoreSingleBladeInstallation/backend
$ python __init__.py
```

 Open the file offshoreSingleBladeInstallation/src/components/sections/Charts.js and change the link in line 24 to "http://localhost:5000"

