Although this library was designed to be as simple and flexible as possible, you can enable a number of different modes of operation via manipulation of the serial port timeout values and the interface through which you choose to access the serial port.

The following list indicates the modes of operation possible using this library, as well as a description of what each mode entails and how to enable it:

  * [Non-Blocking Mode](#non-blocking-mode)
  * [Read Semi-Blocking Mode](#read-semi-blocking-mode)
  * [Read/Write Semi-Blocking Mode](#readwrite-semi-blocking-mode)
  * [Read Semi-Blocking/Write Full-Blocking Mode](#read-semi-blockingwrite-full-blocking-mode)
  * [Read Full-Blocking Mode](#read-full-blocking-mode)
  * [Read Full-Blocking/Write Semi-Blocking Mode](#read-full-blockingwrite-semi-blocking-mode)
  * [Read/Write Full-Blocking Mode](#readwrite-full-blocking-mode)
  * [Event-Driven Callback Mode](#event-driven-callback-mode)
    * [For Data Availability](#for-data-availability)
    * [For Full Packet Reception](#for-full-packet-reception)
    * [For Write Status](#for-write-status)

----
####Non-Blocking Mode####

In non-blocking mode, a call to any of the `read()` or `readBytes()` methods will return immediately with any available data. If no data is available, it will return immediately with a 0 to indicate no data.

The only caveat is that a call to the Java [[InputStream.read()|http://docs.oracle.com/javase/7/docs/api/java/io/InputStream.html#read()]] function will still block until the next byte of data is available. This occurs in order to adhere to the Java standard.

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