####getting started
Labbuildr uses a simple XML description of it´s lab Environment.

you can have multiple Installation of labbuildr representing different "virtual dc´s"
the XML description contains basig stuff like Network, AD Info, Switches, Gateways, VLANID´s etc

the XML file is comtaible with labbuildr  for VMware and allows for interop between both.  

start your first run by clicking on the labbuildr-hyperv Icon on your Desktop
![desktop](https://github.com/bottkars/training/blob/master/blob/desktop.png).
this open a labbuildr session with runAs admin privileges required for hyper-v 
the first Thing we now Need to do is configure a Switch

![vm-switch](https://github.com/bottkars/training/blob/master/blob/vm-switch.png).
####Switch 
in labbuildr i used the VMware vmnet to declare my Networking Information. i could create any unused vnet and adress it by it´s number.
in hyper-v, you are free to create any Network with differnt names and means by creating a new-vmswitch  
since i do not modify your vmswitch config, i creted a Switch Translation table to maintain compatibility with labbuildr calls
so first, get you vm Switches
````Powershell
Get-VMSwitch
````
if no Switch exists, crete a new internal Switch, eg:
````Powershell
New-VMSwitch -Name internal -SwitchType Internal
````


with the new vmswitch created, we no create a Translation to map internal to eg. vmnet3
````Powershell
Set-LABvmnet2hvswitch -VMnet vmnet3 -hvswitch internal
Get-LABSwitchDefaults


vmnet0 :
vmnet1 :
vmnet2 : internal
vmnet3 : internal
vmnet4 :
vmnet5 :
vmnet6 :
vmnet7 :
vmnet8 :

````

vmnet2hvswitch. 
check valid Inputs. 