# Setting up development environment

## Before setting up Develop Environment Install

                   Ubuntu 14.04
                     go 1.5.3
                    python 2.7
               sudo apt-get install:

                 build-essential
              gcc-arm-linux-gnueabi
            binutils-arm-linux-gnueabi

Here in this document I have given all the steps that need to be performed to get the development/test environment working.

### Definition- What Does Development Environment mean?

A development environment is a collection of procedures and tools for developing, testing and debugging an application or program. 

The development environment normally has three server tiers, called development, staging and production. All three tiers together are usually referred to as the DSP. 

• Development Server: Here is where the developer tests code and checks whether the application runs successfully with that code. Once the application has been tested and the developer feels that the code is working fine, the application then moves to the staging server.

• Staging Server: This environment is made to look exactly like the production server environment. The application is tested on the staging server to check for reliability and to make sure it does not fail on the actual production server. This type of testing on the staging server is the final step before the application could be deployed on a production server. The application needs to be approved in order to deploy it on the production server.

• Production Server: Once the approval is done, the application then becomes a part of this server.

### Steps to be followed: - 

### First step: - 
• Create a GitHub account with HelioBliss email as primary email

• Immediately after this we need to add this user to GitHub http://github.com/hbliss. You need to get access from the Administrator 

### Second Step: -
Once you have the access to https://github.com/hbliss , go on looking for following repositories in your browser. 

Steps to be followed after this,
                                          
* After this step click on each link that are given below

* Click on “Fork” on top right-hand corner 
A window will now popup showing your GitHub username. If nothing shows up then you might have not logged into GitHub with your user ID).


* Now click on your username and a fork of the repository will be added to GitHub account 

Similarly, repeat this setup for all links given below 

https://github.com/hbliss/l3 

https://github.com/hbliss/utils

https://github.com/hbliss/infra

https://github.com/hbliss/config

https://github.com/hbliss/asicd

 https://github.com/hbliss/models

https://github.com/hbliss/vendors

https://github.com/hbliss/reltools
 
https://github.com/hbliss/opticd

https://github.com/hbliss/test

https://github.com/hbliss/apps

https://github.com/hbliss/flexSdk

https://github.com/hbliss/docs

https://github.com/hbliss/ops-asic

https://github.com/hbliss/mpls

https://github.com/hbliss/flexui

https://github.com/hbliss/extpkgs

NOTE:
Please follow the above for all the repos under HelioBliss/*
Please also note that extpkgs must be forked off OpenHelioBliss

### Third Step: -

### Get git LFS

Important note: Skip this step if you are using build machines 

### Git Large File Storage

Git Large File Storage (LFS) replaces large files such as audio samples, videos, datasets, and graphics with text pointers inside Git, while storing the file contents on a remote server like GitHub.com or GitHub Enterprise. 

### An open source Git extension for versioning large files

1.	Curl –s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash
2.	Sudo apt-get install git-lfs
3.	Git lfs install

### Clone Release Tools repository

These are the steps to be followed,

                                  Cd
 
                               mkdir git

                                cd git

                     git clone https://github.com/<username>/reltools.git
 
*  It is not mandatory to have git named directory. During the setup process, give the correct top-level directory name when prompted for Host directory 
Host directory: [git] bfint --->> top level directory which you created above.

### Run the script that sets up development environment

                               cd reltools

                      In next step run below two steps if it is a fresh installation of build machine or you are installing it on your own machine 
                     Sudo apt-get install python-dev

                       Sudo apt-get install fabric

                            fab setupDevEnv

### Install golang from source: -

### Introduction: - 

Go is a nice language started by Google. A nice advantage is that it compiles to native code and the binary does not have additional dependencies. Performance and low resource usage are focused on, even though I personally don't like the garbage collection based memory cleanup.

Go brings very good documentation (godoc for accessing it), and it enforces a well-defined code formatting (gofmt).

Even for Emacs the supporting tools are great, including very good code completion and documentation access which makes it nice to develop in Go.

The compiler itself used to be very fast (in Go 1.4) but got somewhat slower in newer version. But it is still fast enough in contrast to other language, especially since it can build whole project without additional tools.
Finally, it is easy to include third-party projects with "go get" which downloads packages and stores them locally (which you might want to store in case the remote repository is longer available in a year or so).

### Steps for installation 

Follow the instructions at https://golang.org/doc/install. Here we are currently using golang version 1.5.2
Steps after downloading the version:

                         $ sudo apt-get install gccgo-5

                 $ sudo update-alternatives –set go /usr/bin/go-5

                           $ cd /usr/local/go/src

                   $ sudo GOROOT_BOOTSTRAP=/usr ./make.bash

                 Re-link /usr/bin/go to /usr/local/go/bin/go

### Edit environment 
Add the following two lines to ~/.bashrc

                      export SR_CODE_BASE=$HOME/git
        export GOPATH=$SR_CODE_BASE/HelioBliss/:$SR_CODE_BASE/external/:$SR_CODE_BASE/generated/

### Working with multiple repositories 

myrepos is a tool to manage multiple git repositories.
    Install my repo by running the following command 
     
                 sudo apt-get install myrepos

                    [DEFAULT]
        checkout = git clone 'https://github.com/hgollapalli/config' 'config'
        status = git status -uno
        syncall = 
	 git fetch upstream
	 git merge upstream/master
	 git push origin 

      [git/snaproute/src/config]

      [git/snaproute/src/asicd]

      [git/snaproute/src/infra]

      [git/snaproute/src/l2]

      [git/snaproute/src/l3]

      [git/snaproute/src/models]

      [git/snaproute/src/utils]

      [git/snaproute/src/vendors]

      [git/reltools]

      [git/snaproute/src/controller]

      [git/snaproute/test]

      [git/snaproute/src/test]

      copy above mrconfig as ~/.mrconfig
From HelioBliss/src run mr command; Do mr help for options
