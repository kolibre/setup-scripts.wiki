= Build Angstrom kolibre-set-top-image for Raspberry Pi=

This setup has been tested on Debian Wheezy and Squeeze. But it will 
probably work on all linux distributions supported by openembedded.

== Install build dependencies ==

 $ sudo apt-get install gawk wget git-core diffstat unzip texinfo \
 build-essential chrpath libsdl1.2-dev xterm uuid cvs bc vorbis-tools \
 sox espeak uuid-dev

== Configure bash ==
The openembedded build environment only works with bash.

To work around this issue call "sudo dpkg-reconfigure dash" and select No when it asks you to install dash as /bin/sh.

This issue is described for Ubuntu and Debian here: http://www.openembedded.org/wiki/OEandYourDistro#Ubuntu

== Build kolibre image ==
 
 $ git clone https://github.com/kolibre/setup-scripts
 $ cd setup-scripts
 $ git checkout origin/vadelma -t
 $ MACHINE=raspberrypi ./oebb.sh config raspberrypi
 $ MACHINE=raspberrypi ./oebb.sh bitbake kolibre-set-top-image

Tip! The build process takes several hours to complete. If you want to optimize the process you can increase the number of build and compile threads. Berfore executing the last command, open configuration file <code class="filename">conf/local.conf</code> and change the values for variables listed below.

<pre class="literallayout">
     BB_NUMBER_THREADS = "8"
     PARALLEL_MAKE = "-j 8"           
</pre>

Rule of thumb. Set the values to twice the number of cores on your build machine. For example, if the build machine has 4 cores, set both values to 8.