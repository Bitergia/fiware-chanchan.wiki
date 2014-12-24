# CKAN

Comprehensive Knowledge Archive Network

http://ckan.org/features/

## From Context in Orion to OpenData in CKAN

The Context concept in Orion is modeled in CKAN as follows.

Organizations (and groups) have packages (datasets) in CKAN, with resources, the Context entities. Each resource (context entity) has a datastore in which the context entity attributes values are stored.

This is an example:

* Organization: http://demo.ckan.org/organization/bitergia
* Datasets: http://demo.ckan.org/user/bitergia
* Packages and resources: http://demo.ckan.org/dataset/santander_sound_level_meter
* [Datastore contents for a resource]( http://demo.ckan.org/dataset/santander_sound_level_meter/resource/4986d618-7484-490d-b859-c943edb66491)

## Using CKAN API for demo.ckan.org

Some nice scripts to [play with CKAN](https://github.com/telefonicaid/fiware-connectors/tree/master/resources/ckan-scripts) in order to create organizations and datastores.

But Cygnus CKAN will create automatically organizations, datasets and datastores in CKAN as needed.

## Creating an account in demo.ckan.org

You need to create an account in http://demo.ckan.org and then use these scripts to bootstrap you activity in CKAN.

In order to work with CKAN we need to create an organization. demo.ckan.org is using Liferay behind so the organizations concept is inside Liferay. A pretty nice mapping.

Once you have an account you can access your API key in: 

http://demo.ckan.org/user/username

at the top left.

Ok, let's create a basic org and get the API token to access the API.

## Create an organization

<pre>
acs@bitboy:~/devel/fiware/cygnus/fiware-connectors/resources/ckan-scripts$ ./create-package.sh "demo.ckan.org" "44f762b2-XXXXX" "org_name"
</pre>

## Create a package (dataset)

<pre>
acs@bitboy:~/devel/fiware/cygnus/fiware-connectors/resources/ckan-scripts$ ./create-package.sh "demo.ckan.org" "44f762b2-XXXXX" "bitergia" "bitergia_package1"
</pre>

## Create a resource (Appends a new resource to a datasets list of resources)

<pre>
acs@bitboy:~/devel/fiware/cygnus/fiware-connectors/resources/ckan-scripts$ ./create-resource.sh "demo.ckan.org" "44f762b2-XXXXX" "bitergia_package1" "bitergia_res1"
...
        "id": "dfbbc01c-0e6d-410f-b943-c348b3562da5",
...
</pre>

## Create a datastore

<pre>
acs@bitboy:~/devel/fiware/cygnus/fiware-connectors/resources/ckan-scripts$ ./create-datastore.sh "demo.ckan.org" "44f762b2-XXXXXX" "dfbbc01c-0e6d-410f-b943-c348b3562da5"
</pre>