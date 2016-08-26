### Prerequisites

Our testing system uses the following technologies:
sing
 - [Kitchen Test](http://kitchen.ci/)
 - [Serverspec](http://serverspec.org/)
 - [Foodcritic](http://www.foodcritic.io/)

To install them, just type `bundle` from the root folder of the project.

### Prepare the environment

We currently support 2 platforms: Vagrant and Docker.

To use Vagrant, install:
 - [Vagrant](https://www.vagrantup.com/)
 - [VirtualBox](https://www.virtualbox.org/)
 
To use Docker, install:
 - [Docker](https://www.docker.com/)

Depending on the platform of your choice, you can fire a complete test suite by running:

```
bundle exec rake integration:#{platform}[#{suite},#{action}]
```

where:
 - platform is either `vagrant` or `docker`
 - suite is the name of your kitchen suite (e.g. `community` )
 - action is the name of your kitchen action
   - `converge` will fire up a local alfresco instance. (localhost for docker, 192.168.33.23 by default for vagrant)
   - `verify` will launch test on an existing instance
   - `test` will fire up the machine, launch the test then destroy the instance created
   - `login` will permit you to enter inside the created instance

**warning**: [oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh) doesn't read well rake requests. To solve this problem, wrap the command in quotation marks, like this:

```
bundle exec rake 'integration:#{platform}[#{suite},#{action}]'
```

### Test workflow

Test setup is largely left to personal preference.
However, this is the test flow that we use internally.

 1. Fork and Create a new branch from develop
 2. Fire up a local alfresco instance ( `bundle exec rake integration:docker[community, converge]` )
 3. Run the existing tests, to be sure that you are working on a clean slate ( `bundle exec rake integration:docker[community, verify]` )
 4. Write your tests first (under test//integration/#{suite_name}, then your features in Chef
 5. Run converge again (to bring the new changes to the existing environment)
 6. Run kitchen-test to see if the tests are passing
 7. Repeat steps from 4 to 6 up until you are satisfied with your result
 8. Destroy your local instance ( `bundle exec rake integration:docker[community, converge]` )
 9. Run [Foodcritic](http://www.foodcritic.io/) either by typing the following in the project root folder:
   - foodcritic . 
   - bundle exec rake
 10. Push your results to your local repo
 11. Make a pull request against Alfresco/develop

All pull requests needs to go to develop, any pull directly to master will be automatically turned down
  