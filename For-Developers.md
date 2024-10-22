# How to build Miria

## Android

1, Install [Flutter SDK](https://docs.flutter.dev/get-started/install) and [Android Studio](https://developer.android.com/studio)

> Android Studio can replaced with `cmdline-tools`.

2, Clone Miria repo

```shell
git clone https://github.com/shiosyakeyakini-info/miria.git
```

3, Get & Update Plugins

```shell
cd miria
flutter pub get
```

4, Run build

```shell
flutter build apk --debug --no-tree-shake-icons
```

Output dir: `<miria>/build/app/outputs/flutter-apk/`

## Linux

### Dependencies

```
Build dependencies:
  - Ubuntu 20.04 ~ 24.04: libsecret-1-dev libmpv-dev
Install dependencies:
  - Ubuntu 20.04 & 22.04: libsecret-1-0 libmpv1
  - Ubuntu 24.04: libsecret-1-0 libmpv2
```

### Build

1, Install [`fvm`](https://fvm.app/documentation/getting-started/installation#pub) and [Flutter Development tools](https://docs.flutter.dev/get-started/install/linux/desktop#development-tools)

```shell
sudo apt-get update -y && sudo apt-get upgrade -y;
sudo apt-get install -y \
      curl git unzip xz-utils \
      zip libglu1-mesa \
      clang cmake git \
      ninja-build pkg-config \
      libgtk-3-dev liblzma-dev \
      libstdc++-12-dev
curl -fsSL https://fvm.app/install.sh | bash

```

2, Install dependencies

```shell
sudo apt update && sudo apt upgrade 
sudo apt install libsecret-1-dev libmpv-dev
```

3, Clone Miria repo

```shell
git clone https://github.com/shiosyakeyakini-info/miria.git
```

4, Setup Flutter SDK and Plugins

```shell
cd miria
fvm install --setup
fvm flutter pub get
```

5, Run build

```shell
fvm flutter build linux
```

Output dir: `<miria>/build/linux/x64/release/bundle/`

#### Snap package

> [!NOTE]
> Support from [v2](https://github.com/shiosyakeyakini-info/miria/issues/572). See [#256](https://github.com/shiosyakeyakini-info/miria/pull/256).

1, Install LXD and snapcraft

```shell
sudo snap install --classic snapcraft
sudo snap install lxd
sudo usermod -a -G lxd $USER
# reboot
lxd init --minimal
```

2, Clean Flutter plugins

```shell
fvm flutter clean
```

3, Run snapcraft

```shell
snapcraft
```

Output dir: `<miria>/`