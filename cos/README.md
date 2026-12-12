# Change operating system cos

Replace the operating system on a device.

stub.

See also
* Disk image writer, [GH](https://github.com/YorkEarwaker/Operating-System/tree/main/diw)

## Notes

Objectives
* OS renewal, upgrade path for development computer for AGW project
* OS renewal, upgrate path for server compute for AGW project

Comments
* OS renewal for dev computer and server compute different process method costs

## Status
TODO 
* <todo: consider, outline dev computer OS renewal process>
* <todo: consider, outline server compute OS renewal process>
* <todo: consider, amend process action steps durring after install, takes notes as appropriate to document process >

DONE
* <done: consider, intent to commit>
* <done: consider, find official Ubuntu documentation about how to import Ubuntu gpg public keys for check sum purposes, see Security - safety first, >

## Output

Security - safety first
* Links to Ubuntu advice/instrutions to ensure iso file images have not been tampered with.
* Ubuntu image integrity verification, [WS](https://documentation.ubuntu.com/security/software-integrity/image-verification/), Ubuntu security documentation, 
* How to verify your Ubuntu download, [WS](https://ubuntu.com/tutorials/how-to-verify-ubuntu#1-overview), Ubuntu tutorial

### OS renewal dev computer
Status: TBD
* This process will change as project matures.
* There might be more than one process depending on dev compute use case.
* Ubuntu Desktop documentation, [WS](https://ubuntu.com/desktop/docs/en/latest/), Ubuntu
* Install Ubuntu Desktop, [WS](https://ubuntu.com/desktop/docs/en/latest/tutorial/install-ubuntu-desktop/), Ubuntu, 

#### Replace ssd device
Status: Success! :)
* This method is safe and tested
* Downside, requires fresh reinstall of all productivity and development tools.
* Requires new ssd device purchase.
* Upside, Ubuntu major release cadence is every two years, 
* Brand new OS, restart LTS window to five years,
* Uplift in OS, security and capability maturity uplift,
* Ensue prodcut deliverables work in line with new OS changes, 
* A fresh start on upgraed capability, no legacy 'hidden' environment entropy
* Ensure old ssd and old OS continue to function as before if required as boot device in enclosure

Costs
* New ssd device, circa £60-£150 low to mid range
* USB stick drive, circa £10-£30 mid range, or resuse and old one
* SSD encasement optional, circa £10-£50 mid range, to house old ssd as backup boot drive
* Ubuntu ISO file, free
* Time for drive replacement and OS install, hours max a day
* Time for rebase productivity and development tooling, stretched over lifetime of new ssd/OS, for individual tools minutes or hours, 

Process overview - high level
* Download ISO file
* Flash to USB drive.
* A printed copy of change process. if only one computer is available
* Replace SSD device, 
* Place old SSD device in encasement for access by USB port, as secondary boot disk 
* Install OS, assuming no bespoke drive configuration the default install option
* Reinstall tools on an as needed basis

The following structions are a general guide and notes to self and action step plan. First cut require further refinement. Work in process.

Download ISO file
* Ubuntu Desktop download [WS](https://ubuntu.com/download/desktop), Ubuntu, recomended choice
* `ubuntu-26.04.1-desktop-amd64.iso` the downloaded iso file name, saved to disk
* SHA256SUMS check sum from the rleases page, [WS](https://releases.ubuntu.com/26.04/SHA256SUMS), download to same directory as iso file
* Images for Ubuntu Releases, [WS](https://releases.ubuntu.com/), all official available images of Ubuntu releases,

Get the check sum file, check it
* <todo: consider, add variable `export RELEASE=<elase-name` and `curl -O https://releases.ubuntu.com/$RELEASE/SHA256SUM` >
* <todo: consider, why three urls pointing to seemingly the same resources `https://releases.ubuntu.com/resolute/` and `https://releases.ubuntu.com/26.04.1/` and `https://releases.ubuntu.com/26.04/`>
```
$ curl -O https://releases.ubuntu.com/26.04/SHA256SUMS

$ sha256sum -c SHA256SUMS --ignore-missing
ubuntu-26.04.1-desktop-amd64.iso: OK
```

Validate the check sum file gpg signature
* failed for this user as they did not have the public key
* and being a bit paranoid about these things didn't trust the AI suggested ways to get and apply the public key
* <todo: consider, read security docs linked above and retry gpg signature check >
```
$ curl -O https://releases.ubuntu.com/26.04/SHA256SUMS

$ curl -O https://releases.ubuntu.com/26.04/SHA256SUMS.gpg

$ gpg --verify SHA256SUMS.gpg SHA256SUMS
gpg: Signature made Thu 27 Aug 2026 11:43:09 PM BST
gpg:                using RSA key 843938DF228D22F7B3742BC0D94AA3F0EFE21092
gpg: Can't check signature: No public key
```

Flash to USB drive
* Create a bootable USB stick, [WS](https://ubuntu.com/desktop/docs/en/latest/how-to/create-a-bootable-usb-stick/), Ubuntu, docs
* Several options are available for Windows, MacOS, Linux
* In this example the Startup Disk Creator was used on Ubuntu Desktop
```
$ sudo apt install usb-creator-gtk
$ whereis usb-creator-gtk
usb-creator-gtk: /usr/bin/usb-creator-gtk /usr/share/man/man8/usb-creator-gtk.8.gz
$ usb-creator-gtk --version
0.3.16
```
* Insert the USB stick drive, all content well be overwritten when drive is flashed, so copy/backup items you want to retain before flashing USB stick drive
* Follow the instructions in link above, Using Startup Disk Creator

Replace ssd device
* Acquire the datasheet('s) necessary to repair maintain computer. An internet search will usually provide them. And the datasheets should have been consulted for specification of ssd device. e.g. Laptop spec: M.2 2280 PCIe 3.0 NVMe SSD, product spec: 1TB WD Black SN7100 M.2 (2280) PCIe 4.0 (x4) NVMe SSD, 7250MB/s Read, 6900MB/s Write, 1000k/1400k IOPS PC/PS5 
* Datasheets or Computer spec web pages with teardown instructions, do's dont's, tools required, safety precausions, ...
* Shutdow computer and unplug from mains remove power brick plug from laptop
* If the computer has a battery accessable from the outside remove it
* Wear an anti static wrist band and earth it appropriatly
* Open computer use appropriate screwdriver sets, 
* If the computer has a battery only accessable from the inside unplug it and revmove it
* Remove the ssd card from the m2 slot, place in a safe place preferably an anti static bag
* Apply thermal pad('s) to ssd device on an as needed basis, consult with manufacturere datasheets for computer and ssd device
* Plug in new ssd device
* Reinsert battery and plug back in, if internal battery
* Close computer use appropriate screwdriver sets, 
* Reinsert battery, if external battery
* Plug in power brick to mains and power brick plug to computer
* Note. while the computer is open you can take the opportunity to remove dust with compressed air

Install OS
* Plug in USB stick drive into computer
* Turn on computer, pressing boot key repeatedly to open one time boot menu, about once every second or so, on the Dell laptop the key is F12
* When the one time boot menu appears select the USB stick drive to boot from
* Choose install and follow the instructions
* The iso installer will fromat the ssd device by default, this overview assumes the computer has only one interanl ssd drive which is new and unformatted, so there is no risk of overwritting a disk with data on
* Enter, country key board, time zone, user name, password, and other details as requested
* There is now a brand new Ubuntu Desktop OS installed, this overview assume Gnome flavour desktop as default option

#### Switch to virtual end user compute model
Status: TBD
* Requires investment in technical support
* Requires invetment in euc virtualization technology like Citrix or similar system

#### Ugrade existing OS istance
Status: TBD
* Not sure about this path, reports of some bad outcomes
* Will likely only work in specific constrained instances
* Will likely only work with investment in mature technical support

#### Backup existing OS overwrite ssd device
Status: TBD
* Requires mature backup capability and long term storage
* Risk not everthing that must/should/could be backed up will be

### OS renewal server compute


