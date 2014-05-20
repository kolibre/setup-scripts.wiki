= Write image to sd-card =

Whether you build an image or download an image you must write to image to a sd-card. Backup the data on the card before as everything will be erased when writing the image to the card.

== Linux ==
Write the image to the sd-card with the following command. Make sure the right output device is used. 

 $ sudo dd if=Angstrom-kolibre-image-eglibc-ipk-v2013.06-raspberrypi.rootfs.rpi-sdimg of=/dev/{YOUR_SD_CARD_READER} bs=1M

== Windows ==

Use [http://sourceforge.net/projects/win32diskimager/ Win32 Disk Imager] to write the image to the sd-card. The disk imager wont recognize the sdimg extension but the image can still be selected by showing all files or by changing the extension to img.

== Mac ==
You can image a card without any additional software. Run:
   $ diskutil list
            identify the disk (not partition) of your SD card. e.g. disk4 (not disk4s1)
   $ diskutil unmountDisk /dev/<disk# from diskutil>
            e.g. diskutil unmountDisk /dev/disk4
   $ sudo dd bs=1m if=<your image file>.img of=/dev/<disk# from diskutil>
            e.g. sudo dd bs=1m if=2012-12-16-wheezy-raspbian.img of=/dev/disk4

= Booting the Raspberry Pi =

Insert the sd-card and the power cable to boot the RPI with the newly created sd-card. Username for the console image is "root" and the password is blank.