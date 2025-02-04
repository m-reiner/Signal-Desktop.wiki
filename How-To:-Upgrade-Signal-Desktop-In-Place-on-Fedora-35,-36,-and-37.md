## Intro

The process to upgrade Signal Desktop to a new version will be very similar to the steps required to build it initially.  I assume in this guide that you have installed the prerequisites listed in my other guide that are required to initially build Signal Desktop in Linux.  I also assume you stuck your code in the same '~/.gitware/Signal-Desktop' folder that I used for my initial build guide.

If you have never before built Signal Desktop on your current Fedora installation, please refer to my [How To: First Time Build of Signal Desktop for Fedora 35](https://github.com/m-reiner/Signal-Desktop/wiki/How-To:-First-Time-Build-of-Signal-Desktop-for-Fedora-35)

## Back up or delete your existing local Signal-Desktop clone

First, you'll want to back up or delete your current version of the Signal Desktop code base.  If space is a concern or you just don't care, you can delete the old code base, though that may cause you to lose settings or chat history; I have not tried this to confirm.  I simply renamed mine in case I wanted to roll back.

1. Close out of Signal Desktop if you currently have it running
2. Rename (or delete) your previous codebase: `mv ~/.gitware/Signal-Desktop ~/.gitware/Signal-Desktop-Old`

## Clone the Signal-Desktop repository

Next, you'll need to clone the active Signal-Desktop repository from signalapp on Github to a local file on your computer:

* `git clone https://github.com/signalapp/Signal-Desktop.git ~/.gitware/Signal-Desktop`

From there, navigate to the folder where you saved your local copy of the Signal-Desktop repository and select the version you'd like to build.  In my example above, we saved the local copy/clone of the Signal project to ~/.gitware/Signal-Desktop:

* `cd ~/.gitware/Signal-Desktop`
* `git checkout tags/v6.10.1` - this was the most recent build at the time this guide was written; feel free to use whatever is the current build when you're running through this guide.

## Modify package.json

Since Signal only officially supports Debian-based Linux distributions, their code is set up to create a .deb package by default.  We'll need to change that behavior so it creates an Appimage instead to allow you to run it on Fedora.

1. Open the "package.json" file in the root directory of your local copy of Signal-Desktop (~/.gitware/Signal-Desktop in my example)
2. Search for `"deb"` (for the current v6.10.1 release of Signal, you'll find "deb" on line 391 immediately below the line with `"target": [`)
3. Update that "deb" to be `"Appimage"`

Ignore the second "deb" entry that is immediately followed by "depends" below the first "deb" entry you updated.  You only need to update the first instance of "deb" that comes immediately after the "target" line.  Again, when I was performing these steps for version 6.10.1, the only instance of "deb" I had to update was on line 391.  When you're done, it should look something like this snippet:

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

1. `yarn install --frozen-lockfile`
2. `yarn generate`
3. `yarn build-release`

## Run your updated app

And that should be it!  Since we didn't change anything in terms of location or output names, your previous links and *.Desktop files should still apply.  In my case, all my previous chats were still there and I was not required to re-link the Signal Desktop app to my account; it all just worked with no additional effort.

## Common Node Issue

#### Failed to build better-sqlite3 (November 11, 2022)

This was a weird one, but when I went to run the yarn install for Signal-Desktop version 5.63.1, I got an error from node-gyp that it couldn't build better-sqlite3.  After trying a bunch of things, it turned out that I needed to install the g++ compiler (`sudo dnf install g++`).  I've built many versions of Signal-Desktop on this machine and never had a problem, so I'm not sure if this is a dependency change of some kind or if I messed something up, but I figured I would document it here.

#### Incompatible Node
One thing that I seem to run into very frequently when building new versions of Signal Desktop is the following error after running `yarn install --frozen-lockfile`:

``[1/6] Validating package.json...
error signal-desktop@5.46.0: The engine "node" is incompatible with this module. Expected version "16.13.2". Got "16.13.0"
error Found incompatible module.
info Visit https://yarnpkg.com/en/docs/cli/install for documentation about this command.``

You can get around the above error by invoking NVM and having it install the version of node that yarn is expecting: 

`nvm install 16.13.2`

Issuing the above command will install the listed version and set it to default.  If you already have that version installed, it will let you know before still making it the default.

Another thing I noticed is that using the above command didn't seem to be "sticky" in my experience.  It would work when I ran it ahead of a build, but the next time I went to perform another build after a subsequently newer version of Signal Desktop was released, I would find myself getting this same node error again.  I believe this command will resolve the issue for me going forward now that I have the correct node version installed:

`nvm alias default 16.13.2`

After issuing the above command, you can double-check your default node version at any time with this command:

`node -v`

#### Failed to apply patch for package backbone at path (January 15, 2025)

I started running into the error below and didn't bother to look into it for a few versions:

```
**ERROR** Failed to apply patch for package backbone at path
  
    node_modules/backbone

  This error was caused because patch-package cannot apply the following patch file:

    patches/backbone+1.6.0.patch

  Try removing node_modules and trying again. If that doesn't work, maybe there was
  an accidental change made to the patch file? Try recreating it by manually
  editing the appropriate files and running:
  
    patch-package backbone
  
  If that doesn't work, then it's a bug in patch-package, so please submit a bug
  report. Thanks!

    https://github.com/ds300/patch-package/issues
    

---
patch-package finished with 1 error(s).
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/install for documentation about this command.
```

I tried to issue `npm prune node_modules` to clean it up as the prompt suggests, but the install with frozen-lockfile still failed afterward.  

The solution ended up being to issue `npm ci`, which forces a "clean install" of the supporting packages.  After that, the generate and build-release commands in Yarn worked fine.  This is confirmed to be working as of Signal-Desktop 7.40.1.