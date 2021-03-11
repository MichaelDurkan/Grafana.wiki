-	OK, so now the fun starts. We’re going to go to the official Grafana Documentation (link here) which tells us that we need to create a persistent storage volume for our container. If we don’t do this, all of our data will be lost every time the container shuts down. So we run this command:

![](https://user-images.githubusercontent.com/80047500/110804405-0ebebe00-8278-11eb-8eba-d57c3062f4cc.png)
 
-	So that’s created, but where is it located? Run this command to find out:

![](https://user-images.githubusercontent.com/80047500/110804497-2138f780-8278-11eb-9508-79c1fe0b3cef.png)
 
-	This tells us where the file location is. Now, we need to download the Grafana image from the docker hub. Run this command first to search for a list of Grafana images:

![](https://user-images.githubusercontent.com/80047500/110804587-3ada3f00-8278-11eb-8109-29d8a821bdb9.png) 

-	As we can see, there are a number of images available but we want to use the official one at the top of the list. So we run this command to pull the image:

![](https://user-images.githubusercontent.com/80047500/110804666-4c234b80-8278-11eb-8fd1-d15142808889.png)
 
-	This will take a few seconds to pull down. We run this command to confirm the image has downloaded:

![](https://user-images.githubusercontent.com/80047500/110804789-65c49300-8278-11eb-9364-830932b2bba7.png)
 
-	Now the image is downloaded and we have our storage volume ready to persist our data. Lets run the command and see what happens:

![](https://user-images.githubusercontent.com/80047500/110804875-7aa12680-8278-11eb-815a-25931a0f833b.png)
 
-	So lets explain what we’ve done above – we use “docker run -d” to start the container in the background. We then use the “-p 3000:3000” to make the container available on port 3000. We then use “-v” to point at our persistent storage location that we created, and finally we use “grafana/grafana” to specify the image we want to use.

-	So, the IP of my Ubuntu Server is 10.210.239.186. Lets see if we can browse to 10.210.239.186:3000 ….. 

![](https://user-images.githubusercontent.com/80047500/110804962-94426e00-8278-11eb-9d56-0745b7a9d393.png)
 
-	Well hello there beautiful ….. the default username/password is admin/admin, and you will be prompted to change this at first login to something more secure

-	So thats it, we're done right? Wrong .. we now have Grafana running, but now we need to create a DataSource. Thats coming up in the next section!