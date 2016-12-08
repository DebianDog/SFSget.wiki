  * First download module(s) see [SFSget wiki](https://github.com/DebianDog/SFSget/wiki/SFSget)  
(or create one yourself by using apt2sfs, Menu > Module Tools > Apt2Sfs)   

There are several ways to load a module:   
* Place them in your 'live' folder (where the main 01-filesystem.squashfs is located)   
And the module will be loaded every boot (this is only for a frugal install, not when booting from CD)      
![pic2](https://github.com/DebianDog/SFSget/blob/master/screenshots/module_in_live.png?raw=true)      
* Activate through right-click menu in filemanager.
Note: the module must be located on an actual storage e.g. on /mnt/sda1  
(there will be error message when loading from e.g. /root/Downloads)  
Then the program should be in the menu (see bottom of screenshot below)
![pic2](https://github.com/DebianDog/SFSget/blob/master/screenshots/activate_module.png?raw=true)      
* Drag and Drop a module onto the 'SFSdrop' icon on the Desktop.
A small 'Applications' window will appear from which you can run the program.
(the module will be unloaded when the window has been closed)      
![pic2](https://github.com/DebianDog/SFSget/blob/master/screenshots/dropmodule.png?raw=true)
* Load-sfs-chroot   Actually meant for a full install, but can be used for frugal install also.  
A chroot environment will be created using 'unionfs-fuse'.   
Same window will appear as when Drag and Drop is used (see above) (the module will be unloaded when the window has been closed)   
![pic2](https://github.com/DebianDog/SFSget/blob/master/screenshots/load-sfs-chrooted.png?raw=true)
