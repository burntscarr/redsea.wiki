# Downloading redsea
## 01 - Install Git:
### Windows:
Go to https://git-scm.com/download/win and follow the instructions to install Git in the CMD.
### Linux:
`sudo apt install git-all`
### MacOS:
MacOS is pre-built with Git installed as of MacOS 10.9.

## 02 - Clone redsea and Activate the Settings File
### Windows:
1. Open Command Prompt (hold the Windows Logo Key and press R to open the run prompt, and type "cmd" then press enter)
1. Type `cd [path to the folder you want to install redsea in]' and press enter. The folder must exist on your system, and on Windows you can drag the folder from File Explorer into Command Prompt instead of typing the path.
1. Type `git clone https://github.com/burntscarr/redsea` and press enter.
1. Type `cd redsea` and press enter.
1. Type `rem config\settings.example.py config\settings.py` and press enter. This will activate the settings/config file.

### Linux & MacOS
1. Open your Terminal.
1. Type `cd [path to the folder you want to install redsea in]' and press enter. The folder must exist on your system, and on MacOS/GUI-based Linux you can drag the folder from Finder/Linux File Manager into Terminal instead of typing the path.
1. Type `git clone https://github.com/burntscarr/redsea` and press enter.
1. Type `cd redsea` and press enter.
1. Type `mv config/settings.example.py config/settings.py` and press enter. This will activate the settings/config file.

### Alternative Method
[Download the redsea master.zip file](https://github.com/burntscarr/redsea/archive/refs/heads/master.zip) and unzip/unarchive/copy the contents from it to somewhere on your system. Then find the config folder, and rename the settings.example.py file to settings.py

You will still need to use a terminal to actually *run* redsea.

## 03 - Install redsea
## Linux:
Run these commands:
```shell
sudo apt update
sudo apt install python3 ffmpeg
cd [the folder you downloaded redsea in]
cd redsea
pip install -r requirements.txt
```


## MacOS:
If you have not installed HomeBrew for MacOS, you will need to do so by running this command in Terminal: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

Then you can continue with these commands:
```shell
brew install python 
brew install ffmpeg
cd [the folder you downloaded redsea in]
cd redsea
pip3 install -r requirements.txt
```


## Windows:
Unfortunately, Windows requires a lot of separate installation.
1. Download [ffmpeg](https://github.com/BtbN/FFmpeg-Builds/releases).
1. Unzip/unarchive/copy the contents of `fmpeg-nX.X-XX-XXXXXXXX-win64-gpl-X.X.zip` inside of `C:\Program Files\ffmpeg\`
1. Open Control Panel and go to `System and Security > System > Advanced system settings > Environment Variables ...`
1. In the Environment Variables window, click the `Path` row under the `Variable` column, then click `Edit..`
1. Click on `New` inside the `Edit environment variable` window and paste `C:\Program Files\ffmpeg\bin\`
1. Now install a stable Python 3.6+release from https://www.python.org/downloads/windows/ and remember to install the right x64 or x86 according to your PC. Make sure to check the box `Add Python 3.6 to the PATH`!

Once all of that is finished you can finally open Command Prompt and:
```shell
cd [the folder you downloaded redsea in]
cd redsea
pip install -r requirements.txt
```


# Updating redsea
Users who are used to using Git can easily do an update of existing code while ignoring the downloads folder and sessions files so they aren't altered by doing:
```shell
cd [Folder you downloaded/cloned redsea into]
cd redsea
git pull
pip3 install -r requirements.txt
```

Note: Sometimes an update to the layout of the settings file can occur. This will end up making any existing `settings.py` file not work and you'll notice a new settings.example.py file that has the new layout that you'll need to edit. This is extremely rare and you shouldn't need to worry about it.