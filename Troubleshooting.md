**1) Some flow control modes do not seem to be working correctly.**

 Some operating systems do not support all of the reported flow control modes. The following list shows which modes are supported by which OS's:

  * *Windows*: CTS, RTS/CTS, DSR, DTR/DSR, Xon, Xoff, Xon/Xoff
  * *Mac*: RTS/CTS, Xon, Xoff, Xon/Xoff
  * *Linux*: RTS/CTS, Xon, Xoff, Xon/Xoff

----
**2) The library does not seem to be working under my Linux distribution. The _open()_ function always returns *false*, or it prints out an error about "permission denied."**

 Serial port access is limited to certain users and groups in Linux. To remedy this, open a terminal and enter the following commands.  Don't worry if some of the commands fail. All of these groups may not exist on every Linux distro. (Note, this process must only be done once for each user):

  * `sudo usermod -a -G uucp` *username*
  * `sudo usermod -a -G dialout` *username*
  * `sudo usermod -a -G lock` *username*
  * `sudo usermod -a -G tty` *username*

Replace the *username* parameter with your current username. (If you are not sure what your username is, type `whoami` and it will tell you.) If you are using SUSE 11.3 or higher, replace the '-a -G' flags with a single '-A' flag. Log out and you should have access to the serial port after logging back in.

----
**3) I am a Linux user using event-based I/O with this library, and the LISTENING_EVENT_DATA_WRITTEN event never seems to trigger my callback.**

This is not a bug, but rather a limitation of the Linux operating system. All read-based listening events should operate correctly; however, the operating system does not provide feedback about the success or failure of a write operation.

----