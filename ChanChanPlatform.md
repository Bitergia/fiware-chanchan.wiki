## ChanChan Platform: A vagrant image ready for you

In order to simplify all the bootstrap for using the different FIWARE Generic Enablers needed to create basic authenticated and authorized applications using Orion Context Broker, all the download, compile, deploy, configure and integration steps has been automated using scripts, so you just need to work developing your application.

## Creation scripts

All the scripts used to create the platform from a basic Ubuntu 14.04 and CentOS 6.5 image are located at:

https://github.com/Bitergia/fiware-chanchan/tree/master/vagrant/scripts

Start looking to [bootstrap.sh](https://github.com/Bitergia/fiware-chanchan/blob/master/vagrant/scripts/bootstrap.sh#L53) to understand the order and the scripts executed for each step.

## Configuring the platform

In order to adapt the platform to specific needs all the configuration is stored in a [single file](https://github.com/Bitergia/fiware-chanchan/blob/master/vagrant/scripts/variables.sh). It is only needed to fill the CKAN_API_KEY with the CKAN access token for your account. All the other configuration is optional and it is recommend not to modify it.

## Understanding howto use the Generic Enablers

ChanChan app is a web application based in angularjs which uses a gateway offering a REST API to access the different Generic Enablers (KeyRock and Orion).

[Read API Rest implementation](https://github.com/Bitergia/fiware-chanchan/blob/master/server/app.js#L35) for all the details. Main topics are covered next.

### How to authenticate users
* Getting and auth token
* Getting the access token

### How users are authorized
* Sending the commands to Orion PEP Proxy
* KeyPass checking

### Using Orion Context Broker
* Update a Context
* Subscribe to context changes

