## Install all prerequisite tools

1. `sudo dnf groupinstall 'Development Tools'`
2. `sudo dnf install gcc`
3. `sudo dnf install g++`
4. `sudo dnf install make`
5. `sudo dnf install npm`
6. `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash`
7. `sudo dnf install git-lfs`
8. `sudo npm install --global yarn`

## Clone the Signal-Desktop repository

Next, you'll need to clone the active Signal-Desktop repository from signalapp on Github to a local file on your computer:

* `git clone https://github.com/signalapp/Signal-Desktop.git ~/.gitware/Signal-Desktop`

From there, navigate to the folder where you saved your local copy of the Signal-Desktop repository.  In my example above, we saved it to ~/.gitware/Signal-Desktop:

* `cd ~/.gitware/Signal-Desktop`

## Modify package.json

Since Signal only officially supports Debian-based Linux distributions, their code is set up to create a .deb package by default.  We'll need to change that behavior so it creates an Appimage instead to allow you to run it on Fedora.

1. Open the "package.json" file in the root directory of your local copy of Signal-Desktop (~/.gitware/Signal-Desktop in my example)
2. Search for `"deb"` (for the current v5.36.0-beta.2 release of Signal, you'll find "deb" on line 388 immediately below the line with `"target": [`)
3. Update that "deb" to be `"Appimage"`

Ignore the second "deb" entry that is immediately followed by "depends" below the first "deb" entry you updated.  You only need to update the first instance of "deb" that comes immediately after the "target" line.  Again, when I was performing these steps for version 5.36.0-beta 2, the only instance of "deb" I had to update was on line 388.

## Build the package

git checkout tags/v5.36.0-beta.2

Need to check if actually needed: 
sudo dnf install python




***
Sources:

https://zngguvnf.org/2018-02-25--building-signal-from-source.html

https://github.com/michelamarie/fedora-signal/wiki/How-to-compile-Signal-Desktop-for-Fedora