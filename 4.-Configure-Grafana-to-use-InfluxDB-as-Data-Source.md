-	So now we have our InfluxDB set up, we’re ready to configure it as a Data source in Grafana. So we log on to the Grafana console. Click the “Configuration” button (looks like a cog wheel) on the left hand panel, and select “Data Sources”

![](https://user-images.githubusercontent.com/80047500/110937831-dcba6400-832a-11eb-8ea4-0c35b9c2f5df.png)
 
-	This is the main config screen for the Grafana Instance. Click on “Add data source”

![](https://user-images.githubusercontent.com/80047500/110937884-f065ca80-832a-11eb-8cf3-12f400424e80.png)
 
-	Search for “influxdb”. Click on this and it will add it as a Data Source:
 
![](https://user-images.githubusercontent.com/80047500/110937929-01164080-832b-11eb-816f-3bf73b14f90e.png)

-	We are now in the screen for configuring our InfluxDB. Because I used the latest InfluxDB Container Image, we are using InfluxDB 2.0. So we configure the following options:

> Query Language – Flux (this is the new language in use for InfluxDB 2.0 and above. Older versions will still use InfluxQL).

> URL – this is the Address of our InfluxDB container instance. Don’t forget to specify the port as 8086.

> Access – This will always be Server

> Auth – No options needed here

![](https://user-images.githubusercontent.com/80047500/110937994-1ab78800-832b-11eb-8b01-3751a19b1763.png)
 
> Custom HTTP Headers – so this is needed. The Header needs to be called “Authorization”. The Value we use is “Token <UserID>”. This is not our “johnboy” user that was set up, but johnboy’s userid. This can be found in the Influx DB in the “Organization – About” screen

![](https://user-images.githubusercontent.com/80047500/110938320-97e2fd00-832b-11eb-9ae2-9fb1f75901d5.png) 

![](https://user-images.githubusercontent.com/80047500/110938386-b21cdb00-832b-11eb-9cef-c39efc3347cd.png)
 
-	Finally, we fill in our InfluxDB details:

> Organization – this is the name that we defined when setting up the datanase, in our case RND

> Token – This is the Token ID for the Organization (as shown in the screenshot above)

> Default Bucket – This is the bucket that you set up when setting up the database

-	Click on “Save & Test”. This should give you a message saying that it has found the buckets on the DB – this means you have a successful connection between Grafana and InfluxDB.

![](https://user-images.githubusercontent.com/80047500/110938600-045dfc00-832c-11eb-82be-38550094d63f.png)
 
-	Great, so now we have a working connection between Grafana and InfluxDB. So now we can start creating and importing Dashboards!