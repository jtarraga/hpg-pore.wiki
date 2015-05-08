## Download
In order to download the project from the GitHub repository, you need to install _**git**_ in your system.
* To install _**git**_ in Ubuntu and Debian systems, run:
    `apt-get install git`

* To install _**git**_ in Centos and Fedora systems, run:
    `yum install git`

Once _**git**_ installed, you download the project by by invoking the following _git_ commands:

    git clone https://github.com/opencb/hpg-pore.git
    cd hpg-pore


## Building
For a HPG Pore's stable version, choose the git branch _master_, both for HPG Pore. The branch _develop_ contains the most recent HPG Pore version.

    git checkout master

To build the HPG Aligner application you need to install in your system:

* Java
* Maven
* gcc

Use the script _**build.sh**_ to build the HPG Pore application:

    ./build.sh

If the script _**build.sh**_ succeeds, it will create the following files in the current directory:

* hpg-pore-0.1.0-jar-with-dependencies.jar
* libhpgpore.so

The script _**clean.sh**_ allows you to clean the HPG Pore application.

Finally, the script _**hpg-pore.sh**_ runs the HPG Pore. The parameter _**-h**_ shows the HPG Pore's help command. 

    ./hpg-pore.sh -h


What's next?

The section [Getting started](Getting-started) describes how to run HPG Pore, and the section [User's guide](User's-guide) shows the complete list of HPG Pore's commands.