## ChanChan Platform: A vagrant image ready for you

In order to simplify all the bootstrap for using the different FIWARE Generic Enablers needed to create basic authenticated and authorized applications using Orion Context Broker, all the download, compile, deploy, configure and integration steps has been automated using scripts, so you just need to work developing your application.

[Follow basic steps to build the vagrant image](https://github.com/Bitergia/fiware-chanchan/blob/master/README.md).

## Creation scripts

All the scripts used to create the platform from a basic Ubuntu 14.04 and CentOS 6.5 image are located at:

https://github.com/Bitergia/fiware-chanchan/tree/master/vagrant/scripts

Start looking to [bootstrap.sh](https://github.com/Bitergia/fiware-chanchan/blob/master/vagrant/scripts/bootstrap.sh#L53) to understand the order and the scripts executed for each step.

## Configuring the platform

In order to adapt the platform to specific needs all the configuration is stored in a [single file](https://github.com/Bitergia/fiware-chanchan/blob/master/vagrant/scripts/variables.sh). It is only needed to fill the CKAN_API_KEY with the CKAN access token for your account. All the other configuration is optional and it is recommend not to modify it.

## Understanding how to use the Generic Enablers

ChanChan app is a web application based in angularjs which uses a gateway offering a REST API to access the different Generic Enablers (KeyRock and Orion).

[Read API Rest implementation](https://github.com/Bitergia/fiware-chanchan/blob/master/server/app.js#L35) for all the details. Main topics are covered next.

It is recommend to watch the video tutorial to understand the flow, play with the real application working from a vagrant image created and then follow the code pointers.

### How to authenticate users
* Getting the [auth token](https://github.com/Bitergia/fiware-chanchan/blob/master/server/routes/filabs.js#L50)
* Getting the [access token](https://github.com/Bitergia/fiware-chanchan/blob/master/client/app/auth/auth.js#L36)
* Getting [user info including roles](https://github.com/Bitergia/fiware-chanchan/blob/master/client/app/auth/auth.js#L39)

### How users are authorized
* Sending the commands to [Orion PEP Proxy](https://github.com/Bitergia/fiware-chanchan/blob/master/server/routes/orion_pep.js#L121).
* Orion PEP will use 'fiware-service','fiware-servicepath' and 'x-auth-token' to get the roles for the user and will send the action to be performed with the roles to KeyPass.
* KeyPass will check the requested action against the user permitted actions derived from the user roles, and will authorize or not the operation.

### Using Orion Context Broker
* [Update a Context](https://github.com/Bitergia/fiware-chanchan/blob/master/server/routes/orion.js#L101) with the entities attributes values.
* [Subscribe to context changes to receive notifications] (https://github.com/Bitergia/fiware-chanchan/blob/master/server/routes/orion.js#L37).

### Using CKAN

There is [sample code](https://github.com/Bitergia/fiware-chanchan/blob/master/server/routes/ckan.js) on howto read organizations, organization details and resources details in order to build a basic CKAN browser in the web application to check the updates.
