  * For downloading extra module(s) see [SFSget wiki](https://github.com/DebianDog/SFSget/wiki/SFSget)  
(or create one yourself by using apt2sfs, Menu > Module Tools > Apt2Sfs)   
   
**Important:** Make sure to have the latest [sfsload](http://debiandog.github.io/Jessie/i386/Packages/Included/sfsload_1.0.3_i386.deb) package installed (version 1.0.3 or higher (some bugs fixed))  
See more here: [Changes and fixes for SFS loading and creating (dec 2016)](https://github.com/DebianDog/SFSget/blob/master/Changes%20and%20fixes%20for%20SFS%20loading%20and%20creating%20(dec%202016).md)   
Use Synaptic or from terminal:   
```
apt-get update
apt-get install sfsload
```     

### There are several ways to load a module:   
* **Place them in your 'live' folder** (where the main 01-filesystem.squashfs is located)   
And the module will be loaded every boot (this is only for a frugal install, not when booting from CD)      
![pic2](https://github.com/DebianDog/SFSget/blob/master/screenshots/module_in_live.png?raw=true)   
      
* **Activate 'on the fly'** through right-click menu in filemanager.   
Note: the module must be located on an actual storage e.g. on /mnt/sda1  
(there will be error message when loading from e.g. /root/Downloads)  
Then the program should be in the menu (see bottom of screenshot below)  
Use "Activate module (safe mode)" (no overwrite) if you don't want any files being overwritten.   
Unload the module by right-click menu > Deactivate module   
**To use from the commandline:**   
##### Activate:   
```
loadmodule -a /path/to/module.squashfs
```   
##### Activate safe mode, no overwrite:   
 ```
loadmodule -ano /path/to/module.squashfs
```
##### Deactivate:
 ```
loadmodule -d /path/to/module.squashfs
```      
![pic2](https://github.com/DebianDog/SFSget/blob/master/screenshots/activate_module.png?raw=true)   
               
* **Drag and Drop a module** onto the 'SFSdrop' icon on the Desktop.   
A small 'Applications' window will appear from which you can run the program.
(the module will be unloaded when the window has been closed)   
**From commandline:**   
```
loadsfs /path/module.squashfs
```            
![pic2](https://github.com/DebianDog/SFSget/blob/master/screenshots/dropmodule.png?raw=true)   

* **Load-sfs-chroot**   Actually meant for a full install, but can be used for frugal install also.  
A chroot environment will be created using 'unionfs-fuse'.   
There will be no entry for the program in the Menu.     
In contrary to the right-click 'Activate' option (see above) a module **can** be loaded from the virtual filesystem, e.g. /root/module.squashfs      
Same window will appear as when Drag and Drop is used (see above) (the module will be unloaded when the window has been closed)   
**From commandline:**     
```
loadsfs-fuse /path/module.squashfs
```     
![pic2](https://github.com/DebianDog/SFSget/blob/master/screenshots/load-sfs-chrooted.png?raw=true)

**Note:** Currently it's not supported to load more than 7 modules in one session, this will be fixed in next ISO release (or I'll upload a new initrd1.xz with the fix and put a link here, don't know yet)   

But here's a workaround for that:   
Run in terminal:   
```	
for i in {8..63}; do if [ -e /dev/loop$i ]; then continue; fi; \
mknod /dev/loop$i b 7 $i; chown --reference=/dev/loop0 /dev/loop$i; \
chmod --reference=/dev/loop0 /dev/loop$i; done
````   
And you can load up to 64 modules.   
(can put the command in a script also, then to run at every login put it in /root/Startup (or adding to /etc/rc.local should work also, did't test though))   
   
	

