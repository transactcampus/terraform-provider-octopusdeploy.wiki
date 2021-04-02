Merge with the official [repository](https://github.com/OctopusDeployLabs/terraform-provider-octopusdeploy):

```
git checkout master
git pull https://github.com/OctopusDeployLabs/terraform-provider-octopusdeploy.git master
git push
```

To replace `OctopusDeploy/go-octopusdeploy` go dependency with the custom `transactcampus/go-octopusdeploy` across all files (on Mac!):

```
git checkout master-transact
git merge origin/master --no-edit
find . -name '*.go' -print0 | xargs -0 sed -i "" "s/OctopusDeploy\/go-octopusdeploy/transactcampus\/go-octopusdeploy/g"
```