# Verify
## This page explains how to verify the integrity of the tarball by making sure it has not been tampered with or corrupted.

### Requirements
```
sha256sum
OpenBattery-vX.X.tar.gz
sha256sum.txt
```

### Commands
```
sha256sum -c sha256sum.txt
```

### Expected result(if not, try again)
```
OpenBattery-vX.X.tar.gz: Success
```