= Running an Angstrom kolibre-image on Raspberry Pi (Quick start)=

==Setting up the build environment==
This setup has been tested on Debian Wheezy and Squeeze. But it will 
probably work on all linux distributions supported by openembedded.

  #####################################################
  # Debian Wheezy dependencies                        #
  #####################################################  
  
  $ sudo apt-get install gawk wget git-core diffstat unzip texinfo \
       build-essential chrpath libsdl1.2-dev xterm uuid cvs bc vorbis-tools \
       sox espeak uuid-dev
  
  #####################################################
  # Building raspberry pi Ångström                    #
  #####################################################
  
  $ git clone https://github.com/Angstrom-distribution/setup-scripts
  
  $ cd setup-scripts
  $ git checkout origin/angstrom-v2013.06-yocto1.4 -t

=== Initialize the build environment ===
The build environment is initialized to build raspberry pi images with the oebb.sh script
  
  $ MACHINE=raspberrypi ./oebb.sh config raspberrypi

=== Configuring the local.conf File ===
Initializing the build environment creates a <code class="filename">conf/local.conf</code> configuration file in the Build Directory. You need to manually edit this file to specify the machine you are building and to optimize your build time. Here are the minimal changes to make:

<pre class="literallayout">
     BB_NUMBER_THREADS = "8"
     PARALLEL_MAKE = "-j 8"           
</pre>
Briefly, set <a class="ulink" href="http://www.yoctoproject.org/docs/1.4.2/ref-manual/ref-manual.html#var-BB_NUMBER_THREADS" target="_top"><code class="filename">BB_NUMBER_THREADS</code></a> and <a class="ulink" href="http://www.yoctoproject.org/docs/1.4.2/ref-manual/ref-manual.html#var-PARALLEL_MAKE" target="_top"><code class="filename">PARALLEL_MAKE</code></a> to twice your host processor's number of cores.

== Setting up meta kolibre ==
Add the following customizations to your build environment. This will let bitbake use our 

=== Add meta-kolibre to layers ===
Add the following to BASELAYERS in <code class="filename">conf/bblayers.conf</code>

 ${TOPDIR}/sources/meta-kolibre \

=== Check out meta-kolibre ===
Check out the meta-kolibre repository to your sources directory

 $ cd sources
 $ git clone https://github.com/kolibre/meta-kolibre.git

== Building the kolibre image ==
The meta-kolibre layer provides two additional images kolibre-image and kolibre-set-top-image. The koilbre image is a image containing the Kolibre packages. The kolibre-set-top-image is built to start the kolibre packages automatically on boot.

To build the kolibre set top image run the following from the setup-scripts:

 $ . environment-angstrom-v2013.06
 $ bitbake kolibre-set-top-image


= SD-CARD preparation instructions =

== Linux ==
Move the image to the sd-card with the following command. Make sure the right output device is used. dd will erase everything on the output device.

 $ sudo dd if=Angstrom-kolibre-image-eglibc-ipk-v2013.06-raspberrypi.rootfs.rpi-sdimg of=/dev/{YOUR_SD_CARD_READER} bs=1M

== Windows ==

Use [http://sourceforge.net/projects/win32diskimager/ Win32 Disk Imager] to move the created image to the sd-card. The disk imager wont recognize the sdimg extension but the image can still be selected by showing all files or by changing the extension to img.

== Mac ==
You can image a card without any additional software. Run:
   $ diskutil list
            identify the disk (not partition) of your SD card. e.g. disk4 (not disk4s1)
   $ diskutil unmountDisk /dev/<disk# from diskutil>
            e.g. diskutil unmountDisk /dev/disk4
   $ sudo dd bs=1m if=<your image file>.img of=/dev/<disk# from diskutil>
            e.g. sudo dd bs=1m if=2012-12-16-wheezy-raspbian.img of=/dev/disk4

= Booting RPI =

Insert the sd-card and the power cable to boot the RPI with the newly created sd-card. Username for the console image is "root" and the password is blank.

To configure default settings for kolibre player you need to create a settings.ini on the boot partition.
Further instructions can be found on this page: https://github.com/kolibre/meta-kolibre/wiki/Configuring-kolibre-set-top-image

= Problem solving = 

== Openembedded is complaining on dash ==
The openembedded build environment only works with bash.

To work around this issue call "sudo dpkg-reconfigure dash" and select No when it asks you to install dash as /bin/sh.

This issue is described for Ubuntu and Debian here:
http://www.openembedded.org/wiki/OEandYourDistro#Ubuntu

== Audio noise during playback with narrator on raspberry pi==

The raspberry pi kernel from the dylan branch seem to have some issues with portaudio playback. The audio quality is much improved in newer kernels. To switch to a new kernel the following steps can be done.

* Change branch in meta-raspberrypi from dylan to master. Open file <code class="filename">sources/layers.txt</code> and change as branch for meta-raspberrypi layer as follows.
  - meta-raspberrypi,git://github.com/djwillis/meta-raspberrypi.git,dylan,HEAD
  + meta-raspberrypi,git://github.com/djwillis/meta-raspberrypi.git,master,HEAD

* From setup-scripts directory, update all repositories
  $ ./oebb.sh update
