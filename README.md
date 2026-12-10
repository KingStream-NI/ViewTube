# ViewTube

Download the latest Android APK from [GitHub Releases](https://github.com/KingStream-NI/ViewTube/releases/latest).

## Release signing

Sign each new `ViewTube.apk` with the existing ViewTube Release key (keystore alias `viewtube`). Run `apksigner verify --print-certs ViewTube.apk` before publishing and check that the signer certificate SHA-256 digest is `3b266dc869204be9575f2d170aa2f5a9018d07294ff78c5f82b1f5f7ecbed38b`.

Keep the private keystore and its password out of the repository and release assets.
