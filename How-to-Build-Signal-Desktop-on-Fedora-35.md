First, ensure you have all prerequisite tools installed:

1. `sudo dnf groupinstall 'Development Tools'`
2. `sudo dnf install gcc`
3. `sudo dnf install g++`
4. `sudo dnf install make`
5. `sudo dnf install npm`
6. `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash`
7. `sudo dnf install git-lfs`
8. `sudo npm install --global yarn`

Need to test if using dnf to install npm gives you the latest version.  If not, use these steps (up to date as of March 15, 2022):

`
git clone https://github.com/signalapp/Signal-Desktop.git ~/.gitware/Signal-Desktop
git checkout tags/v5.36.0-beta.2

Need to check if actually needed: 
sudo dnf install python




***
Sources:

https://zngguvnf.org/2018-02-25--building-signal-from-source.html

https://github.com/michelamarie/fedora-signal/wiki/How-to-compile-Signal-Desktop-for-Fedora