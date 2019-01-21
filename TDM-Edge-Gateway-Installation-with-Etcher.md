# TDM Edge Gateway Installation with Etcher
## REQUIREMENTS
The installation requirements are:

* A PC with any of a Linux distribution, Microsoft Windows or Mac OS X and a SD/microSD card reader;
* 'administrator' or ‘root’ privileges;
* SD/microSD adapter;
* Internet connection.

The current Edge Gateway version is composed by:

* A ***Raspberry Pi 3***;
* ***power supply 220V/5V*** able to deliver at least ***2.5A***;
* ***class 10 microSD*** (min 8GB, suggested 16GB);

The described installation procedure allow to:

* Install the customized operating system on the Edge Gateway;

## INSTALLATION OF THE OPERATING SYSTEM

***Note: The power supply of the Raspberry Pi 3 must be able to deliver al least 2.5A to avoid malfunctioning and filesystem corruption.***

### **WARNING: the following instructions will erase all filesystems on microSD. Every file will be deleted. Pay close attention to the names of the devices to which the commands are directed.**

1. Download the latest image for the TDM Edge Gateway from the ***[Official Repository](https://static-repo.tdm-project.it/repo/iso/edge-gateway/tdmimage-latest.img.xz)*** ;

2. Download and install ***[Balena Etcher](https://www.balena.io/etcher/)*** . Follow the instructions on the home page;

3. Insert the microSD to the SD card reader (use the adapter if needed);

4. Launch Etcher and follow the steps:
    * Click on '***Select image***' and select the file *tdmimage-latest.img.xz* previously downloaded (uncompress the xz file is not necessary);

      [[images/image_button.png]] | [[images/image_selection.png]] |
      --- | --- |

    * Click on '***Select Drive***' and select the SD Card Reader drive (be careful to choose the correct drive);

      [[images/drive_button.png]] | [[images/drive_selection.png]] |
      --- | --- |

    * Click on '***Flash***' and wait until it finishes.

      [[images/flash_button.png]] | [[images/flashing.png]] |
      --- | --- |


5. Remove the microSD form the adapter and insert it into the Edge Gateway microSD drive.

6. Switch on the Edge Gateway and follow the steps from the ***[TDM Edge Gateway first access and system configuration](https://github.com/tdm-project/tdm-edge/wiki/TDM-Edge-Gateway-first-access-and-system-configuration)*** page.
