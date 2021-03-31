To replace dependency `github.com/OctopusDeploy/go-octopusdeploy/octopusdeploy` with `github.com/transactcampus/go-octopusdeploy/octopusdeploy` across all files:

```
find . -name '*.go' -print0 | xargs -0 sed -i "" "s/OctopusDeploy\/go-octopusdeploy/transactcampus\/go-octopusdeploy/g"
```