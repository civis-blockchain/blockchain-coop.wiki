## Release SSM

*  Define version
```
VERSION_SSM=0.4.3
```

*  Prepare git tag
```
git tag -a v${VERSION_SSM} -m "${VERSION_SSM} version"
git checkout ${VERSION_SSM}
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
```

*  Prepare git tag
```
git tag -a v${VERSION_COOP} -m "${VERSION_COOP} version"
git checkout ${VERSION_COOP}
```

* Build, tag as latest version and push docker images
```
make build tag-latest push -e VERSION=${VERSION_COOP}
```
* Push git tag

```
git push origin ${VERSION_COOP}
```
