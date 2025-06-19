# Ermis Mobile Flutter Client Setup Guide

Setting up Flutter, - and to be more precise - the Android SDK and an Android Emulator is a pain the ass. Hence/Consequently, I decided to compose a simple setup guide for Flutter and the Android SDK - as well as an Android Emulator to accompany the latter -, to make setup more practical.

## Clone Repository
```bash 
git clone https://github.com/Koukobin/Ermis.git
```

## Install Flutter

```bash 
sudo apt update
sudo apt upgrade

sudo apt-get update -y && sudo apt-get upgrade -y;
sudo apt-get install -y curl git unzip xz-utils zip libglu1-mesa

sudo apt-get install libc6:amd64 libstdc++6:amd64 lib32z1 libbz2-1.0:amd64

wget https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.27.0-stable.tar.xz
tar xf flutter_linux_3.27.0-stable.tar.xz

# Subsequently add Flutter to the Bash PATH
echo 'export PATH="$PATH:$HOME/flutter/bin"' >> ~/.bashrc
source ~/.bashrc

sudo chown -R $(whoami):$(whoami) /opt/flutter

flutter --version
flutter doctor

sudo apt install clang
sudo apt install ninja-build

```

## Install Android SDK
Download Android SDK Command-Line Tools

You can download the latest version of the Android SDK Command-Line Tools from the official Android Developer website:

- Go to Android SDK Downloads (https://developer.android.com/studio).
- Scroll down to the "Command line tools only" section and download the appropriate version for Linux.


```bash
mkdir -p ~/Android/Sdk/cmdline-tools
mv ~/Downloads/commandlinetools-linux-11076708_latest.zip Android/Sdk/cmdline-tools/

# Add `cmdline-tools` to Bash PATH
echo 'export ANDROID_HOME=$HOME/Android/Sdk' >> ~/.bashrc
echo 'export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin' >> ~/.bashrc
source ~/.bashrc

# Hover to `cmdline-tools` folder and extract the zip file
cd $ANDROID_HOME/cmdline-tools/latest/bin

Create folder `latest`
mkdir latest 
mv `whatever-name-it-is`
cd latest/
unzip `whatever-name-it-is`
```

## Install Android emulator

```bash
sdkmanager "emulator"
sdkmanager "platform-tools"
sdkmanager "tools"
sdkmanager "platforms;android-33"

sdkmanager "system-images;android-33;google_apis;x86_64"
avdmanager create avd -n MyEmulator -k "system-images;android-33;google_apis;x86_64" --device "pixel"
```

## Debute Android emulator

```bash
emulator -avd MyEmulator
```
OR (Personally, I have found that the following command yields better overall performance and responsiveness)
```bash
emulator -avd MyEmulator     -no-snapshot-load     -no-boot-anim     -gpu host     -memory 4096     -accel on
```

# Run App
Navigate to the top of the flutter project and execute the following from the command line:

```bash
# First execute `./build.sh` to ensure built is updated correctly.
./build.sh

# Finally, start app
flutter run
``` 