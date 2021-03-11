I’m going to use Ubuntu Server 20.04 LTS as my Docker Host. This will be installed as a VM on Hyper-V. There are a few things you need to know for the configuration:
-	Ubuntu can be installed as either a Gen1 or Gen2 VM on Hyper-V. For the purposes of this demo, I’ll be using Gen2.
-	Once the VM has been provisioned, you need to turn off Secure Boot, as shown here

![](https://user-images.githubusercontent.com/80047500/110793697-d6fe4900-826c-11eb-9298-a9d4e8a4b69d.png)
 
-	Start the VM, and you will be prompted to start the install. 

![](https://user-images.githubusercontent.com/80047500/110793866-057c2400-826d-11eb-96f2-60865e8038ca.png)
 
-	The screen then goes black as it runs the integrity check of the iso

![](https://user-images.githubusercontent.com/80047500/110793991-2775a680-826d-11eb-8be7-1fed1a6c79e8.png)
 
-	Select your language…..

![](https://user-images.githubusercontent.com/80047500/110794058-3b210d00-826d-11eb-8e26-b211e2c576cb.png)
 
-	…..Keyboard layout …… 

![](https://user-images.githubusercontent.com/80047500/110794385-9bb04a00-826d-11eb-82a3-27113f3d6442.png)
 
-	Next, add your Network Information. You can also choose to “Continue without network” if you wish

![](https://user-images.githubusercontent.com/80047500/110794496-b97daf00-826d-11eb-92dc-72b5cd218fa5.png)
 
-	You then get the option to enter a Proxy Address if you need to:

![](https://user-images.githubusercontent.com/80047500/110794622-d87c4100-826d-11eb-93a3-93287b00f385.png)
 
-	And then an Ubuntu Archive Mirror – this can be left as default

![](https://user-images.githubusercontent.com/80047500/110794741-f6e23c80-826d-11eb-9707-fc17028aa7ec.png)

-	Next, we have the Guided Storage Configuration Screen. You can choose to take up the entire disk as default, or else go for a custom storage layout. A wise man once told me that its better to keep your boot, swap, var and root on different partitions. So in this case, I’m going to pick “Custom storage layout”:

![](https://user-images.githubusercontent.com/80047500/110792429-4b37ed00-826b-11eb-98ba-ad5b14129344.png)
 
-	On the next screen, you need to create your volume groups for boot/swap/var/root. As shown below, I go for the following:

* boot – 1GB
* swap – 2GB
* var – 40GB
* root – whatever is left over

![](https://user-images.githubusercontent.com/80047500/110792566-7d494f00-826b-11eb-8cd4-4f00c334ab0c.png)
 
-	Next, you get into Profile setup screen

![](https://user-images.githubusercontent.com/80047500/110792807-c1d4ea80-826b-11eb-8bce-b51371f19975.png)
 
-	Next, you are prompted to install OpenSSH to allow remote access.

![](https://user-images.githubusercontent.com/80047500/110792899-e03ae600-826b-11eb-9f3c-189a131b28f0.png) 

-	Next, we get to choose to install additional “popular” software. In this case, I’m choosing to install docker as we will need it later to run our Grafana container instance:

![](https://user-images.githubusercontent.com/80047500/110792971-fb0d5a80-826b-11eb-8533-51cfe00d20c2.png)
 
-	And finally, we’re installing!! Keep looking at the top where it will say “Install Complete”. You can then reboot.

![](https://user-images.githubusercontent.com/80047500/110793121-2d1ebc80-826c-11eb-9ffa-9858fb28e2e3.png)
 
-	And we’re in!! As you can see, there are 23 updates that can be installed.

![](https://user-images.githubusercontent.com/80047500/110793204-4162b980-826c-11eb-90c7-51a27fec7953.png)
 
-	So lets run the command and see what’s there:

![](https://user-images.githubusercontent.com/80047500/110793372-73741b80-826c-11eb-853e-2d64bf7ef9e9.png)
 
-	All looks good, so lets run the command to upgrade all:

![](https://user-images.githubusercontent.com/80047500/110793467-8edf2680-826c-11eb-8175-5d94a09245aa.png)
 
-	The updates will complete, and this will also install Docker as we had requested during the initial setup. Lets check to make sure its there by running “sudo docker version”:

![](https://user-images.githubusercontent.com/80047500/110793549-a6b6aa80-826c-11eb-94d5-5219da228531.png)
 
