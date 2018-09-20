## 1. Setup board

```bash
apt update
apt upgrade
```

Download the GPU libraries: [LINK](https://developer.artik.io/downloads/qt-ubuntu-64bit/download)

```bash
dpkg -i libdrm*.deb
apt install -f
dpkg -i opengl-es-mali-utgard-wayland_7.0-2.1_arm64.deb
apt-get install -f
apt-get install libharfbuzz0b
apt-get install *libinput
apt-get install -f
```

**Do NOT install Qt from the downloaded archive, we'll install a more complete package afterwards**

Create a file 'kms.json' in your root directory to hold the configuration parameters:

```json
{
  "device": "/dev/dri/card0",
  "hwcursor": false,
  "outputs": [
    {
    "name": "LVDS1",
    "mode": "1024x600"
    },
    {
    "name": "UNKNOWN1",
    "mode": "1080x1920"
    },
    {
    "name": "HDMI1",
    "mode": "1920x1080"
    }
  ]
}
```

Add these lines to your /etc/profile or other start-up batch file to point Qt to the right parameters. Use the path you chose above for 'kms.json' and then reload it.

```
export QT_QPA_PLATFORM=eglfs
export QT_QPA_EGLFS_KMS_CONFIG=~/kms.json
```

Download [qt5.9.2_full_inst_os3.0.0_plat-x64-xplat-arm64](http://www.rushup.tech/files/qt5.9.2_full_inst_os3.0.0_plat-x64-xplat-arm64.tar.gz) on your HOST PC and then copy it to your board.

It contains full set of qt libraries, including charts and controls.

```bash
mkdir -p /usr/local/qt5
tar xf ~/qt5_inst.tar.gz -C /usr/local/qt5
echo /usr/local/qt5/lib | tee /etc/ld.so.conf.d/01-qt5.conf
ldconfig
rm ~/qt5_inst.tar.gz
```

Unzipped size is around 500MB, you can reduce it by removing the *examples* folder.

## 2. Setup PC (Ubuntu 16.04 LTS 64bit) - Method 1 (qmake)

### Install Qt

Download Qt from [LINK](https://www.qt.io/)

Select the OpenSource version and select Qt5.9.2 during the installation.

### Install Compiler

```bash
apt-get update
sudo apt install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu gdb-multiarch
```

### Copy sysroot to you PC or do a remote mount

```bash
sudo apt-get install sshfs
mkdir -p ~/artik710_sysroot_remote
sshfs root@{board_ip}:/ ~/artik710_sysroot_remote
```

### Unzip qt_inst locally

```bash
tar xf ~/qt5_inst.tar.gz -C ~/qt_inst
sudo qmake ~/qt_inst/bin/qmake --set QT_INSTALL_PREFIX <absolute_path_to_qt_inst>
sudo qmake ~/qt_inst/bin/qmake --set QT_HOST_PREFIX <absolute_path_to_qt_inst>
sudo qmake ~/qt_inst/bin/qmake --set QT_SYSROOT <absolute_path_to_artik710_sysroot>
```

### Create a Custom Qt Kit

- Devices->Add Devices


Select "Generic Linux Device" and insert the ip address of your board named "Artik710"

- Options->Build&Run->Debugger


Check that gdb-multiarch are detected, if not add it manually.

[[/cross-compile-qt5-res/img4.PNG]]

- Options->Build&Run->Compiler


Check that GCC arm64 and G++ arm64 are detected, if not add them manually.

[[/cross-compile-qt5-res/img3.PNG]]

- Options->Build&Run->Qt Version

Add manually the qmake file at ~/qt5/artik710_sysroot_remote

[[/cross-compile-qt5-res/img2.PNG]]


- Options->Build&Run->Kits

Add a new kit with the following configuration:

[[/cross-compile-qt5-res/img1.PNG]]

- Create now a new Qt Quick project.

Select **Artik710** and both **Desktop GCC 64bit** as targets.

On Project->Artik710->Run->Run enviroment add the following:

QT_QPA_EGLFS_KMS_CONFIG {kms.json location}

[[/cross-compile-qt5-res/img5.PNG]]

You can now deploy your project remotely on Artik710 or on your Desktop sharing the same source code.

[[/cross-compile-qt5-res/img6.PNG]]

## 2. Setup PC (Generic Linux) - Method 2 (cmake)

### Install Qt

Download Qt from [LINK](https://www.qt.io/)

Select the OpenSource version and select Qt5.9.2 during the installation.

### Install Compiler and CMake

```bash
apt-get update
sudo apt install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu gdb-multiarch cmake
```

### Copy sysroot to you PC or do a remote mount

```bash
sudo apt-get install sshfs
mkdir -p ~/artik710_sysroot_remote
sshfs root@{board_ip}:/ ~/artik710_sysroot_remote
```

### Create a Custom Qt Kit

- Devices->Add Devices

Select "Generic Linux Device" and insert the ip address of your board named "Artik710-Cmake"

- Options->Build&Run->Debugger

Check that gdb-multiarch are detected, if not add it manually.

[[/cross-compile-qt5-res/img4.PNG]]

- Options->Build&Run->Compiler

Check that GCC arm64 and G++ arm64 are detected, if not add them manually.

[[/cross-compile-qt5-res/img3.PNG]]

- Options->Build&Run->CMake

Check that Cmake is detected, if not add it manually.

[[/cross-compile-qt5-res/cmake.PNG]]

- Options->Build&Run->Kits

Add a new kit with the following configuration:

[[/cross-compile-qt5-res/cmake_conf.PNG]]

Now change "Cmake Configuration" by clicking "Change" button, like this:

```
CMAKE_CXX_COMPILER:STRING=%{Compiler:Executable:Cxx}
CMAKE_C_COMPILER:STRING=%{Compiler:Executable:C}
CMAKE_DEVICE:STRING=ARTIK710
CMAKE_SYSROOT:STRING=<sysroot_path>
```

- Download example project [HERE](https://raw.githubusercontent.com/wiki/rushup/kitra530/cross-compile-qt5-res/QtCmakeExample.tar.gz)

- Select File->Open Project->CMakeList.txt

- Select **Artik710-CMake** and both **Desktop GCC 64bit** as targets.

On Project->Artik710->Run->Run enviroment add the following:

QT_QPA_EGLFS_KMS_CONFIG {kms.json location}

[[/cross-compile-qt5-res/img5.PNG]]

You can now deploy your project remotely on Artik710 or on your Desktop sharing the same source code.

[[/cross-compile-qt5-res/img6.PNG]]

## Common issues

**GL_LIBS UNDEFINED during Cmake run**

Check the sysroot under /usr/lib/aarch-64-linux-gnu/mesa-egl.

It must contain Egl.so and GLESv2.so, if not some mesa package wasn't installed.

Try

`apt-get install *mesa*es2*`
