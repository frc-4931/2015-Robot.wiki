This page outlines the process for setting up a Java development environment for the 2015 FRC season.

* [Terminal](#terminal)
* [Install Git](#install-git)
* [Install JDK 8](#install-jdk-8)
* [Install Eclipse Luna](#install-eclipse-luna)
* [Install Apache Ant](#install-apache-ant)
* [Setup Git and GitHub](#setup-git-and-github)
* [Setup Eclipse](#setup-eclipse)
* [Install FRC Eclipse plugins](#install-the-frc-eclipse-plugins)
* [Differences from 2014](#differences-from-2014)

## Terminal
Many software developers *heavily* use the command line or "terminal", especially when using Git. This may seem difficult at first, but there are quite a few advantages:

1. The command line tools are extremely powerful and flexible on OS X, Unix and Linux. The Windows command line tool is very subpar, but there are Linux-like tools available; the Git Bash command line on Windows will be sufficient for our purposes. On Mac, the built-in command line app is called "Terminal".
1. It is easy to document a series of command line steps, and it is just as easy to follow along and copy/paste the commands.
1. Multiple commands that are commonly used can be put into a script.

## Install Git
See if you have relatively new version of Git installed by opening a new terminal and typing:

    $ git --version

The result should be at least 1.7 or later. If it is not, follow [these instructions](https://help.github.com/articles/set-up-git/) to download and install Git on your computer. 

Even if you had Git installed, be sure that you [set up authentication](https://help.github.com/articles/set-up-git/#next-steps-authenticating-with-github-from-git) by using a credential helper or by setting up SSH keys.

## Install JDK 8

The new RoboRIO control system and WPILib libraries will run on Java 8, so it's important to install the latest JDK 8.

### Step 1: Download
In a browser, go to [Oracle's JDK 8 Downloads page](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and select "Accept License Agreement", then choose the appropriate 64-bit download for your operating system.

### Step 2: Install the software

#### On Windows
Run the installer and follow the instructions.

#### On OS X
Double-click on the `.dmg` file to mount it, run the installer and follow the instructions. Then use Finder to unmount the `.dmg`file.

#### On Linux (Fedora 20/21)
Open a terminal and type the following commands (taken from [this page](http://www.if-not-true-then-false.com/2014/install-oracle-java-8-on-fedora-centos-rhel/)). Start by installing the RPM:

    $ sudo rpm -Uvh /path/to/binary/jdk-8u25-linux-x64.rpm 

Then, use `alternatives` so that you can switch between Java versions (if need be). Start by telling `alternatives` about the latest compiler, JAR, and Java commands:

    $ sudo alternatives --install /usr/bin/javac javac /usr/java/latest/bin/javac 200000
    $ sudo alternatives --install /usr/bin/jar jar /usr/java/latest/bin/jar 200000
    $ sudo alternatives --install /usr/bin/java java /usr/java/latest/bin/java 200000

Be sure to copy and use the entire lines. Then tell it about the version you downloaded (be sure to use the correct version number):

    $ sudo alternatives --install /usr/bin/java java /usr/java/jre1.8.0_25/bin/java 200000

### Step 3: Verify
Verify that Java is installed properly by opening a new terminal and running the following command:

    $ java -version

which should output something like:

    java version "1.8.0_25"
    Java(TM) SE Runtime Environment (build 1.8.0_25-b17)
    Java HotSpot(TM) 64-Bit Server VM (build 25.25-b02, mixed mode)

## Install Eclipse Luna

### On both Windows and OS X

In a browser, go to http://www.eclipse.org/downloads/? and download the "Eclipse IDE for Java Developers" for your platform. If you're given an option, pick the 64-bit version. The Eclipse download will be a compressed archive, so this has to be extracted/decompressed.

#### On Windows only
According to the [Eclipse installation documentation](http://wiki.eclipse.org/Eclipse/Installation), there is a known problem with the built-in decompression utility on all current versions of Windows. They recommend using a more robust decompression utility such as the open source [7zip](http://www.7-zip.org/) when decompressing an Eclipse download. Some people report success when initially decompressing Eclipse into a root directory (e.g. `c:\`) and then moving it to a more appropriate home (e.g. `c:\Program Files\Eclipse`).

#### On OS X only
Simply double click the compressed archive file to extract it. The result will be a folder with a runnable version of Eclipse. Using the Finder, drag and drop this top-level folder into your "Applications" folder. (If you want to install multiple versions of Eclipse, create an "Eclipse" folder under "Applications", and move this top-level folder into the "Eclipse" folder.)

### On Linux (Fedora 20/21)
The latest Eclipse Luna can be installed with the package manager rather than downloading. The benefit is that you will get automatic updates with this approach.

First, click on [this link](http://copr-be.cloud.fedoraproject.org/results/mbooth/eclipse-luna/fedora-20-x86_64/eclipse-luna-1.0-12.fc21/eclipse-luna-release-1.0-12.fc20.noarch.rpm) to download the release package file into your downloads area. Go to your downloads area and double-click on it. This will install into Fedora the information about where Eclipse Luna can be found. Then, you can open a new terminal and run the following:

    $ sudo yum install eclipse-luna

The Eclipse Luna app icon should then be in your applications area.

## Install Apache Ant
The FRC development tools use [Apache Ant](http://ant.apache.org), which is sort of an old-school build tool. First, check whether you already have it installed by opening a new terminal and typing:

    $ ant -version

The displayed version should be at least 1.9 or later. If it is, you can skip the next steps.

### Step 1: Install

#### On Windows
First, [download Ant](http://ant.apache.org/bindownload.cgi). Then, follow [these installation instructions](http://www.nczonline.net/blog/2012/04/12/how-to-install-apache-ant-on-windows/).

#### On OS X
The easiest way is to [install Homebrew](http://brew.sh), open up a terminal, and type `brew install ant`. (If you have MacPorts installed, you can install Ant with `sudo port install apache-ant`.)

#### On Linux
In a terminal, type and run the following command:

    $ sudo yum install ant

### Step 2: Verify
Open a new terminal and run the following command:

    $ ant -version

This time, it should display the version.

## Set up Git and GitHub
Git makes it possible for every developer on the project to have a complete copy of the source code (and its entire history) in a *repository*. With Git, you can make changes locally and pull or push changes to Git repositories on other machines. [GitHub](https://github.com/) is a website that provides a home for our "official" repositories, and it provides browser-based tools to share and merge changes to the code. That unfortunately means there are a lot of moving parts. On the plus side, once it's set up you can focus on your own steps, which aren't too bad at all.

The "official" repository is often referred to as the _**upstream**_ repository, and you're actually browsing it when you look at [https://github.com/frc-4931/2015-Robot](). Anybody can use Git on their machine to _**pull**_ the recent changes into their local repository, but nobody ever _**push**_ their changes to the upstream. Instead, each developer creates a _**fork**_ of the [upstream repository](https://github.com/frc-4931/2015-Robot), pushes their changes to their fork, and then creates a _**pull-request**_ with those changes. Everyone can then use their browser to review the changes in these pull-requests, and when a pull-request is deemed acceptable by the team an administrator _**merges**_ the changes in that pull-request into the _**upstream**_ repository. Everyone can then _**pull**_ the changes into the local repository.

To set this up:

### Step 1: Fork the repository
Go to [https://github.com/frc-4931/2015-Robot]() and be sure you're logged in. Click on the "Fork" button (near the upper right corner), and if/when prompted choose your username. GitHub will then copy the upstream repository and put the copy (called a "fork") into your account, and this is where you will share your changes. At this point, it also is a complete copy of the team's official "upstream" repository.

### Step 2: Get a local copy of your fork
You want to get a copy of your fork and put it onto your local machine. Git calls this process "cloning", and it's actually pretty simple. First, go to your fork (e.g., `https://github.com/yourusername/2015-Robot`) and copy the "clone URL" on the right side of that page. Then go to your command line and type each one of these commands (one-by-one):

    $ cd <the/path/where/you/want/to/develop>
    $ git clone https://github.com/<yourusername>/2015-Robot.git frc4931-2015-Robot

This downloads all of the files in your fork, so this may take a few minutes depending upon your connection speed.

### Step 3: Tell your local clone about upstream
Each local Git repository can talk to multiple _**remote**_ repositories, and when you clone your repository it implicitly knows where the clone came from, and it calls this the "origin". We also want to tell Git about our shared "upstream" repository so that we can easily get the latest code. Run each of these one-by-one, exactly as they are written:

     $ cd frc4931-2015-Robot
     $ git remote add upstream https://github.com/frc-4931/2015-Robot.git
     $ git fetch upstream

Now, your local repository knows about the "upstream" and "origin" repositories, and it has all the files from both. Next we have to do a little housekeeping. Again, run each of these commands one-by-one, exactly as they are written:

     $ git branch --set-upstream-to=upstream/master master
     $ git pull upstream master
     $ git status

The second command will result in quite a few output lines, but the last command should result in something like the following output:

     # On branch master
     nothing to commit, working directory clean

At this point, your local repository is completely set up.

## Set up Eclipse
The next step is to start Eclipse and import the code into a "workspace". Start Eclipse, and when it prompts for a workspace location choose the same `frc4931-2015-Robot` directory that we created above when we used `git clone`. 

Then:
  1. If a "Welcome" tab appears, click the "Workspace" button in the upper right corner.
  1. Choose "`Window->Open Perspective`" and choose "`Java`".
  1. Open Eclipse preferences (via "`File->Preferences`" on OS X or "`Window->Preferences`" on other operating systems), and expand "`Team->Git->Projects`" in the left-hand tree, and select "Projects" in the tree. On the left, uncheck the "`Automatically ignore derived resources by adding them to .gitignore`" option and click "OK".
  1. Choose "`File->Import`" and in the dialog expand "`General`" and choose "`Existing projects into workspace`". Choose "`Next`" to start the import.
  1. An "Import" dialog will appear, and the radio button next to "`Select a root directory`" should be selected, and to the right there will be a "`Browse...`" button. Click that button. A file chooser dialog will appear, and it should have our `frc4931-2015-Robot` directory already selected (if not, find it on your file system and select it). Then choose "`Open`". That file chooser dialog will close, and the "Import" dialog will change to have several projects listed and selected.
  1. Click the "`Finish`" button in the "Import" dialog to finish the import. You should see those projects in the "Package Explorer" tab of your workspace.

## Install the FRC Eclipse plugins

**Note: The official FRC Eclipse plugins for 2015 are available [here](http://first.wpi.edu/FRC/roborio/zipfile/). They are encrypted, but please download them before kickoff so that you're ready to decrypt and install. The first few steps of this section are anticipated. So at this time, please _skip this section_ and proceed to [loading team preferences](#step-3-load-the-team-preferences).**

FIRST has developed some Eclipse plugins that extend the functionality of Eclipse with FRC-specific capabilities. For example, you can create a new robot project using several different templates, and it will even build and install the WPILib and Spot libraries based upon your operating system. 

(Last year we actually included these files inside our Git repository. That made it easy for our team, since each developer got those files when they cloned the Git repository, but it really was a hack. In the software industry, it's really bad practice to put binary, executable, or JAR files inside a source code repository.)

### Step 1: Install
In Eclipse:

1. Download the "CPPandJava.zip" archive file from [FIRST](http://first.wpi.edu/FRC/roborio/zipfile/).
1. Double-click the file and type in the password to decrypt the archive. There should extract a single unencrypted archive file.
1. Go to "Help->Install New Software" and in the "Install" dialog box look for and click on the "Add" button in the upper right corner. This will open an "Add Repository" dialog.
1. In this "Add Repository" dialog, enter "FRC Tools for 2015" in the Name field and click the "Archive" button and select the ZIP file extracted from the decrypted "CPPandJava.zip" file in Step 2.
1. Press the "Okay" button. The dialog will close, and you should see "FRC Java Development Tools" in the "Install" dialog. Make sure that the checkbox next to "FRC Java Development Tools" is checked.
1. Press the "Finish" button in the "Install" dialog box.
1. If you are presented with a license, accept it and continue.
1. Eclipse will suggest that you restart Eclipse. Agree to do this.

### Step 2: Set up
??? The next step is that the FRC Development Tools has to build the appropriate libraries for your operating system. The easiest way to do this is to create a new robot project, which we can then delete. When Eclipse restarts:

1. Go to Eclipse preferences, and select "FRC JavaDev" in the tree. Enter "4931" for the team number, and press "Okay".
1. Go to "File->New" and pick "Project...". A "New Project" wizard should appear.
1. In the "New Project" wizard, expand the "FRC Robot Projects" folder and click on "Command Robot" to select it.
1. Click the "Next" button.
1. On the next page of the wizard, enter a project name, like "Foobar", then click "Finish". Eclipse should then create a new project and will generate a bunch of outputs to the "Console" view.
1. When this completes, select the new project in the "Package Explorer" view and click on "Edit->Delete" to delete it. Be sure to confirm you want to delete all files.

At this point, the FRC Development Tools should be set up.

### Step 3: Load the team preferences
It will be easier if all developers use the same preferences. In Eclipse:

1. Go to "File->Import...", and in the "Import" wizard expand the "General" folder and select "Preferences".
1. Click the "Next" button.
1. On the next page of the "Import" wizard, click the "Browse" button.
1. In the file chooser, find and select the `support` directory that's in the `frc4931-2015-Robot` directory. Then choose "Okay" to close the file chooser.
1. Click the "Finish" button in the "Import" wizard.
1. Eclipse may suggest that you restart Eclipse. Agree to do this.

## Differences from 2014
There are several major differences between the RoboRIO and cRIO, especially for the programming team. Many are outlined in the very nice [FRC 2168 RoboRIO Beta Test Site](http://khengineering.github.io/RoboRio/Hello-World/). Some bigger differences:

1. We no longer have to use special IP addresses for our development machines. Instead, the RoboRIO should be detectable as long as it's on the same WiFi network as the development machines. So we'll still have a special robot WiFi network, but that's it.
1. We can supposedly connect a development computer or drive station to the RoboRIO using a USB cable, a network cable, or via WiFi. Everything *should* work the same way.
1. We can use SSH to connect to the RoboRIO, see what's on the file system, install software (like OpenCV), and download/upload files. Deployed files are saved under `/home/lvuser`.
1. The [beta version](http://khengineering.github.io/RoboRio/faq/java/) of the Eclipse FRC Development Tools plugin cam with a RIOLog view.  To open it, go to "Window->Show View" and pick "Other", then search for "RIOlog". Unfortunately, I don't see it in my installation.
1. The RoboRIO has a web server, and it can be viewed/administered using a browser that has the Silverlight plugin installed. See [this FAQ](http://khengineering.github.io/RoboRio/faq/roborio/) for details.

This list just scratches the surface, though.