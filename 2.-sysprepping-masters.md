In order to use labbuildr-hyperv, Masters for the operating System Need to be deployed.
the Masters make use of a run-once command, that kicks in the labbuildr customization.
Since download of the ISO is faster then the download of a Full Blown VHDX, here is the Process to create a Master

###Install Server2016 ( TP3 or TP4 ) as a Gen2 VM in Hyper-V   
Create a new vm in hyper-v Manager 
  
![hv_newvm](https://github.com/bottkars/training/blob/master/blob/hv_newvm.png)   
Select a Location for the master that fits your Need ( we will copy over the vhd to labbuildr later )   
![hv_location](https://github.com/bottkars/training/blob/master/blob/hv_location.png)

Specify the VM to be a Gen2 VM  
![hv_gen2](https://github.com/bottkars/training/blob/master/blob/hv_gen2.png)
Set Memory to your Needs, the more the better for sysprep.  
Specify the VHDname to fit the Master Name ( eg. 2016TP4.vhdx )
![hv_vhdname](https://github.com/bottkars/training/blob/master/blob/hv_vhdname.png)
Select the Operating System to be installed from an bootable Image  and Specify the path to the ISO file   
![hv_bootableimage](https://github.com/bottkars/training/blob/master/blob/hv_bootableimage.png)power on the vm and install Windows with Standards, use Windows Server with Desktop Experience  
![hv_desktopexperience](https://github.com/bottkars/training/blob/master/blob/hv_desktopexperience.png)
#### Sysprepping after Install   

After installation of the OS has finished, sign on to the machine and asign an ip address that can connect to your hyper-v host internal ip address ( internal vSwitch ).

![hv_masterip](https://github.com/bottkars/training/blob/master/blob/hv_masterip.png)  
once configured, connect to the unc path of your hyper-v host   
![hv_unc](https://github.com/bottkars/training/blob/master/blob/hv_unc.png)   
enter your network credentials for your _labbuildr- user  
![hv_unccredentials](https://github.com/bottkars/training/blob/master/blob/hv_unccredentials.png)   

Navigate to the sysprep Folder in the unc path. right click on prepare.ps1 to run with powershell
This will create a Sysprepped Image with Default "en-Us" locale Settings.   

![hv_sysprep](https://github.com/bottkars/training/blob/master/blob/hv_sysprep.png)   
if you want to have other Keyboard/locale Settings ( e.g. German ) start the  script from commandline:     
![hv_sysprepde](https://github.com/bottkars/training/blob/master/blob/hv_sysprepde.png)    
Wait for sysprep to be finished:
![hv_syspreprun](https://github.com/bottkars/training/blob/master/blob/hv_syspreprun.png)   

###copying the master

Once your machine has finished sysprep and is powered og, copy the vhdx file over to your labbuildr_hyperv
![hv_masterlocation](https://github.com/bottkars/training/blob/master/blob/hv_masterlocation.png) 
the naming convention is [labbuildr-hyperv]_\master\master.vhdx_ , wher _master_ is the Name of the supported masters in labbuild-hyper-v ````Powershell get-help .\build-hvlab -Parameter master ````
   
![hv_master](https://github.com/bottkars/training/blob/master/blob/hv_master.png)  

