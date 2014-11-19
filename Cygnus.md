# Cygnus Flume connector

<em>WORK IN PROGRESS</em>

In order to publish in CKAN using Orion Context Broker the cygnus plugin for Flume connector is needed.

## Introduction

A plugin for Flume that provides the connection between Orion Context Broker and CKAN (and others).

## Java environment

<pre>
acs@bitboy:~/devel/fiware/cygnus$ java -version
java version "1.7.0_65"
OpenJDK Runtime Environment (IcedTea 2.5.3) (7u71-2.5.3-0ubuntu0.14.04.1)
OpenJDK Server VM (build 24.65-b04, mixed mode)
acs@bitboy:~/devel/fiware/cygnus$ mvn --version
Apache Maven 2.2.1 (rdebian-14)
Java version: 1.7.0_65
Java home: /usr/lib/jvm/java-7-openjdk-i386/jre
</pre>

According to doc we should have Java 1.6.0 and Maven 3.2.1. But with this versions it works also.

## Apache Flume

<pre>
acs@bitboy:~/devel/fiware/cygnus$ wget http://www.eu.apache.org/dist/flume/1.4.0/apache-flume-1.4.0-bin.tar.gz
acs@bitboy:~/devel/fiware/cygnus$ tar xfz apache-flume-1.4.0-bin.tar.gz 
acs@bitboy:~/devel/fiware/cygnus$ mv apache-flume-1.4.0-bin APACHE_FLUME_HOME
acs@bitboy:~/devel/fiware/cygnus$ mkdir -p APACHE_FLUME_HOME/plugins.d/cygnus/
acs@bitboy:~/devel/fiware/cygnus$ mkdir APACHE_FLUME_HOME/plugins.d/cygnus/lib
acs@bitboy:~/devel/fiware/cygnus$ mkdir APACHE_FLUME_HOME/plugins.d/cygnus/libext
</pre>

## FIWARE Connectors

<pre>
acs@bitboy:~/devel/fiware/cygnus$ git clone https://github.com/telefonicaid/fiware-connectors.git
acs@bitboy:~/devel/fiware/cygnus$ cd fiware-connectors/flume/
acs@bitboy:~/devel/fiware/cygnus/fiware-connectors/flume$ mvn clean compile exec:exec assembly:single
....
[INFO] last_git_commit.txt already added, skipping
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 38 seconds
[INFO] Finished at: Tue Nov 18 18:14:53 CET 2014
[INFO] Final Memory: 46M/384M
[INFO] ------------------------------------------------------------------------
acs@bitboy:~/devel/fiware/cygnus/fiware-connectors/flume$ cp target/cygnus-0.5.1-jar-with-dependencies.jar ../../APACHE_FLUME_HOME/plugins.d/cygnus/lib
</pre>

Nice guide, [minor issue](https://github.com/telefonicaid/fiware-connectors/issues/259)

## OrionCKANSink dependencies

<pre>
acs@bitboy:~/devel/fiware/cygnus/fiware-connectors/flume$ cp /home/acs/.m2/repository/com/googlecode/json-simple/json-simple/1.1/json-simple-1.1.jar ../../APACHE_FLUME_HOME/plugins.d/cygnus/libext/
</pre>

## Cygnus config

 * HTTPSource
 * OrionRestHandler
 * MemoryChannel

The config is a pretty large file. Probably we will need to tune it a of. Check:

 * Organization
 * CKAN host and Auth Token

<pre>
acs@bitboy:~/devel/fiware/cygnus/fiware-connectors$ cp flume/conf/cygnus.conf.template ../APACHE_FLUME_HOME/conf/cygnus.conf
acs@bitboy:~/devel/fiware/cygnus/fiware-connectors$ vi ../APACHE_FLUME_HOME/conf/cygnus.conf
...
# The next tree fields set the sources, sinks and channels used by Cygnus.
cygnusagent.sources = http-source
cygnusagent.sinks = hdfs-sink mysql-sink ckan-sink
cygnusagent.channels = hdfs-channel mysql-channel ckan-channel
...
# ============================================
# OrionCKANSink configuration
# channel name from where to read notification events
cygnusagent.sinks.ckan-sink.channel = ckan-channel
# sink class, must not be changed
cygnusagent.sinks.ckan-sink.type = es.tid.fiware.fiwareconnectors.cygnus.sinks.OrionCKANSink
# the CKAN API key to use
cygnusagent.sinks.ckan-sink.api_key = ckanapikey
# the FQDN/IP address for the CKAN API endpoint
cygnusagent.sinks.ckan-sink.ckan_host = demo.ckan.org
# the port for the CKAN API endpoint
cygnusagent.sinks.ckan-sink.ckan_port = 80
# the dasaset (i.e. package) name to use within the organization. Must be purely lowercase alphanumeric (ascii)
# characters plus "-" and "_" acording to CKAN limitations. The default_dataset is prefixed by organization name
# to ensure uniqueness (see http://stackoverflow.com/questions/24203808/is-it-possible-to-create-packages-with-the-same-name-in-different-organizations)
cygnusagent.sinks.ckan-sink.default_dataset = mydataset
# Orion URL used to compose the resource URL with the convenience operation URL to query it
cygnusagent.sinks.ckan-sink.orion_url = http://localhost:1026
# how the attributes are stored, either per row either per column (row, column)
cygnusagent.sinks.ckan-sink.attr_persistence = row
...
</pre>

## Starting Flume

<pre>
acs@bitboy:~/devel/fiware/cygnus$ APACHE_FLUME_HOME/bin/flume-ng agent --conf APACHE_FLUME_HOME/conf -f APACHE_FLUME_HOME/conf/cygnus.conf -n cygnusagent -Dflume.root.logger=INFO,console
...
</pre>

Nice, it seems it is running correctly!

## Connecting Flume to Orion

## Connecting Flume to our CKAN provider