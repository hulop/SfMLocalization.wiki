To visualize the real time localization result, please run localization server and visualization server at the same time.  
Please run localization server and visualization server by following steps.

* Open "Visualize3D/WebContent/vis.html", and edit "SERVER_URL" to your localization server URL.
* Run localization server by typing following commands
* Run visualization server from Eclipse.

After running Tomcat server, open URL "http://localhost:8080/Visualize3D/vis.html". You need to input two GET parameters, "map" and "user". The URL will be like this.  
  
`http://localhost:8080/Visualize3D/vis.html?map=<map ID you want to visualize>&user=<user ID you want to visualize>`

If you also specify "demo" parameter as "true", html checkboxes will be hidden for demonstration mode. The URL will be like this.

`http://localhost:8080/Visualize3D/vis.html?map=<map ID you want to visualize>&user=<user ID you want to visualize>&demo=true`
