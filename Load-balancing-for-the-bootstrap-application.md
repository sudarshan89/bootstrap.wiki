Once you have the basic application running you might want to add [load balancing](http://en.wikipedia.org/wiki/Load_balancing_(computing)) to your application, this wiki will guide you through that process.

Load balancing typically involves the use of [sticky sessions](http://dev.fyicenter.com/Interview-Questions/JavaScript/What_does_the_term_sticky_session_mean_in_a_web_.html) so we will configure that as well.

* [bootstrap.conf](https://github.com/sudarshan89/bootstrap/blob/master/documentation/deployment/bootstrap.conf) is a working sample which uses load balancers may attention to how instead of urls the ProxyPass and ProxyReversePass directives use the cluster name


* The [jetty-web.xml](https://github.com/sudarshan89/bootstrap/blob/master/documentation/deployment/jetty-web.xml) is a Jetty configuration file that you can bundle with a specific web application. A sample configuration of how to configure it to persist sessions in the database has been shown in the linked file

* [jetty.xml](https://github.com/sudarshan89/bootstrap/blob/master/documentation/deployment/jetty.xml) is the default configuration file for Jetty, typically located at $JETTY_HOME/etc/jetty.xml. In this file right near the bottom of the file you will have a section describing the sessionIdManager which facilitates in storing sessions


If you choose to persist your sessions in the mysql database also include the [mysql-connector-java-5.1.29.jar](https://github.com/sudarshan89/bootstrap/blob/master/documentation/deployment/mysql-connector-java-5.1.29.jar) in the ${JETTY_HOME}/lib/ext directory

Also ensure that you have atleast [these](https://github.com/sudarshan89/bootstrap/blob/master/documentation/deployment/modules.txt) modules enabled in the apache server. I kept getting this [error](http://stackoverflow.com/questions/13094825/apache-load-balance) as I did not have the lbmethod_byrequests_module enabled