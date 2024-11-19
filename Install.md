# Install from Application Store

## 🍎iOS/iPadOS, macOS

**App Store**: https://apps.apple.com/jp/app/miria/id6449201469

## 🤖Android

**Google Play Store**: https://play.google.com/store/apps/details?id=info.shiosyakeyakini.miria

# Install Latest version

## 🍎iOS/iPadOS, macOS

**TestFlight**: https://testflight.apple.com/join/X6Q7pE98

## 🤖Android

You need to find `miria_<app version>.apk` from GitHub Release Assets.

**GitHub Release**: https://github.com/shiosyakeyakini-info/miria/releases

> [!TIP]
> Are you get bored to check new release? [Obtainium](https://obtainium.imranr.dev/) is recommended.
>
> [Get Miria on Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22info.shiosyakeyakini.miria%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fshiosyakeyakini-info%2Fmiria%22%2C%22author%22%3A%22shiosyakeyakini-info%22%2C%22name%22%3A%22miria%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3Atrue%2C%5C%22fallbackToOlderReleases%5C%22%3Atrue%2C%5C%22verifyLatestTag%5C%22%3Afalse%2C%5C%22dontSortReleasesList%5C%22%3Afalse%2C%5C%22releaseTitleAsVersion%5C%22%3Afalse%2C%5C%22trackOnly%5C%22%3Afalse%2C%5C%22versionDetection%5C%22%3Atrue%7D%22%2C%22overrideSource%22%3Anull%7D)

## 🪟Windows

You need to find `miria_<app version>_windows-x64.zip` or `miria-installer_<app version>_windows-x64.exe` from GitHub Release Assets.

**GitHub Release**: https://github.com/shiosyakeyakini-info/miria/releases

> [!NOTE]
> ARM64 version is not provided. Please build your-self.

## 🐧Linux

### Snap package
Snap packages are exist, but not uploaded to Snap Store. You need to find `miria_<app version>_amd64.snap` or `miria_<app version>_arm64.snap` from GitHub Release Assets.

**GitHub Release**: https://github.com/shiosyakeyakini-info/miria/releases

When you download Snap package file, you have to run following command in the directory that file exist:

```shell
sudo snap install --dangerous ./miria_<app version>_<architecture>.snap
```

### deb package
You need to find `miria_<app version>_amd64.deb` from GitHub Release Assets.

Supported Environment: Ubuntu 24.04+, amd64

**GitHub Release**: https://github.com/shiosyakeyakini-info/miria/releases

When you download deb package file, you have to run following command in the directory that file exist:

```shell
sudo apt install ./miria_<app version>_amd64.deb
```

> [!NOTE]
> Need other ways? You can build miria your-self. See [[For Developers#Linux]].
>
> Dependencies(ex: Ubuntu Noble): `libgtk-3-0, libblkid1, liblzma5, libsecret-1-0, libmpv2`