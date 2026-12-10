# Raspberry Pi Imager 

Disk imager from Raspberry Pi, recomended aslo by Ubuntu, others,

See also
* Change operating system [GH](https://github.com/YorkEarwaker/Operating-System/tree/main/cos)

## Notes

Objectives
* For use in installing Ubuntu 24 server to a microSD Card for testing on RPi Z 2 W, Ubuntu 24 releases, [WS](https://cdimage.ubuntu.com/ubuntu/releases/24.04.4/release/)
* For use in intalling RPi OS images to microSD Cards for testing on RPi SBU family
* For use in flashing USB stick drives with Ubuntu ISO images Ubuntu Desktop renewal, Ubuntu Desktop download [WS](https://ubuntu.com/download/desktop)
* ...

## Status
TODO
* <todo: consider, monitor repo for latest up to date release, consder curl cli action, >

DONE
* <done: consider, intent to commit>

## RPi Imager install

### Install from .deb
Status: Success! :)
* Downsides, there is no automatic update / upgrade function with this method.

Download the Raspberry Pi Imager .deb from Raspberry Pi repo and install locally.
* Raspberry Pi Imager, repo, [GH](https://github.com/raspberrypi/rpi-imager)
* Raspberry Pi Imager, releases, [WS](https://github.com/raspberrypi/rpi-imager/releases)
* Raspberry Pi Imager, v2.0.10 [WS](https://github.com/raspberrypi/rpi-imager/releases#release-v2.0.10), the latest release circa Q3 2026, 8 August 2026, more uptodate versions are likely available.

The version 2.0.10 deb instance name in the RPi repo. The local host is an Intell 64 bit system so the AMD64 .deb was the right choice.
* `rpi-imager-cli_2.0.10_amd64.deb`

Get the image from the command line
* <todo: consider, a curl terminal cli command to retrieve the .deb from the rpi repo>
```
wget https://github.com/raspberrypi/rpi-imager/releases/download/v2.0.10/rpi-imager_2.0.10_amd64.deb
```

Install the downloaded image, using dot slash indicates to apt to install from the local directory
```
sudo apt install ./rpi-imager_2.0.10_amd64.deb
```

Run the imager 
```
rpi-imager
```

Run the imager as command line utility
```
rpi-imager --cli
```

Check the version was installed.
```
$ apt list --installed | grep rpi-imager

WARNING: apt does not have a stable CLI interface. Use with caution in scripts.

rpi-imager/now 2.0.10 amd64 [installed,local]
```

Get the version information from the installed instance.
```
$ rpi-imager --version
Platform: Linux 7.0.0-28-generic (x86_64)
Running as root via pkexec
Original user: york-earwaker
Original UID: 1000
Original home directory: /home/york-earwaker
DISPLAY already set to: :0
XAUTHORITY already set to: /run/user/1000/.mutter-Xwaylandauth.KKSOT3
localuser:root being added to access control list
Set HOME to: /home/york-earwaker
Set XDG_CACHE_HOME to: /home/york-earwaker/.cache
Set XDG_CONFIG_HOME to: /home/york-earwaker/.config
Set XDG_DATA_HOME to: /home/york-earwaker/.local/share
Set XDG_RUNTIME_DIR to: /run/user/1000
Set DBUS_SESSION_BUS_ADDRESS to: unix:path=/run/user/1000/bus
Text scale factor: 1
libcurl initialized globally
CacheManager initialized with background thread
Detected total system memory: 31938 MB on "Linux"
Optimal async queue depth: 256 (available: 18502 MB, budget: 2775 MB, block size: 1024 KB, baseline: 256 )
FileOperations log callback installed
Starting background cache operations
Starting background drive list polling
Registered rpi-imager:// scheme handler at "/home/york-earwaker/.local/share/applications/com.raspberrypi.rpi-imager-uri-handler.desktop"
Raspberry Pi Imager v2.0.10
```

### Install from apt
* Not recommended, as apt version is frozen for a particular Ubuntu LTS release and won't reflect up to date version releases.
* An option for intial evaluation but may not fuction as well as new releases. So might leave a wrong impression.
* <todo: consider, show output of cli actions to install from apt>
* <todo: consider, also for Ubuntu snap, but also tends to lag behind latest release, pity>

## References

* Disk imager WP
