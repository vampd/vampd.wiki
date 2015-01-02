### Code locally via an NFS share

Launch your vagrant machine:

    vagrant up

Mount the machine's NFS share:

You'll need NFS before you can mount an NFS share.  

Mac:  ?

Linux:

    sudo apt-get install nfs-common

Create a folder into which to mount the box's files:

    mkdir /[location-of-your-vampd-installation]/assets
    sudo mount 192.168.50.5:/assets /[location-of-your-vampd-installation]/assets


### Fire shell scripts off after milestones in site deployment (Script Hooks)

See more here:

https://github.com/vampd/drupal/wiki/Script-Hooks