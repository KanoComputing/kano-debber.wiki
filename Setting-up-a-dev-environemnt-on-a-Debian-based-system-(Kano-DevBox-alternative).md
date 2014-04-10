How to setup the make-snake dev enviroment on a Debian Based system, without using the [Kano DevBox](https://github.com/KanoComputing/kano-debber/wiki/Kano-DevBox).

## Install *python* and *pip*

### Make sure both are on your system
`python --version`<br>
`pip --version`

### If not then install them

`sudo apt-get install python-pip` or by following this [instructions](http://pip.readthedocs.org/en/latest/installing.html)

## Install kano-debber

Download and extract the latest version

    mkdir -p ~/kano-debber && cd ~/kano-debber
    wget -qO- https://api.github.com/repos/KanoComputing/kano-debber/tarball/master | tar --strip-components 1 -xz

## Prepare the system

Then you will need to run the two scripts to prepare your system.
* Dependencies and needed programs: `sudo ./prepare-system.sh ` <br>
* Necessary deb packages: `sudo ./prepare-deb.py` <br>
* Once those have been run it is time to get the repos that are available: `sudo ./kano-debber.py -g all -dbi` (this command will pull down all the repos available at the moment.)
* Set the environment for your user:
 * First create a kanousers group: `sudo groupadd kanousers` <br>
 * Add your user to that group: `sudo usermod -a -G kanousers [USERNAME]`<br>

## Set kano-profile
kano-profile requires a profile.json for kano apps to look for. 
* We will need to create a .kanoprofile directory in your home directory:<br>
`cd ~/`<br>
`mkdir .kanoprofile`<br>
`cd .kanoprofile`<br>

* Make a profile directory:<br>
`mkdir profile`<br>
`cd profile`<br>

* Create a *profile.json*:
`vim profile.json` or `nano profile.json`

* Add the following information to the *profile.json* (Taken from KanoDevBox profile):<br>
```
{
    "last_save_date": "2014-04-08T03:59:43.002988",
    "mac_addr": "[MAC ADDRESS]",
    "username_linux": "[USERNAME]",
    "device_id":"1234"
}
```
In order to find the MAC address type: `ifconfig | grep HWaddr`.<br>
In [USERNAME] put your username. 

## Start developing
Now your system is ready for the kano packages.

* Example: to download, build and install all repos<br>
`sudo ./kano-debber.py -g all -dbi`
* Example: build and install the already downloaded repo "make-snake" and show the log files<br>
`sudo ./kano-debber.py -n snake -bi -v`

Guide by [@alexaverill](https://github.com/alexaverill)