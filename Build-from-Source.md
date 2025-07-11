# Introduction

The following steps will build the project.
* If you’ve already [created a Python virtual environment](https://github.com/SubRighteous/audio-share-linux-gui/wiki/Build-from-Source#make-an-python-virtual-environment-and-activate) and [installed dependencies](https://github.com/SubRighteous/audio-share-linux-gui/wiki/Build-from-Source#install-dependencies), you can skip directly to [Run build.sh](https://github.com/SubRighteous/audio-share-linux-gui/wiki/Build-from-Source#run-buildsh).

These steps assume that you have already cloned the project.
# Build Steps
### Go to the project directory
```bash
cd audio-share-linux-gui-main
```
### Download the latest version of as-cmd 
Download the `as-cmd` executable from https://github.com/mkckr0/audio-share/releases
```bash
wget https://github.com/mkckr0/audio-share/releases/download/v0.3.4/audio-share-server-cmd-linux.tar.gz
```
### Extract to the `src` folder
```bash
tar -xf audio-share-server-cmd-linux.tar.gz --strip-components 2
```
Move `as-cmd` to the `src` folder
```bash
mv as-cmd ./src/as-cmd
```
### Make an python virtual environment and Activate
```bash
python -m venv .venv
```
Activate the virtual environment
```bash
source .venv/bin/activate
```
### Install dependencies
```bash
pip install -r requirements.txt
```
### Run build.sh
```bash
./build.sh
```
After running build.sh, the script will use `nuitka` (with sudo) to build the project. Then the script will prompt the user if they want to create the .desktop file for the application. If you choose yes, it will generate a .desktop file at the project root and ask if you want to move it to the `~./.local/share/applications/` folder.
