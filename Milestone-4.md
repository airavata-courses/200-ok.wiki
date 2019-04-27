## Revised architecture diagram 

Please refer [Home](https://github.com/airavata-courses/200-ok/wiki)

## Task accomplished in this Milestone 4

*  OpenID Connect for Authentication
*  Setup HAProxy 
*  Setup Blue-Green deployment
*  Website Features
*  Maps and location functionality added

### OpenID Connect for Authentication

We used OpenID connect protocol for Authentication.  We used the OAuth2.0 service for authentication.


### Setting up HA proxy

We've set up the High Availablity Proxy application on an instance on a different network. 

Ha proxy stats:  http://149.165.170.90/haproxy?stats

### Setup Blue-Green deployment 
We have implemented a blue-green deployment. We have kept the TACC cluster as a backup and redirected all the requests to the IU service. HA-proxy does continuous health checkups and if the IU server is down, it redirects all the services to Tacc server till the container is up. Using Jenkins, every time there is a new version of the code deployed, we take the old version and deploy it on the TACC server. The new version is then deployed to the IU server. At any point in time, there are two versions of code running on the production. If the new version goes down or there are any errors we seamlessly reload the ha proxy to the server with the correct version. Seamless reload takes care that none of the requests are dropped.



### Revamp the website for additional information along with Landing Page

To improve the user experience, we have added maps for the locations on our website.

## Improvements from Project 3

* We have integrated Google Location autocomplete API for adding new garages
* We have added maps to our website.
* We have improved scalability and availability. We have decreased the downtime significantly.

## Steps to run the project
 
You can test this system either using the Dashboard or by applying a service file:

### Dashboard
* Jenkins Server: http://149.165.169.93:8080 

* Please request on the issue to add access to check the Kubernetes container.

* In order to test Blue-Green deployment for frontend, perform the following steps:
  *  Visit [ha proxy status](http://149.165.170.90/haproxy?stats)
  *  Make some changes in [index page](https://github.com/airavata-courses/200-ok/blob/develop/html_frontend/index.html)
  *  You will be able to check the changes after the couple of seconds.
  *  Now, go to IU jetstream and pause the 200_ok_k8_new_security-1 server. You can check the stats on haproxy server if the deployment is down and tacc is up 
  *  Now revisit the [UI URL](http://js-170-90.jetstream-cloud.org) You can see that the old version is restored.
 