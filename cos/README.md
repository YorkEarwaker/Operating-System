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

DONE
* <done: consider, intent to commit>

## Output

### OS renewal dev computer
Status: TBD
* This process will change as project matures.
* There might more than one process depending on dev compute use case.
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

Download ISO file
* Ubuntu Desktop download [WS](https://ubuntu.com/download/desktop), Ubuntu
* `ubuntu-26.04.1-desktop-amd64.iso` the downloaded iso file name, saved to disk

Flash to USB drive
* In this example the Raspberry Pi Imager disk imager application is used
* Insert the USB stick drive, all content well be overwritten when drive is flashed, so copy/backup items you want to retain before flashing USB stick drive
* Open the Raspberry Pi Imager app
* ...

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


