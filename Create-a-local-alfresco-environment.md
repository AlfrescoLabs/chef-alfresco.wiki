### Prerequisites

Our testing system uses the following technologies:

 - [Kitchen Test](http://kitchen.ci/)
 - [Serverspec](http://serverspec.org/)
 - [Foodcritic](http://www.foodcritic.io/)

To install them, just type `bundle` from the root folder of the project.

### Prepare the environment

We currently support 2 platforms: Vagrant and Docker.

##### For both platforms
  - [ChefDK](https://downloads.chef.io/chef-dk/)

##### Using Vagrant
  - [Vagrant](https://www.vagrantup.com/downloads.html)
  - [Virtualbox](https://www.virtualbox.org/wiki/downloads)
  - Make sure that `PATH=$HOME/.chefdk/gem/ruby/2.1.0/bin:/opt/chefdk/bin:/opt/chefdk/embedded/bin:$PATH`
  - Make sure that you have [SSH Keys configured in GitHub](https://help.github.com/articles/generating-ssh-keys/)

#### Using Docker
  - [Docker](https://www.docker.com/products/overview)


### Run the local environment

Depending on the platform of your choice, you can run a local environment by running:

```
bundle exec rake integration:#{platform}[community,converge]
```

Where platform is either `vagrant` or `docker` .

For more info on the usage of the rake tasks , check [our how to test chef-alfresco](https://github.com/Alfresco/chef-alfresco/wiki/How-to-test) guide.

#### Access
Depending on the platform of your choice, vagrant uses 192.168.33.23 , while docker uses localhost.

Service | Port | Docker | Vagrant
--- | --- | --- | ---
[Alfresco One](https://www.alfresco.com) / [Alfresco Community Edition](https://www.alfresco.com/community) | 80 | [Docker Alfresco](http://localhost) | [Vagrant Alfresco](http://192.168.33.23)
[HAProxy](http://www.haproxy.org/) Statistics Page | 9000 |  [Docker HAProxy](http://localhost:9000) _(not available)_ | [Vagrant HAProxy](http://192.168.33.23:9000) _(not available)_
[Apache Tomcat](https://tomcat.apache.org/) for Alfresco | 8070 | [Docker tomcat-alfresco](http://localhost:8070/alfresco) | [Vagrant tomcat-alfresco](http://192.168.33.23:8070/alfresco)
[Apache Tomcat](https://tomcat.apache.org/) for Alfresco Share | 8081 | [Docker tomcat-share](http://localhost:8081/share) | [Vagrant tomcat-share](http://192.168.33.23:8081/share)
[Apache Solr](https://lucene.apache.org/solr/) | 8090 | [Docker Apache Solr](http://localhost:8090/solr) | [Vagrant Apache Solr](http://192.168.33.23:8090/solr)
[Activiti](http://activiti.org/) | 8060 | [Docker Activiti](http://localhost:8060/activiti) _(not available)_  | [Vagrant Activiti](http://192.168.33.23:8060/activiti) _(not available)_

The only fully functional HTTP endpoint is by default Alfresco Community Edition on port 80. ([Docker](http://localhost) link. [Vagrant](http://192.168.33.23) link). The administration user is `admin` and the password is `admin`.

Access to the admin console is via [http://localhost/alfresco/](http://localhost/alfresco/) and then **Alfresco Administration Console** link.

#### Guest Addition error (Vagrant Only)

If you have issues installing the VM Guest Additions, run the following command

```
sudo ln -s /usr/include/ /lib/modules/3.10.0-123.el7.x86_64/build/
```
