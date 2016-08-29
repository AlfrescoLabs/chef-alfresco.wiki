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

The only fully functional HTTP endpoint is by default [http://localhost:8800](https://localhost:8800)

- [http://localhost:9000](http://localhost:9000) (haproxy)
- [http://localhost:8070/alfresco](http://localhost:8070/alfresco) (tomcat-alfresco)
- [http://localhost:8081/share](http://localhost:8081/share) (tomcat-share)
- [http://localhost:8090/solr](http://localhost:8090/solr) (tomcat-solr)
- [http://localhost:8060/activiti](http://localhost:8060/activiti) (activiti)

Access to the admin console is via (http://localhost/alfresco/)[http://localhost/alfresco] and then Alfresco Administration Console.

#### Guest Addition error (Vagrant Only)

If you have issues installing the VM Guest Additions, run the following command

```
sudo ln -s /usr/include/ /lib/modules/3.10.0-123.el7.x86_64/build/
```