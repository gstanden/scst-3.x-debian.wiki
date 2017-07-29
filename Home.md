Welcome to the scst-3.x-debian wiki!

# Installation Steps

As Ubuntu install user (i.e. user with "sudo" privileges) do the following:

`cd ~/Downloads`
`svn checkout svn://svn.code.sf.net/p/scst/svn/trunk scst-latest`
`sudo rm -rf /usr/src/scst-3.3.0/`
`sudo rm -rf /var/lib/dkms/scst/3.3.0/dsc/`
`sudo mkdir -p /usr/src/scst-3.3.0/`
`sudo mkdir -p /var/lib/dkms/scst/3.3.0/dsc/`
`sudo cp scst-3.3.0/debian/dkms.conf  /usr/src/scst-3.3.0/dkms.conf`
`sudo dkms add -m scst -v 3.3.0`
`cd ~/Downloads/scst-3.3.0/`
`sudo cp -a . /usr/src/scst-3.3.0/.`
`sudo dkms mkdsc -m scst -v 3.3.0 --source-only`
`sudo tar -xzf /var/lib/dkms/scst/3.3.0/dsc/scst-dkms_3.3.0.tar.gz -C /usr/src/scst-3.3.0`
`sudo mv /usr/src/scst-3.3.0/scst-dkms-3.3.0 /usr/src/scst-3.3.0/scst-dkms-mkdsc`
`cd /usr/src/scst-3.3.0/`
`sudo fakeroot debian/rules clean`
`sudo fakeroot debian/rules binary`
`cd ..`
`ls -lrt *.deb`
`ScstRelease=3.3.0`
`echo $ScstRelease`
`sudo dpkg -D2 -i /usr/src/scst-dkms_"$ScstRelease"_amd64.deb`
`sudo dkms remove scst/3.3.0 --all`
`sudo dkms status | grep scst`
`sudo rm -rf /var/lib/dkms/scst`
`sudo dpkg -D2 -i /usr/src/scst-dkms_"$ScstRelease"_amd64.deb`
`sudo dpkg -D2 -i /usr/src/iscsi-scst_"$ScstRelease"_amd64.deb`
`sudo dpkg -D2 -i /usr/src/scstadmin_"$ScstRelease"_amd64.deb`
`sudo dpkg -D2 -i /usr/src/scst-fileio-tgt_"$ScstRelease"_amd64.deb`







