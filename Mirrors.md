AxOS have it own mirrorlist. These are already set in AxOS 2.5.8 or more. But you will find here how to configure the mirrors on a older version (or in every Arch based distro)
____________________________________
**1- preparing pacman.conf**

The first step is to edit Pacman config file. This file is stocked in /etc directory. 

`nano /etc/pacman.conf`

In this file, you will find some lines that looks like that:

* `[core]`
* `Include = /etc/pacman.d/mirrorlist`

All you have to do is to add this in the file:

* `[axos]`
* `Server = https://levraiardox.github.io/AxMirrors/$arch`

Then save ans quit this file.

***2- Refreshing Pacman***

Next step is to refresh Pacman mirrors with this command :
`sudo pacman -Sy`
If 'axos' appears without errors, then it is ok

____________________________________

If everything is done, then congratulations, you added AxOS's mirrors to your machine :+1: 

