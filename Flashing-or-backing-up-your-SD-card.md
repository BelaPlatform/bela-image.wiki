Download the latest available SD card images for Bela [here](https://github.com/BelaPlatform/bela-image/releases).

#  Flashing or backing up your SD card 

For both these tasks you will need the *dd* software. It comes with many Linux distributions and is available for MacOS and Windows.

## Find out the name of your SD card
Put your SD card in the SD card reader and open a terminal. On Linux:
```
$ sudo fdisk -l
```
And on MacOS:
```
$ diskutil list
```

Your volumes will be listed - at least one will be your hard drive, and one will be your SD card. If you're not sure which is your SD card, eject it and list your volumes again - the missing volume will be your SD card.

NOTE: on MacOS, if your SD card is, e.g.: in /dev/disk3, you will be able to write to the corresponding "raw" disk /dev/rdisk3 (note the additional 'r'). This will make the copy faster.

We assume for the rest of this document that your SD card is /dev/sdc. Other valid values could be, e.g.: /dev/rdisk3 or /dev/mmcblk0 . In any case, make sure you:
* select a disk (e.g.: sdc, disk3, mmcblk0) and _not_ a partition (e.g.: sdc1, disk3s1, mmcblk0p0)
* select the correct disk (you could delete the entire content of your computer if you were to write to the wrong disk).


## Unmount the SD card partitions
Always start by unmounting the SD card. Do this on Linux by:
```
$ sudo umount /dev/sdc
```
And for MacOS:
```
$ sudo diskutil unmountDisk /dev/sdc
```

## Flashing an SD card

Once you have downloaded the desired image file from the [releases page](https://github.com/BelaPlatform/bela-image/releases), you will need to uncompress it. If you are using xz from the command line, run:
```bash
$ unxz -k bela_version_date.img.xz
```

Then, make sure that the SD card is inserted and it is unmounted (as explained in the previous step) and:
```bash
$ sudo dd if=~/bbb_images/inputFile.img of=/dev/sdc bs=1024k
```

## Backing up your SD card

The simplest, most straightforward way is to make sure that the SD card is inserted and unmount all of its partitions as explained above and then run the following command:
<pre>
$ sudo dd conv=sparse if=/dev/sdc of=outputFile.img
</pre>

The following are optional steps which would reduce the size of the .img file:

##### 1. (optional) Fill the empty space with zeros
Before backing up the data, if you are planning to compress your image file (e.g.: for sharing over the network, or for archiving), you may want to run the following commands, which fills the unused space with zeros, so that the compressed file will have a smaller size.
```bash
# create a file and fill it with zeros 
$ sudo dd if=/dev/zero of=/path/to/the/mounted/sdcard/bigfile bs=1M
# delete the file you just created
$ sudo rm /path/to/the/mounted/sdcard/bigfile
```
To run the commands above you need to be able to mount the ext4 partition on the SD card. For instance, you could run them straight from the Beaglebone terminal.

##### 2. (optional) Determine the amount of data you need to copy

In case your partition is smaller than the size of the SD card, you do not need to backup the whole card, so if this is the case, run: (Linux only, e.g.: from the BBB)
```
$ sudo fdisk -u -l /dev/mmcblk0
```

You will get something along the lines of
```
            Device Boot      Start         End      Blocks   Id  System
    /dev/mmcblk0p1   *          63      144584       72261    c  W95 FAT32 (LBA)
    /dev/mmcblk0p2          144585     3743144     1799280   83  Linux
```
You are interested in the higher value in the "End" column. Pass that value to dd as the count parameter:
```
$ sudo dd conv=sparse count=3743144 if=/dev/sdc of=outputFile.img
```

#Resizing partitions on an existing SD card

The images that we provide try to use smaller filesystem sizes, so that they can be flashed on smaller SD cards. On the other hand, this means you will not be able to use all of the space available on your SD card if it is larger than the size of the image. In order to use all of the space available on your SD card you will need to resize your partition.

If you are on Linux, you can probably use gParted, if it is available for your distribution. Otherwise, the easiest way to do this is to boot the Beaglebone from the EMMC image and resize the SD card inserted in the slot.
To do so:
* remove the SD card from your Beaglebone
* power up the Beaglebone
* ssh into it (you may receive a warning from your ssh client)
* insert the SD card. It will show up as `/dev/mmcblk1`. You will want to resize partition `/dev/mmcblk1p2`
* follow instructions here https://access.redhat.com/articles/1190213 to unmount and resize the SD card. Remember to run `resize2fs /dev/mmcblk1p2` at the end.
* reboot