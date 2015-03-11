Although this library was designed to be as simple and flexible as possible, you can actually enable a number of different modes of operation via manipulation of the serial port timeout values and the interface through which you choose to access the serial port.

The following list indicates the modes of operation possible using this library, as well as a description of what each mode entails and how to enable it:

  * [Non-Blocking Mode](#non-blocking-mode)
  * [Read Semi-Blocking Mode](#non-blocking-mode)
  * [Read/Write Semi-Blocking Mode](#non-blocking-mode)
  * [Read Semi-Blocking/Write Full-Blocking Mode](#non-blocking-mode)
  * [Read Full-Blocking Mode](#non-blocking-mode)
  * [Read Full-Blocking/Write Semi-Blocking Mode](#non-blocking-mode)
  * [Read/Write Full-Blocking Mode](#non-blocking-mode)
  * [Event-Driven Callback Mode](#non-blocking-mode)
    * [For Data Availability](#non-blocking-mode)
    * [For Full Packet Reception](#non-blocking-mode)
    * [For Write Status](#non-blocking-mode)

----
####Non-Blocking Mode####

####Read Semi-Blocking Mode####

####Read/Write Semi-Blocking Mode####

####Read Semi-Blocking/Write Full-Blocking Mode####

####Read Full-Blocking Mode####

####Read Full-Blocking/Write Semi-Blocking Mode####

####Read/Write Full-Blocking Mode####

####Event-Driven Callback Mode####

#####For Data Availability#####
#####For Full Packet Reception#####
#####For Write Status#####

Specify which modes cannot be mixed

If you enter event-driven mode, you cannot be in non-blocking mode, will automatically switch to ...

Give links to Usage Example for each mode