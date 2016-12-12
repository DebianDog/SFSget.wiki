### 1) Using apt2sfs to create a new SFS-module   
     
Apt2sfs is a script that installs packages in a chroot environment, therefore it doesn't make any changes to the system.  
A working directory will be made on the root of chosen partition and named after the package(s) to install, and it will be used to create SFS-module     
 - Run Apt2sfs from Menu > Module Tools   
Select a partition e.g. sda1 for the working directory and type in one or more package names         
![apt2sfs_1](https://github.com/DebianDog/SFSget/raw/master/screenshots/apt2sfs_1.png)
     
- Installing...       
![apt2sfs_1](https://github.com/DebianDog/SFSget/raw/master/screenshots/apt2sfs_2.png)
- Choose compression type  
![apt2sfs_1](https://github.com/DebianDog/SFSget/raw/master/screenshots/apt2sfs_3.png)
- Creating SFS-module (.squashfs extension)  
![apt2sfs_1](https://github.com/DebianDog/SFSget/raw/master/screenshots/apt2sfs_4.png)
- Choose to remove working directory or not and... Done!   
![apt2sfs_1](https://github.com/DebianDog/SFSget/raw/master/screenshots/apt2sfs_5.png)  

### 2) Using Remastercow (create module from changes) to create a new SFS-module from changes made to the system
- Run 'Create Module from changes' from Menu > Module Tools   
Select a partition e.g. sda1, type working directory name and name of new created SFS-module  
![](https://github.com/DebianDog/SFSget/raw/master/screenshots/remastercow_1.png)
- Copying the changes to working directory   
![](https://github.com/DebianDog/SFSget/raw/master/screenshots/remastercow_3.png)  
- Choose compression type (at this point, if desired, you can make some changes manually in the working directory)  
![](https://github.com/DebianDog/SFSget/raw/master/screenshots/remastercow_2.png)   
- Creating SFS-module  
![](https://github.com/DebianDog/SFSget/raw/master/screenshots/remastercow_4.png)   
- Choose to remove working directory...
- Done!  





 
   
