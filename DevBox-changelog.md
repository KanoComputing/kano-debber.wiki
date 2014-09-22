## version 0.5.0 ##
apt-pinned jessie repo, with low priority  
apt-get update && upgrade && dist-upgrade  
apt-get -t jessie install gir1.2-gtk-3.0  
apt-get -t jessie install gsettings-desktop-schemas  


## version 0.4.7 ##
chromium added

## version 0.4.6 ##
apt-get upgraded  
debian virtualbox packages removed  
new virtualbox packages installed  
new packages: xserver-xorg-video-vesa, module-assistant  
apt-get install alsa-base alsa-utils
all volumes set up in alsamixer
sounds work, using aplay and speaker-test!
  
## version 0.4.5
kano-settings added  

## version 0.4.4
apt-get install libgtk2.0-dev libmenu-cache1-dev libfm-dev  
pip install youtube_dl  
apt-get install vlc  

## version 0.4.3
install scripts updated to run prepare system  
kano-fonts installed now  
pip install python-slugify

## version 0.4.2
KANO wallpapers added to /usr/share/lxde/wallpapers  
KANO copyright for wallpapers added to /usr/share/lxde/wallpapers  
install scripts changed  
KANO sudoers changed  
icons changed  
wallpaper changed  

## version 0.4.1
sudo apt-get install libx11-dev libxft-dev libimlib2-dev libstartup-notification0-dev libao-dev libmpg123-dev libxss-dev git --no-install-recommends  
sudo pip install --upgrade pam

## version 0.4.0
updater installed and updater icon installed  
default desktop size made bigger  

## version 0.3.5
prompts updated  

## version 0.3.4
install-kano-debber and install-snake scripts updated  

## version 0.3.3
kanousers group removed  

## version 0.3.2
sudo apt-get install openjdk-7-jre --no-install-recommends  
prompt set to user and root  

## version 0.3.1
token removed from snake and debber install scripts

## version 0.3
Debian Wheezy 7.4.0 netinst, 32-bit ISO  
Only select SSH server and System utilities at install (no GUI)  
apt-get install xorg --no-install-recommends  
apt-get install lxde-core  
apt-get install lightdm --no-install-recommends  
lxtermninal, add to desktop  
adduser user sudo  
set lightdm autologin  
network interfaces auto eth1  
apt-get install linux-headers-3.2.0-4-486  
vbox install  
kano-prepare  
disable screensaver  
http.debian.net  
pip install ipython  
rm -f /var/mail/*  
apt-get install leafpad  
apt-get install zenity --no-install-recommends  
pip install --upgrade beautifulsoup4  
desktop wallpaper added  
virtual desktops removed  
.inputrc added  
snake icon added  
snake wait keypress added  
vbox addons 4.3.10  
install kano-debber script added  

## TODO
shutdown  