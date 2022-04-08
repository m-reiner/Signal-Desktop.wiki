## Intro

If you've never built Signal Desktop on your current install of Fedora, begin here!  If you're looking for how to upgrade the version of Signal Desktop you're running after previously building Signal Desktop on Fedora, check out my [How To: Upgrade Signal Desktop In Place on Fedora 35](https://github.com/m-reiner/Signal-Desktop/wiki/How-To:-Upgrade-Signal-Desktop-In-Place-on-Fedora-35).

## Install all prerequisite tools

1. `sudo dnf groupinstall 'Development Tools'`
2. `sudo dnf install g++`
3. `sudo dnf install npm`
4. `sudo dnf install git-lfs`
5. `sudo npm install --global yarn`
6. `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash`
7. Once everything above installs successfully, close out all instances of your terminal and then re-open it

## Clone the Signal-Desktop repository

Next, you'll need to clone the active Signal-Desktop repository from signalapp on Github to a local file on your computer:

* `git clone https://github.com/signalapp/Signal-Desktop.git ~/.gitware/Signal-Desktop`

From there, navigate to the folder where you saved your local copy of the Signal-Desktop repository and select the version you'd like to build.  In my example above, we saved the local copy/clone of the Signal project to ~/.gitware/Signal-Desktop:

* `cd ~/.gitware/Signal-Desktop`
* `git checkout tags/v5.36.0-beta.2` - this was the most recent build at the time this guide was written; feel free to use whatever is the current build when you're running through this guide.

## Modify package.json

Since Signal only officially supports Debian-based Linux distributions, their code is set up to create a .deb package by default.  We'll need to change that behavior so it creates an Appimage instead to allow you to run it on Fedora.

1. Open the "package.json" file in the root directory of your local copy of Signal-Desktop (~/.gitware/Signal-Desktop in my example)
2. Search for `"deb"` (for the current v5.36.0-beta.2 release of Signal, you'll find "deb" on line 388 immediately below the line with `"target": [`)
3. Update that "deb" to be `"Appimage"`

Ignore the second "deb" entry that is immediately followed by "depends" below the first "deb" entry you updated.  You only need to update the first instance of "deb" that comes immediately after the "target" line.  Again, when I was performing these steps for version 5.36.0-beta 2, the only instance of "deb" I had to update was on line 388.  When you're done, it should look something like this snippet:

```
      "target": [
        "Appimage"
      ],
      "icon": "build/icons/png"
    },
    "deb": {
      "depends": [
```

## Build the package

Now we have come to the part where we actually create the executable we'll be running on Fedora, the actual application.  While you're still in your local instance of Signal-Desktop, which would be `~/.gitware/Signal-Desktop` if you've been following my guide exactly, issue the following commands.  ****Allow each command to finish before proceeding to the next.****

Note: some of the commands, especially the Yarn ones, can take quite some time depending on the speed of your computer and the speed of your internet connection.

1. `nvm install`
2. `yarn install --frozen-lockfile`
3. `yarn generate`
4. `yarn build-release`

## Set up your new app

Provided all the steps in the previous section to build the package completed successfully, congratulations: you have a launch-able application now!  From your local copy of Signal-Desktop, you can find it by navigating to /release/linux-unpacked.  If you've been following my guide exactly, yours would be in `~/.gitware/Signal-Desktop/release/linux-unpacked/signal-desktop`.

Now, let's go ahead and make that a little more useful.  As things stand, you'd have to navigate to that file above each time you wanted to launch Signal from your Fedora desktop, and it lacks the pretty icon on top of that.  By setting up a few links, you can set your system up so you can find your new Signal app with the rest of your apps, complete with icon.  This will also allow you to add it to your favorites.

1. `sudo ln -s ~/.gitware/Signal-Desktop/release/linux-unpacked/signal-desktop /usr/local/bin/signal-desktop`
2. `sudo mkdir /usr/local/share/icons/`
3. `sudo cp ~/.gitware/Signal-Desktop/images/icon_250.png /usr/local/share/icons/signal.png`
4. `sudo vi /usr/local/share/applications/signal.desktop`

Now, for the final step, you'll need to paste the code below into the VI editor window that opened, then save and close (`:wq`) the file:

```
[Desktop Entry]
Name=Signal
Comment=Private messaging from your desktop
Exec="signal-desktop" %U
Terminal=false
Type=Application
Icon=signal.png
StartupWMClass=Signal
```

And that's it!  You should now be able to find Signal if you look where the rest of your apps are.  Happy chatting.

***
Sources:

https://zngguvnf.org/2018-02-25--building-signal-from-source.html

https://github.com/michelamarie/fedora-signal/wiki/How-to-compile-Signal-Desktop-for-Fedora

***