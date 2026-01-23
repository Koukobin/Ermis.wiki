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

cd /opt/

sudo wget https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.29.0-stable.tar.xz
sudo tar xf flutter_linux_3.29.0-stable.tar.xz
sudo rm -r  flutter_linux_3.29.0-stable.tar.xz

# Subsequently add Flutter to the Bash PATH
echo '' >> ~/.bashrc
echo '' >> ~/.bashrc
echo '# Flutter' >> ~/.bashrc
echo 'export PATH=/opt/flutter/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

sudo chown -R $(whoami):$(whoami) /opt/flutter

flutter --version
flutter doctor

# Optional: configure for Linux app development
sudo apt install clang
sudo apt install ninja-build
apt install cmake
apt install libgtk-3-dev
```
> **Optional:** Upgrade Flutter to latest version:
>
> ```bash
> flutter upgrade
> ```
>
> **Note:** If you encounter the following error: `/usr/bin/env: ‘bash\r’: No such file or directory`  
>
> Run these commands to fix it using `dos2unix`:
>
> ```bash
> sudo apt install dos2unix
> dos2unix /opt/flutter/bin/flutter
> find /opt/flutter/bin -type f -exec dos2unix {} +
> ```
>
> Alternatively, if you don't want to install or use `dos2unix`, run:
> ```bash
> sed -i 's/\r$//' /opt/flutter/bin/flutter
> find /opt/flutter/bin -type f -exec sed -i 's/\r$//' {} +
> ```

## Install Android SDK
Download the Android SDK Command-Line Tools.

> [!TIP]
> You can download the latest version of the Android SDK Command-Line Tools from the official Android Developer website:
>
> - Go to Android SDK Downloads (https://developer.android.com/studio).
> - Scroll down to the "Command line tools only" section and download the appropriate version for Linux.

```bash
mkdir -p ~/Android/Sdk/
mv ~/Downloads/`commandlinetools-linux-NUMBER_latest.zip` ~/Android/Sdk/

# Add Android SDK to Bash PATH
echo '' >> ~/.bashrc
echo '' >> ~/.bashrc
echo '# Android SDK' >> ~/.bashrc
echo 'export ANDROID_HOME=$HOME/Android/Sdk' >> ~/.bashrc
echo 'export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin' >> ~/.bashrc
echo 'export PATH=$HOME/Android/Sdk/emulator:$PATH' >> ~/.bashrc
source ~/.bashrc

# Hover to $ANDROID_HOME folder and extract the `cmdline-tools` zip file
cd $ANDROID_HOME/
unzip `commandlinetools-linux-NUMBER_latest.zip`

# Hover to `cmdline-tools` directory, and proceed with moving all contents into a 'latest' subfolder,
# which is essential for the Android SDK to correctly locate and use the command-line tools (Ι truly 
# want to know what luminary university graduate came up with this prerequisite).
cd cmdline-tools
mkdir latest

shopt -s extglob     # Enable extended globbing
mv !(latest) latest/ # Move everything into `latest` excluding itself
shopt -u extglob     # Optionally disable extended globbing afterwards
```
## Install Java21

```bash
sudo apt install openjdk-21-jdk # Crucial to install this version to ensure it is compatible with Gradle version used in Flutter project
```

## Install Android emulator

```bash
sdkmanager "emulator"
sdkmanager "platform-tools"
sdkmanager "tools"
sdkmanager "platforms;android-35"

sdkmanager "system-images;android-35;google_apis;x86_64"
avdmanager create avd -n Android_15_Emulator -k "system-images;android-35;google_apis;x86_64" --device "pixel"
```

## Debute Android emulator

```bash
emulator -avd Android_15_Emulator
```
OR (Personally, I have found that the following command yields better overall performance and responsiveness)
```bash
emulator -avd Android_15_Emulator     -no-snapshot-load     -no-boot-anim     -gpu host     -memory 4096     -accel on
```

# Run App
Navigate to the top of the flutter project and execute the following from the command line:

```bash
# First execute `./build.sh` to ensure built is updated correctly.
./build.sh

# Finally, start app
flutter run
```

> [!NOTE]
> **Note:** If you encounter "filename too long" errors, you may have to move the ermis_client flutter app into a non-encrypted partition.  
> More information regarding this issue [here](https://github.com/flutter/flutter/issues/138748) and [here](https://stackoverflow.com/questions/77511262/cant-run-flutter-project-on-emulator-filename-too-long-error/77518558).
>