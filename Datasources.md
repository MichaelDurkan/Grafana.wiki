-	Grafana supports many different back end datasources for your time series data. For the purposes of this guide, I’m going to use an InfluxDB, as this is the most common datasource. In keeping with what we have done so far, I’m going to keep using docker for hosting all elements of this solution. So, first things first, lets search for an InfluxDB image on the Docker Hub:

![](https://user-images.githubusercontent.com/80047500/110931236-ef7c6b00-8321-11eb-99b1-c0fa2285dba8.png)
 
-	Again, we are going to use the official one, so run this command to pull the image:

![](https://user-images.githubusercontent.com/80047500/110931372-13d84780-8322-11eb-9531-e5a3278ae200.png)
 
-	And to confirm, lets run “sudo docker images” to confirm:
 
![](https://user-images.githubusercontent.com/80047500/110931435-29e60800-8322-11eb-8716-bfa9e4392685.png)

-	At this point, we’re ready to run the image. But first, lets create another persistent storage area on the host for the InfluxDB image, just like we did for the Grafana one:

![](https://user-images.githubusercontent.com/80047500/110931504-3ff3c880-8322-11eb-953f-d23a6fe2e0df.png)
 
-	Again, lets run the command to find it and get the exact location:

![](https://user-images.githubusercontent.com/80047500/110931589-57cb4c80-8322-11eb-8f19-ef4e56c38221.png)
 
-	And this is what we need for our command to launch the container:

![](https://user-images.githubusercontent.com/80047500/110931641-69145900-8322-11eb-958d-8503c688c94b.png)
 
-	We’re running InfluxDB on port 8086 as this is its default. So now, lets check our 2 containers are running:

![](https://user-images.githubusercontent.com/80047500/110931724-80ebdd00-8322-11eb-88a4-83bb1b29f9e9.png)
 
-	OK great, so we have our 2 containers running. Now, we need to interact with the InfluxDB Container to create our database:

![](https://user-images.githubusercontent.com/80047500/110931809-99f48e00-8322-11eb-8217-af2b9a16d403.png)
 
-	This gives us an interactive session (docker exec -it) with the container (we’ve used the container ID “06e” from above to identify it) so we can configure it. Finally, we’ve asked for a bash session (/bin/bash) to run commands from. So now, lets create our database and set authentication. We run “influx setup” and step through the config:
 
![](https://user-images.githubusercontent.com/80047500/110931925-ba244d00-8322-11eb-9875-33241d0b549a.png) 

![](https://user-images.githubusercontent.com/80047500/110932002-cf997700-8322-11eb-96a8-fe869dacccbb.png)

-	So now, lets try to browse to the InfluxDB and log on using our “johnboy” credentials:

![](https://user-images.githubusercontent.com/80047500/110932075-e9d35500-8322-11eb-8377-7782a215fe51.png)

![](https://user-images.githubusercontent.com/80047500/110932144-ff487f00-8322-11eb-8589-fa1026009236.png) 
 
-	Great! So next up, we need to configure InfluxDB as a DataSource for Grafana.
