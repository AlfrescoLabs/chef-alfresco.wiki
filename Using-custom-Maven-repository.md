Using custom Maven repository
---
You can configure your own Maven repository:
- Create `test/integration/data_bags/maven_repos/mymvnrepo.json`:
```
{
  "id":"mymvnrepo",
  "url": "http://mymvnrepo.com/nexus/content/groups/public",
  "username":"myuser",
  "password":"mypwd"
}
```