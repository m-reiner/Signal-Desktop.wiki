## Intro

If you've never built Signal Desktop on your current install of Arch, begin here!  If you're looking for how to upgrade the version of Signal Desktop you're running after having previously following this guide, check out my [How To: Upgrade Signal Desktop In Place on Arch Linux (Flatpak)](https://github.com/m-reiner/Signal-Desktop/wiki/How-To:-Upgrade-Signal-Desktop-In-Place-on-Arch-Linux-(Flatpak)).

## Install all prerequisite tools

1. `sudo pacman -S devtools`
2. `sudo pacman -S flatpak`
3. `sudo pacman -S flatpak-builder`
4. `sudo pacman -S npm`
5. `sudo pacman -S git-lfs`
6. [Install nvm.sh](https://github.com/nvm-sh/nvm#installing-and-updating) 
    * I used this command as of May 29, 2025: `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash`
7. `flatpak remote-add --if-not-exists --user flathub https://dl.flathub.org/repo/flathub.flatpakrepo`
8. `npm install -g pnpm`
9. Once everything above installs successfully, close out all instances of your terminal and then re-open it

## Clone the Signal-Desktop repository

Next, you'll need to clone the active Signal-Desktop repository from signalapp on Github to a local file on your computer:

* `git clone https://github.com/signalapp/Signal-Desktop.git ~/.gitware/Signal-Desktop`

From there, navigate to the folder where you saved your local copy of the Signal-Desktop repository and select the version you'd like to build.  In my example above, we saved the local copy/clone of the Signal project to ~/.gitware/Signal-Desktop:

* `cd ~/.gitware/Signal-Desktop`
* `git checkout tags/v7.56.0` - this was the most recent build at the time this guide was written; feel free to use whatever is the current build when you're running through this guide.

## Modify package.json

Since Signal only officially supports Debian-based Linux distributions, their code is set up to create a .deb package by default.  We'll need to change that behavior so it creates an Appimage instead to allow you to run it on Fedora.

1. Open the "package.json" file in the root directory of your local copy of Signal-Desktop (~/.gitware/Signal-Desktop in my example)
2. Search for `"deb"` (for the current v5.36.0-beta.2 release of Signal, you'll find "deb" on line 388 immediately below the line with `"target": [`)
3. Update that "deb" to be `"flatpak"`

Ignore the second "deb" entry that is immediately followed by "depends" below the first "deb" entry you updated.  You only need to update the first instance of "deb" that comes immediately after the "target" line.  Again, when I was performing these steps for version 5.36.0-beta 2, the only instance of "deb" I had to update was on line 388.  When you're done, it should look something like this snippet:

```
      "target": [
        "flatpak"
      ],
      "icon": "build/icons/png"
    },
    "deb": {
      "depends": [
```

## Build the package

Now we have come to the part where we actually create the executable we'll be running on Fedora, the actual application.  While you're still in your local instance of Signal-Desktop, which would be `~/.gitware/Signal-Desktop` if you've been following my guide exactly, issue the following commands.  ****Allow each command to finish before proceeding to the next.****

Note: some of the commands, especially the Yarn ones, can take quite some time depending on the speed of your computer and the speed of your internet connection.

1. `pnpm install`
2. `pnpm run generate`
3. `pnpm run build`

## Set up your new app

Provided all the steps in the previous section to build the package completed successfully, congratulations: you have a launch-able application now!  From your local copy of Signal-Desktop, you can find it by navigating to /release/.

Now, all you have to do is use flatpak to install it.  Provided you have been putting the files in the same location as mentioned in this guide, the flatpak can be found in ~/.gitware/Signal-Desktop/release.  You can install the flatpak you built simply by running the below command in the terminal and confirming the changes flatpak presents (no need for sudo):

1. `flatpak --user install ~/.gitware/Signal-Desktop/release/Signal-7.56.0-x86_64.flatpak`

You may be prompted to install other things from the Flathub repository to support what you just built, so look over any suggestions the system presents to you and accept them once you feel comfortable.

And that's it!  You should now be able to find Signal if you look where the rest of your apps are.  Happy chatting!