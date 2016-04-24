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

We assume for the rest of this document that your SD card is /dev/mmcblk0 . Other valid values could be, e.g.: /dev/sdc or /dev/disk3 . In any case, make sure you:
* select a disk (e.g.: mmcblk0, sdc, disk3) and _not_ a partition (e.g.: mmcblk0p0, sdc1, disk3s1)
* select the correct disk (you could delete the entire content of your computer if you were to write to the wrong disk)

## Unmount the SD card partitions
Always start by unmounting the SD card. Do this on Linux by:
```
$ sudo umount /dev/mmcblk0
```
And for MacOS:
```
$ sudo diskutil unmountDisk /dev/mmcblk0
```

## Flashing an SD card

Once you have downloaded the desired image file from the [releases page](https://github.com/BelaPlatform/bela-image/releases), you will need to uncompress it. If you are using xz from the command line, run:
```bash
$ unxz -k bela_version_date.img
```

Then, make sure that the SD card is inserted and it is unmounted (as explained in the previous step) and:
```bash
$ sudo dd if=~/bbb_images/your_own_your_precious_backup_image.img of=/dev/mmcblk0
```

## Backing up your SD card

If you are planning to compress your image file (e.g.: for sharing over the network, or for archiving), you may want to run this command first, which fills the unused space with zeros, so that the compressed file will have a smaller size.
To do this, the lines below will create a file to fill the empty space in the partition and fill it with zeros. The second line will delete the file.
```bash
$ sudo dd if=/dev/zero of=/path/to/the/mounted/sdcard/bigfile bs=1M
$ sudo rm /path/to/the/mounted/sdcard/bigfile
```

Make sure that the SD card is inserted and unmount all of its partitions as explained above.

In case your partition is smaller than the size of the SD card, you do not need to backup the whole card, so if this is the case, run:
```
$ sudo fdisk -u -l /dev/mmcblk0
```
On Linux, you would get something along the lines of
```
            Device Boot      Start         End      Blocks   Id  System
    /dev/mmcblk0p1   *          63      144584       72261    c  W95 FAT32 (LBA)
    /dev/mmcblk0p2          144585     3743144     1799280   83  Linux
```
You are interested in the higher value in the "End" column. Pass that value to dd as the count parameter:
```
$ sudo dd conv=sparse count=3743144 if=/dev/mmcblk0 of=~/bbb_images/your_own_your_precious_backup_image.img
```
On MacOS you would instead get the Start and Size values, so in order to obtain the End value, you'd have to do End=Start+Size-1

If, instead, you want to backup the entire the SD card, simply use:
<pre>
$ sudo dd conv=sparse if=/dev/mmcblk0 of=~/bbb_images/your_own_your_precious_backup_image.img
</pre>
