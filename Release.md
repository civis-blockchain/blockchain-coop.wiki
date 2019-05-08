## Release SSM

*  Define version
```
VERSION_SSM=0.4.3
TAG_SSM=v${VERSION_SSM}
```

*  Prepare git tag
```
git tag -a ${TAG_SSM} -m "${VERSION_SSM} version"
git checkout ${TAG_SSM}
```

* Build, tag as latest version and push docker images
```
make build tag-latest push -e VERSION=${VERSION_SSM}
```

* Push git tag
```
git push origin ${VERSION_SSM}
```

## Release COOP

*  Define version
```
VERSION_COOP=0.5.0
TAG_COOP=v${VERSION_COOP}
```

*  Prepare git tag
```
git tag -a ${TAG_COOP} -m "${VERSION_COOP} version"
git checkout ${TAG_COOP}
```

* Build, tag as latest version and push docker images
```
make build tag-latest push -e VERSION=${VERSION_COOP}
```
* Push git tag

```
git push origin ${VERSION_COOP}
```
