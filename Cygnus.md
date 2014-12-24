# Cygnus Flume connector

<em>WORK IN PROGRESS</em>

## Introduction

A plugin for Flume that provides the connection between Orion Context Broker and CKAN (and others).

## Install process

[Scripts to install and configure](https://github.com/Bitergia/fiware-chanchan/tree/master/vagrant/scripts/cygnus)

## Cygnus config

In order to [configure cygnus](https://github.com/Bitergia/fiware-chanchan/blob/master/vagrant/scripts/cygnus/cygnus.conf) three components are used

* HTTPSource
* OrionRestHandler
* MemoryChannel

In chanchan config there are three of each: one for each organization (a,b) and one for publishing contents in santander CKAN organization.