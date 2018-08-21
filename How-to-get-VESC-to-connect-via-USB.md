Either buying the VESC online or building it yourself you gonna need to check for the right firmware version compatible to your BLDC-Tool or VESC-Tool.

Since:
* BLDC-Tool only supports firmware versions 2.17 and 2.18
* VESC-Tool supports more recently versions, however it does not work on the Nvidia Jetson.

The challenge was how to upload the firmware that works with BLDC-Tool without using the BLDC-Tool. To solve the problem I used the VESC-Tool to upload the firmware v2.18.

In order to install the firmware using the VESC Tool it is necessary to instal the latest Bootloader on the VESC.
It can be done by following the tutorial at: http://vedder.se/2015/01/vesc-open-source-esc/ and using an STLink v2.

**Install BLDC-Tool**

* For Windows:
It only accepts version 1.1 of the VESC firmware
So it cannot be used for the project

* For Linux:

Can be downloaded here:
* https://github.com/vedderb/bldc-tool

Tutorial can be found here:
* http://vedder.se/2015/01/vesc-open-source-esc/

**Install VESC-Tool**
* Can be downloaded here:
https://vesc-project.com/vesc_tool

**Problems encountered:**
After running:

`sudo apt-get remove binutils-arm-none-eabi gcc-arm-none-eabi`

I got the error messages:

`E: Could not get lock /var/lib/dpkg/lock - open (11 Resource temporarily unavailable) `

`E: Unable to lock the administration directory (/var/lib/dpkg/) is another process using it?`

Solved by following: https://askubuntu.com/questions/15433/unable-to-lock-the-administration-directory-var-lib-dpkg-is-another-process

You can delete the lock file with the following command:

`sudo rm /var/lib/apt/lists/lock`

You may also need to delete the lock file in the cache directory

`sudo rm /var/cache/apt/archives/lock sudo rm /var/lib/dpkg/lock`

After running:

`sudo add-apt-repository ppa:terry.guo/gcc-arm-embedded`

I discovered that this link is outdated, solved by following on the link of the new software that took place.

https://launchpad.net/gcc-arm-embedded/+announcement/13824

For our 2015Q4 GCC 5 release we decided to move from the old PPA maintained by Terry Guo [1] to a team maintained one [2]. We also took advantage of that move to rename the package from gcc-arm-none-eabi to gcc-arm-embedded.

[1] https://launchpad.net/~terry.guo/+archive/gcc-arm-embedded

[2] https://launchpad.net/~team-gcc-arm-embedded/+archive/ubuntu/ppa

A consequence of that move is that existing users of the old PPA are not automatically upgraded to the 2015Q4 GCC 5 release and need special action to do so:

Step 1: Inside Ubuntu, open a terminal and input
              `sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa`
              to add the new PPA

Step 2: Input `sudo add-apt-repository -r ppa:terry.guo/gcc-arm-embedded`
              to remove the old PPA

Step 3: Input `sudo apt-get update `
              to update apt's database

Step 4: Input `sudo apt-get remove gcc-arm-none-eabi`
              to remove the 2015Q3 GCC 4.9 package

Step 5: Input `sudo apt-get install gcc-arm-embedded`
              to install the 2015Q4 GCC 5 release

These steps only need to be performed once: upgrade to future release will be done automatically after that.

If BLDC Tool keeps giving connection errors:
Serial error 2

It is most likely that you need to add yourself to the dialout group:
`sudo adduser $USER dialout`
