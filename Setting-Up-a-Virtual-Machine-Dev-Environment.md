## Why use a Virtual Machine?

The instructions below are intended for students in the 'Intro to Rails' course. Setting up a development environment (the tools and programs need to write software) is often the most annoying part of getting started as a developer. Even worse, each computer has its own quirks, so we'd have to provide one-on-one guidance to everyone.

Instead of going through that hassle, we provide you with a virtual machine that is almost certain to work well on any computer (Mac/Win/Linux). If you decide to stick with development after the course, it's worth setting up a real environment on your computer. It may take a few hours, but you'll be more productive in the long run.

If you already have a development environment that meets our requirements, then you can skip this process.

## Setup Instructions

A virtual machine is a computer running inside a computer. In this case, we'll use a program called VirtualBox to run a computer the linux operating system, which has the a fully-setup Rails development environment.

1. Download VirtualBox from the [VirtualBox download page](https://www.virtualbox.org/wiki/Downloads).
    * Make sure to choose the correct version. For example, if you have a Mac, choose 'VirtualBox 4.2.6 for OS X hosts'.
    * You don't need to download/install any extension packs, SDKs, or the source code.
2. Install VirtualBox. If you have any questions, see the [VirtualBox user's manual](http://dlc.sun.com.edgesuite.net/virtualbox/4.2.6/UserManual.pdf) (chapter 2)
3. Download the ['intro_to_rails.vdi' virtual machine hard drive] (http://snickers.its.yale.edu/intro_to_rails.vdi.gz).
    * The file is compressed using 'gzip' (.gz extension). On a Mac, it may auto-unzip to a '.vdi' file. If not, double-clicking the file will unzip it. On Windows, you may need to download [7-zip](http://www.7-zip.org) or [gzip](http://www.gzip.org) to unzip the file.
    * Move the .vdi file somewhere safe. You might consider keeping it in a 'Virtual Machines' folder in your 'Documents' folder. You can't delete this file or your VM will break.
4. Launch VirtualBox and create a new VM.
    * **Name** When prompted, give it a name like 'Rails Development'; For Type, choose **Linux**, for Version: **Ubuntu**.
    * **Memory Size**: this depends on how much RAM your computer has, but the slider should be somewhere near the middle, but definitely in the green area.
    * **Hard Drive**: Choose *Use an existing virtual hard drive*, click the folder icon, and locate the hard drive file you downloaded and moved earlier; it should be called something like 'intro_to_rails.vdi'.
    * Click **Create**.
5. All done!

## Using the Virtual Machine

To use the virtual machine, launch VirtualBox, select the VM you created above, and click **Start**.

The VM contains Ubuntu Linux (12.04) with Ruby 1.9.3, Rails 3.2, and Sublime Text 2 preinstalled.

### Credentials

The VM has one user account named **student**. This is an administrator account, so you can use it to do anything (including *sudo* in the command line).

**username:** student
**password:** rails!!!

### Personalization

[Set up Git](https://github.com/YaleSTC/wiki/wiki/Setting-Up-Git)