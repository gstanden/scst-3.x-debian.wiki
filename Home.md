Welcome to the scst-3.x-debian wiki!

# Installation Steps

TO USE THIS ARCHIVE TO SETUP SCST DKMS MODULES FOR UBUNTU 17.04 GO TO THIS LINK AND FOLLOW THE INSTRUCTIONS THERE:

https://sites.google.com/site/nandydandyoracle/scst/scst-debian-dkms-package-build-from-source-ubuntu-17-04

Below are some manual steps but DON'T use them - USE THE SCRIPT AND WEBPAGE REFERENCED ABOVE.  

The install.sh.v2 script will pull the archive from this github and take care of the entire install automatically.

THESE STEPS ARE JUST FOR REFERENCE BELOW.

Do all of these steps as the Ubuntu install user (i.e. user with "sudo" privileges).

This is typically OS creation install user, but it can be any user with full "sudo" privileges.

Don't use the actual "root" user.

Install Required Packages as shown below.

> sudo apt-get install subversion dkms quilt debhelper

Download latest SCST source code as shown below.

> cd ~/Downloads

> svn checkout svn://svn.code.sf.net/p/scst/svn/trunk scst-latest

Determine the version of the latest SCST source code.

Rename scst-latest to numeric version as shown below 

(just has to be numeric not necessarily accurate)

> mv scst-latest scst-3.3.0

Download, unzip, and move-rename this scst-3.x-debian github archive as shown below.

> wget https://github.com/gstanden/scst-3.x-debian/archive/master.zip

> unzip master.zip

> mv scst-3.x-debian-master scst-3.3.0/debian

Cleanup directories (optional only if necessary).  For a new install they won't exist.

> sudo rm -rf /usr/src/scst-3.3.0/

> sudo rm -rf /var/lib/dkms/scst/3.3.0/dsc/

Create the required directories as shown below.

> sudo mkdir -p /usr/src/scst-3.3.0/

> sudo mkdir -p /var/lib/dkms/scst/3.3.0/dsc/

Copy the dkms.conf to the /usr/src/scst-3.3.0 directory as shown below.

> sudo cp scst-3.3.0/debian/dkms.conf  /usr/src/scst-3.3.0/dkms.conf

Add SCST to dkms as shown below.

> sudo dkms add -m scst -v 3.3.0

Copy Source Code to /usr/src/scst-3.3.0 as shown below.

> cd ~/Downloads/scst-3.3.0/

> sudo cp -a . /usr/src/scst-3.3.0/.

Run mkdsc command as shown below.

> sudo dkms mkdsc -m scst -v 3.3.0 --source-only

Create source archive and move to /usr/src/scst-3.3.0 as shown below.

> sudo tar -xzf /var/lib/dkms/scst/3.3.0/dsc/scst-dkms_3.3.0.tar.gz -C /usr/src/scst-3.3.0

> sudo mv /usr/src/scst-3.3.0/scst-dkms-3.3.0 /usr/src/scst-3.3.0/scst-dkms-mkdsc

Change to /usr/src/scst-3.3.0 Directory as shown below.

> cd /usr/src/scst-3.3.0/

Build the SCST DKMS Packages as shown below.

> sudo fakeroot debian/rules clean

> sudo fakeroot debian/rules binary

Change Directory one level up and inspect new packages as shown below.

> cd ..

> ls -lrt *.deb

Sizes of the Packages Approximate Expected Sizes as shown below.

> ubuntu@zesty-dkms:/usr/src$ ls -lrt *.deb

> -rw-r--r-- 1 root root  65606 Jul 28 22:58 iscsi-scst_3.3.0_amd64.deb

> -rw-r--r-- 1 root root  32564 Jul 28 22:58 scst-fileio-tgt_3.3.0_amd64.deb

> -rw-r--r-- 1 root root  47780 Jul 28 22:58 scstadmin_3.3.0_amd64.deb

> -rw-r--r-- 1 root root 758162 Jul 28 22:58 scst-dkms_3.3.0_amd64.deb

> ubuntu@zesty-dkms:/usr/src$ 

Set ScstRelease Variable as shown below.

> ScstRelease=3.3.0

> echo $ScstRelease

Remove SCST from DKMS as shown below.

> sudo dkms remove scst/3.3.0 --all

> sudo rm -rf /var/lib/dkms/scst

Install the SCST DKMS Packages as shown below (IN THIS ORDER - ORDER MATTERS!)

> sudo dpkg -D2 -i /usr/src/scst-dkms_"$ScstRelease"_amd64.deb

> sudo dpkg -D2 -i /usr/src/iscsi-scst_"$ScstRelease"_amd64.deb

> sudo dpkg -D2 -i /usr/src/scstadmin_"$ScstRelease"_amd64.deb

> sudo dpkg -D2 -i /usr/src/scst-fileio-tgt_"$ScstRelease"_amd64.deb










