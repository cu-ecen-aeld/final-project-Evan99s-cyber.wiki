
---

**Shared Schedule Board:** [Project & Tasks](https://github.com/users/Evan99s-cyber/projects/2)

The goal here is to make the C program act like a native Linux service and set up a workflow so you never have to reflash the SD card just to test a code change.

**Step 5: SysVinit Script Implementation**
* You need to write the shell script that Linux will run during the boot sequence.

* Create a file named S99socketserver (the S99 tells Linux to run it at the very end of the boot process).

* Inside the script, define a start() block that uses start-stop-daemon -S -b -x /usr/bin/socketserver. The -b flag is critical—it pushes your C program to the background. If you forget it, your Pi will freeze on the boot screen forever waiting for your infinite while(1) loop to finish.

* Define a stop() block using start-stop-daemon -K -x /usr/bin/socketserver to kill it.

**Step 6: Root Filesystem Overlay Setup**
* Now you need to tell Buildroot to bake that script into the operating system.

* In your Buildroot directory, create the overlay folder structure: mkdir -p board/raspberrypi/rootfs_overlay/etc/init.d/

* Copy your S99socketserver script into that init.d directory. Make sure it is executable (chmod +x).

* Run make menuconfig. Go to System configuration -> Root filesystem overlay directories and type in the path to your overlay folder (board/raspberrypi/rootfs_overlay).

* Save the config, build the image, and flash it. Your Pi will now start your server automatically on boot!

**Step 7: Rapid Iteration (SCP) Pipeline**
* Once the Pi is on the network, stop flashing SD cards. Do this instead:

* When you change your C code on your VM, compile it directly using the Buildroot toolchain:
* /path/to/buildroot/output/host/bin/arm-linux-gcc yourcode.c -o socketserver

* Push the compiled binary directly to the live Pi:
* scp socketserver root@<pi-ip-address>:/usr/bin/

* SSH into the Pi and restart the service:
* /etc/init.d/S99socketserver restart