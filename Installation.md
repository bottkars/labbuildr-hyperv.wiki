#### About
labbuildr-hyperv is currently under developement / Transformation from labbuildr ( classic )
this mean it Shares the same scripts for creating Infra Servicess and users ( AD, DNS etc.),deploying apps in the VM´s, and some common Parameters


#### Requirements
* Windows 8.1 / Server2012R2 Minimum with Hyper-V Role installed or your machine Windows 10 is currently tested for compatibility
* a sysprepped source vhdx with Windows Server 2012R2 or Server2016 [see more in sysprepping masters]


#### Components
it makes use of the following components   
* labbuildr-scripts, common deployment scripts for in Guest
* labtools, Common Tools/function used by labbuildr for Downloads, zip Management etc.
* labbuildr-hyperv, the master Script with spoecific functions for hyper-v


i created a small installer script that can be downloaded from the gist [bottkars/install-labbuildrhyperv.ps1 ](https://gist.github.com/bottkars/ab8e8665ae7c3a6e3c36)   
it installs all 3 components in the installpath

expand the file and righr click "run with powershell"  



when finished, there is a new Icon on your Desktop for labbuildr-hyperv 
![desktop](https://github.com/bottkars/training/blob/master/blob/desktop.png).

If you want to select a differnt install location, you Need to run the installer from a Powershell Session
simply run 
````Powershell
.\install-labbuildrhyperv.ps1 
````
you can select a different install Location with _-Installpath C:\labbuildr-hyperv_