<img align="left" src="https://github.com/Alfresco/chef-alfresco/blob/master/chef-alfresco-logo.png" alt="Chef Alfresco Logo" title="Chef Alfresco Logo"/>

chef-alfresco is a Chef cookbook that provides a modular, configurable and extensible way to install an Alfresco node/stack; `alfresco::default` parses `node['alfresco']['components']` and includes other `alfresco::*` recipes accordingly.

It is tested on Centos 7.x and Ubuntu 14.04 (soon on Centos 6.7)

To know more about attribute definition and overriding, check [CHEF-ATTRIBUTES.md](CHEF-ATTRIBUTES.md)
To get a list of packaged installed, their sources and versions, check [PACKAGES.md](PACKAGES.md)

### What it is

chef-alfresco is our installation solution for alfresco in a cloud environment.
Our main aim is to have all of our infrastructure described as code, leveraging the power of [Chef](https://www.chef.io/) to deliver repeatable, fast and idempotent environment.

### What is not

chef-alfresco is not a deployment system. It describe our infrastructure, it even create local environments, but *by itself*  doesn't deploy your Alfresco installation somewhere, it doesn't build immutable AMI or export a docker image.
To this end, chef-alfresco uses other tools, such as the [Software Provisioning Kit](https://github.com/alfresco/alfresco-spk) or [Chef Server](https://downloads.chef.io/chef-server/) - although those are not mandatory, and you may want to use any tool you like.


### Where to start?

- If you want to set up a local environment , check out [this guide](https://github.com/Alfresco/chef-alfresco/wiki/Create-a-local-alfresco-environment) 
- If you want to get you hands dirty with developing and testing [this page can help you out](https://github.com/Alfresco/chef-alfresco/wiki/How-to-test) 
- If you want more explanation on what chef-alfresco install [check out this page](https://github.com/Alfresco/chef-alfresco/wiki/Alfresco-Components) 

