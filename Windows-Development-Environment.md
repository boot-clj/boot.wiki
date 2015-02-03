# Windows Development Environment

This page describes how to setup a development environment for boot on windows. **It's not finished.**

## Git
Obviously you will need git. Get it from https://msysgit.github.io/
In the installer choose the option to install the git exeutable wrappers on the PATH.

## MinGW/MSYS
MinGW provides a bash shell and GNU tools for windows.
Download the installer from http://sourceforge.net/projects/mingw/files/Installer/mingw-get-setup.exe/download and choose to install at least mingw-base, msys, make and wget.

## Maven 
Download maven from https://maven.apache.org/ and unpack it into a directory that doesn't have spaces in it's filename. I choose C:\opt\maven-x.y.z

## Launch4j
Download and install from http://launch4j.sourceforge.net/ to C:\opt\launch4j. Rename the Launch4j.exe to old-Launch4j.exe and copy Launch4jc.exe to Launch4j.exe. The reason is that the Makefile uses the name launch4j in order to call Launch4j. That works on Linux. But on Windows the executable is called Launch4jc.exe.

## Configure HOME environment variable

I always set the HOME environment variable. MinGW uses that to decide where your home directory is. Set it to something like C:\Users\USERNAME\home and create that directory.

## Create a .profile file
...