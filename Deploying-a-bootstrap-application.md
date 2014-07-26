This article will run you through deploying your boot strap application.

You have two modes of deployment, i will discuss them briefly below.

## 1) Deploy frontend and backend as a single application-

### Pros
* Simple deployment model, a single war file has all the artifacts for a running application
* A single J2EE complaint web server is needed to host the application

### Cons
* All static content is also server from the application server, this may affect performance
* Will not be able to reap benefits of caching and the like which dedicated web servers like Apache can provide 

### Suggested deployment environment
* Developer testing
* prototyping

## 2) Deploy frontend and backend as a separate applications

### Pros
* All static content can be deployed on a separate webserver, this will result in better performance
* Web servers like Apache can be configured with load balancing features to distribute traffic between multiple backend servers

### Cons
* Complicates deployement, need to configure a webserver in addition to a application server

### Suggested deployment environment
* Production
* Acceptance testing


## Getting bootstrap ready for deployment

### Deploying bootstrap as a single artifact suitable for developer testing and prototyping
Open command prompt and goto 
Goto into bootstrap\frontend
then run the below command

`grunt play:dev`

_Note that grunt will keep running it will monitor your frontend folder for changes and hot deploy them into the backend webapp folder to give you a seamless workflow for when you are developing the application, however for releases you can just hit Ctrl+Enter and end the command._

Your command prompt should look like the below

![play:dev](https://github.com/sudarshan89/bootstrap/blob/master/documentation/images/play_dev.PNG)

It creates and debuggable artifact from the frontend js application and puts it under bootstrap\backend\src\main\webapp 

The webapp folder should like the below, the WEB-INF folder remains untouched

![webapp](https://github.com/sudarshan89/bootstrap/blob/master/documentation/images/webapp.PNG)
After this you are ready to create the war
goto bootstrap\backend
and run
`mvn war:war`

Once you get the war just deploy it on your favorite J2EE complaint web server like tomcat, jetty

### Deploying bootstrap as separate frontend and backend applications

Goto into bootstrap\frontend
then run the below command

`grunt play:prod`

This will create a frontend\dist which looks like the below, you just need to copy this folder into your 
/var/www/bootstrap. The [bootstrap.conf]
(https://github.com/sudarshan89/bootstrap/blob/master/documentation/deployment/bootstrap.conf) has been configured to look at this location to serve out static content

![bootstrap webserver](https://github.com/sudarshan89/bootstrap/blob/master/documentation/images/bootstrap_ws.PNG)

Then add the [bootstrap.conf](https://github.com/sudarshan89/bootstrap/blob/master/documentation/deployment/bootstrap.conf) into `/etc/apache2/conf-enabled`

With this done we will be able to serve out our static content.

Now if we just deploy jetty and then copy the war into the webapps folder, we should be ready with a fully functional application.

Your webapps folder will look like the below

![](https://github.com/sudarshan89/bootstrap/blob/master/documentation/images/jetty_webapps.PNG)

Just remember to rename your war as ROOT as then jetty will not need you to add a context path on to it.

If you have come this far it means you have a single instance of jetty and a webserver running well, However many production deployments will want some level of load balancing this is pretty easy to get going as well, have a look at this [here](https://github.com/sudarshan89/bootstrap/wiki/Load-balancing-for-the-bootstrap-application) to have it setup

PS
If you are wondering about how to setup your server we have some help at hand [here](https://drive.google.com/file/d/0B10gG5ZI-9u1Q1o1REJoZ0lNQTA/edit?usp=sharing)