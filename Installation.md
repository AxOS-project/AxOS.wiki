AxOS contains the calamares desktop installer. but some errors may be encountered after insallation. Here is a tutorial to verify the integrity of the autoconfigured files.

________________________________

**Is the ISO mounted ?**

First of all, we need to check if the iso is mounted in `/run/archiso/bootmnt`. for this, just check the existence of the `bootmnt/` folder. if there is no folder with this name, then you will have to mount the ISO manualy before installation : 

* `sudo mkdir /run/archiso/bootmnt`
* `sudo mount path/to/iso/ /run/media/bootmnt`.

You have to replace the `path/to/iso` with the path that contain the original AxOS's ISO (on your flash drive).

Now check the presence of the bootmnt folder and if there is something in. if there is, then cou can continue the installation.

Then, you need to check if the folder `/usr/locale/bin/alci-displaymanager-chech` exist. if there is no such file, then execute in terminal `touch /usr/local/bin/alci-displaymanager-check.sh`.

After that, no errors should appear in alci.