# Release Checklist

## Testing

- [ ] Merge "next" to "master"
- [ ] Update version on "master"
- [ ] Update README.rd on "master"
- [ ] Update version on "next"
- [ ] Run exhaustive tests on "master"
- [ ] Upload test output to CoG
- [ ] Update Dockerfile
- [ ] Tag master
- [ ] Push to remote

## Documentation

- [ ] Check ReadTheDocs builds
- [ ] Update version requirements in "install.rst"
- [ ] Update download link in "install.rst"
- [ ] Update badges on master
- [ ] Update badges on next

## Anaconda Builds

- [ ] Pull request for IOOS channel
- [ ] Build/upload "next" for NESII/dev-ocgis from conda-esmf
- [ ] Build/upload any dependencies not in IOOS channel

## Artifacts

- [ ] Draft release mail
- [ ] Send release mail
- [ ] Update GitHub milestones