## Intro

The process to upgrade Signal Desktop to a new version will be very similar to the steps required to build it initially.  I assume in this guide that you have installed the prerequisites listed in my other guide that are required to initially build Signal Desktop in Linux.  I also assume you stuck your code in the same '~/.gitware/Signal-Desktop' folder that I used for my initial build guide.

If you have never before built Signal Desktop on your current Fedora installation, please refer to my [How To: Initial Signal‐Desktop Build ‐ Flatpak on Arch Linux](https://github.com/m-reiner/Signal-Desktop/wiki/How-To:-Initial-Signal%E2%80%90Desktop-Build-%E2%80%90-Flatpak-on-Arch-Linux)

## Back up or delete your existing local Signal-Desktop clone

First, you'll want to back up or delete your current version of the Signal Desktop code base.  If space is a concern or you just don't care, you can delete the old code base.  I simply renamed mine in case I wanted to roll back.

1. Close out of Signal Desktop if you currently have it running
2. Rename (or delete) your previous build: `mv ~/.gitware/Signal-Desktop ~/.gitware/Signal-Desktop-Old`

## Clone the Signal-Desktop repository

Next, you'll need to clone the active Signal-Desktop repository from signalapp on Github to a local file on your computer:

* `git clone https://github.com/signalapp/Signal-Desktop.git ~/.gitware/Signal-Desktop`

From there, navigate to the folder where you saved your local copy of the Signal-Desktop repository and select the version you'd like to build.  In my example above, we saved the local copy/clone of the Signal project to ~/.gitware/Signal-Desktop:

* `cd ~/.gitware/Signal-Desktop`
* `git checkout tags/v7.46.0` - this was the most recent build at the time this guide was written; feel free to use whatever is the current build when you're running through this guide.

## Modify package.json

Since Signal only officially supports Debian-based Linux distributions, their code is set up to create a .deb package by default.  We'll need to change that behavior so it creates a Flatpak instead to allow you to run it on Arch.

1. Open the "package.json" file in the root directory of your local copy of Signal-Desktop (~/.gitware/Signal-Desktop in my example)
2. Search for `"deb"` (for the current v7.46.0 release of Signal, you'll find "deb" on line 488 immediately below the line with `"target": [`)
3. Update that "deb" to be `"flatpak"`

Ignore all other references to "deb" you may find in the package.json file.  You only need to update the first instance of "deb" that comes immediately after the "target" line.  Again, when I was performing these steps for version 7.46.0, the only instance of "deb" I had to update was on line 488.  When you're done, it should look something like this snippet:

```
      "target": [
        "flatpak"
      ],
      "icon": "build/icons/png",
      "publish": []
    },
    "deb": {
      "depends": [

```

## Build the package

Now we have come to the part where we actually create the executable we'll be running on Arch, the actual Flatpak application.  While you're still in your local instance of Signal-Desktop, which would be `~/.gitware/Signal-Desktop` if you've been following my guide exactly, issue the below commands:

1. `pnpm install`
2. `pnpm run generate`
3. `pnpm run build`

## Run your updated app

And that's it, you should not have a Flatpak file you can install!  

To install your new Flatpak file, issue the below command after replacing '7.46.0' in my example with whatever version you built:

1. `flatpak --user install ~/.gitware/Signal-Desktop/release/Signal-7.46.0-x86_64.flatpak`

Again, my example above is for version 7.46.0; for step 2 above, use whatever version file name you created.  You will need 