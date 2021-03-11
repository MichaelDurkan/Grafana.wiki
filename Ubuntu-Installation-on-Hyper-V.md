I’m going to use Ubuntu Server 20.04 LTS as my Docker Host. This will be installed as a VM on Hyper-V. There are a few things you need to know for the configuration:
-	Ubuntu can be installed as either a Gen1 or Gen2 VM on Hyper-V. For the purposes of this demo, I’ll be using Gen2.
-	Once the VM has been provisioned, you need to turn off Secure Boot, as shown here
 
-	Start the VM, and you will be prompted to start the install. 
 
-	The screen then goes black as it runs the integrity check of the iso
 
-	Select your language…..
 
-	…..Keyboard layout …… 
 
-	Next, add your Network Information. You can also choose to “Continue without network” if you wish
 
-	You then get the option to enter a Proxy Address if you need to:
 
-	And then an Ubuntu Archive Mirror – this can be left as default
 

-	Next, we have the Guided Storage Configuration Screen. You can choose to take up the entire disk as default, or else go for a custom storage layout. A wise man once told me that its better to keep your boot, swap, var and root on different partitions. So in this case, I’m going to pick “Custom storage layout”:
 
-	On the next screen, you need to create your volume groups for boot/swap/var/root. As shown below, I go for the following:
o	boot – 1GB
o	swap – 2GB
o	var – 40GB
o	root – whatever is left over
 
-	Next, you get into Profile setup screen
 
-	Next, you are prompted to install OpenSSH to allow remote access.
 

-	Next, we get to choose to install additional “popular” software. In this case, I’m choosing to install docker as we will need it later to run our Grafana container instance:
 
-	And finally, we’re installing!! Keep looking at the top where it will say “Install Complete”. You can then reboot.
 
-	And we’re in!! As you can see, there are 23 updates that can be installed.
 
-	So lets run the command and see what’s there:
 
-	All looks good, so lets run the command to upgrade all:
 
-	The updates will complete, and this will also install Docker as we had requested during the initial setup. Lets check to make sure its there by running “sudo docker version”:
 
