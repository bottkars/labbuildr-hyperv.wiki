### Welcome to the labbuildr-hyperv wiki!  
#### About
labbuildr-hyperv is currently under developement / Transformation from labbuildr ( classic )
it Shares the same scripts for creating Infra Servicess and users ( AD, DNS etc.),deploying apps in the VM´s, and some common Parameters
labbuildr-hyperv creates and customize new vm´s using hyperv powershell commands.
the customization is done by using [labbuildr-scripts](https://github.com/bottkars/labbuildr-scripts) to install Environments like Exchange, SharePoint, Storage Spaces ...
follow the steps in the wiki to install, prepare and run labbuildr for hyperv.

#### Requirements
* Windows 8.1 / Server2012R2 Minimum with Hyper-V Role installed or your machine Windows 10 is currently tested for compatibility
* a sysprepped source vhdx with Windows Server 2012R2 or Server2016 [see more in sysprepping masters]


#### Components
it makes use of the following components   
* labbuildr-scripts, common deployment scripts for in Guest
* labtools, Common Tools/function used by labbuildr for Downloads, zip Management etc.
* labbuildr-hyperv, the master Script with spoecific functions for hyper-v

![hv_labbuildr](https://github.com/bottkars/training/blob/master/blob/hv_labbuildr.png)   


