# Release Checklist

## Testing

- [ ] Merge "next" to "master"
- [ ] Update version on "master"
- [ ] Update README.rd on "master"
- [ ] Update version on "next"
- [ ] Run exhaustive tests on "master"
- [ ] Build documentation
- [ ] Tag master
- [ ] Push to remote

## Anaconda Builds

- [ ] Pull request for IOOS channel
- [ ] Build/upload "next" for NESII/dev-ocgis from conda-recipes-esmf
- [ ] Build/upload any dependencies not in IOOS channel
- [ ] Tag conda-recipes-esmf

## Artifacts

- [ ] Draft release mail
- [ ] Update download link
- [ ] Upload documentation
- [ ] Send release mail
- [ ] Update GitHub milestones