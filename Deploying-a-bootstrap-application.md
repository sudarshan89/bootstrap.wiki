This article will run you through deploying your boot strap application.

You have two modes of deployment, i will discuss them briefly below.

## 1) Deploy frontend and backend as a single application

### Pros
* Simple deployment model, a single war file has all the artifacts for a running application
* A single J2EE complaint web server is needed to host the application

### Cons
* All static content is also server from the application server, this may affect performance
* Will not be able to reap benefits of caching and the like which dedicated web servers like Apache can provide 

### Suggested deployment environment
Developer testing
prototyping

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
Goto into bootstrap\frontend
and run

`grunt play:dev --force`


