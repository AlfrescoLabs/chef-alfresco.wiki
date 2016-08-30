<img align="left" src="chef-alfresco-logo.png" alt="Chef Alfresco Logo" title="Chef Alfresco Logo"/>

[![Build Status](https://travis-ci.org/Alfresco/chef-alfresco.svg)](https://travis-ci.org/Alfresco/chef-alfresco)

chef-alfresco is a Chef cookbook that provides a modular, configurable and extensible way to install an Alfresco node/stack; `alfresco::default` parses `node['alfresco']['components']` and includes other `alfresco::*` recipes accordingly.

It is tested on Centos 7.x and Ubuntu 14.04 (soon on Centos 6.7)

To know more about attribute definition and overriding, check [CHEF-ATTRIBUTES.md](CHEF-ATTRIBUTES.md)
To get a list of packaged installed, their sources and versions, check [PACKAGES.md](PACKAGES.md)

[Graph of cookbooks dependencies](http://berksgraph.tolleiv.de/grph?1453651870699#2016-01-24-6ead5d913f1442303236b555f017a1afebc4a4ec.js)

### Where to start?

- If you want to set up a local environment , check out [this guide](https://github.com/Alfresco/chef-alfresco/wiki/Create-a-local-alfresco-environment) 
- If you want to get you hands dirty with developing and testing [this page can help you out](https://github.com/Alfresco/chef-alfresco/wiki/How-to-test) 
- If you want more explanation on what chef-alfresco install [check out this page](https://github.com/Alfresco/chef-alfresco/wiki/Alfresco-Components) 

