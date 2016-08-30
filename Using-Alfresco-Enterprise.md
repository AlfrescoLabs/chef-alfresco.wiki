Using Alfresco Enterprise
---
In order to configure access to Alfresco private repository, you need to use your customer credentials (same login as https://artifacts.alfresco.com); just set the following variables and kitchen command:
```
export NEXUS_USERNAME=myuser
export NEXUS_PASSWORD=mypwd
bundle exec rake 'integration:docker[community,converge]'
```

Alternatively, you can use databags, check [other.json.example](test/integration/data_bags/maven_repos/other.json.example)
