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

Note that no matter what mode you choose, a caveat is that any call to the Java [[InputStream.read()|http://docs.oracle.com/javase/7/docs/api/java/io/InputStream.html#read()]] function will always block forever until the next byte of data is available. This occurs in order to adhere to the Java standard.

Specify what the defaults are.

----
####Non-Blocking Mode####

In non-blocking mode, a call to any of the `read()` or `readBytes()` methods will return immediately with any available data. If no data is available, it will return immediately with a 0 to indicate no data.

To specify this mode of operation, you must call the [[setComPortTimeouts()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#setComPortTimeouts-int-int-int-]] method with a timeout mode of [[TIMEOUT_NONBLOCKING|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#TIMEOUT_NONBLOCKING]].

####Read Semi-Blocking Mode####

In this mode, a call to any of the `read()` or `readBytes()` methods will block until the number of milliseconds specified by the *newReadTimeout* parameter have elapsed **or** at least 1 byte of data can be read.

To specify this mode of operation, you must call the [[setComPortTimeouts()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#setComPortTimeouts-int-int-int-]] method with a timeout mode of [[TIMEOUT_READ_SEMI_BLOCKING|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#TIMEOUT_READ_SEMI_BLOCKING]].

####Read/Write Semi-Blocking Mode####

In this mode, a call to any of the `read()`, `readBytes()`, `write()`, or `writeBytes()` methods will block until the number of milliseconds specified by the *newReadTimeout* or *newWriteTimeout* parameters have elapsed **or** at least 1 byte of data can be read or written.

To specify this mode of operation, you must call the [[setComPortTimeouts()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#setComPortTimeouts-int-int-int-]] method with an OR'd timeout mode of [[TIMEOUT_READ_SEMI_BLOCKING &#124; TIMEOUT_WRITE_SEMI_BLOCKING|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#TIMEOUT_READ_SEMI_BLOCKING]].

####Read Semi-Blocking/Write Full-Blocking Mode####

In this mode, a call to any of the `read()` or `readBytes()` methods will block until the number of milliseconds specified by the *newReadTimeout* parameter have elapsed **or** at least 1 byte of data can be read. A call to any of the `write()` or `writeBytes()` methods will block until the number of milliseconds specified by the *newWriteTimeout* parameter have elapsed **or** the total number of requested bytes can be written.

To specify this mode of operation, you must call the [[setComPortTimeouts()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#setComPortTimeouts-int-int-int-]] method with an OR'd timeout mode of [[TIMEOUT_READ_SEMI_BLOCKING &#124; TIMEOUT_WRITE_BLOCKING|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#TIMEOUT_READ_SEMI_BLOCKING]].

####Read Full-Blocking Mode####

In this mode, a call to any of the `read()` or `readBytes()` methods will block until the number of milliseconds specified by the *newReadTimeout* parameter have elapsed **or** the total number of requested bytes can be read.

To specify this mode of operation, you must call the [[setComPortTimeouts()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#setComPortTimeouts-int-int-int-]] method with a timeout mode of [[TIMEOUT_READ_BLOCKBLOCKING|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#TIMEOUT_READ_BLOCKING]].

####Read Full-Blocking/Write Semi-Blocking Mode####

In this mode, a call to any of the `read()` or `readBytes()` methods will block until the number of milliseconds specified by the *newReadTimeout* parameter have elapsed **or** the total number of requested bytes can be read. A call to any of the `write()` or `writeBytes()` methods will block until the number of milliseconds specified by the *newWriteTimeout* parameter have elapsed **or**at least 1 byte of data can be written.

To specify this mode of operation, you must call the [[setComPortTimeouts()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#setComPortTimeouts-int-int-int-]] method with an OR'd timeout mode of [[TIMEOUT_READ_BLOCKING &#124; TIMEOUT_WRITE_SEMI_BLOCKING|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#TIMEOUT_READ_BLOCKING]].

####Read/Write Full-Blocking Mode####

In this mode, a call to any of the `read()`, `readBytes()`, `write()`, or `writeBytes()` methods will block until the number of milliseconds specified by the *newReadTimeout* or *newWriteTimeout* parameters have elapsed **or** the total number of requested bytes can be read or written.

To specify this mode of operation, you must call the [[setComPortTimeouts()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#setComPortTimeouts-int-int-int-]] method with an OR'd timeout mode of [[TIMEOUT_READ_BLOCKING &#124; TIMEOUT_WRITE_BLOCKING|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#TIMEOUT_READ_BLOCKING]].

####Event-Driven Callback Mode####

#####For Data Availability#####
#####For Full Packet Reception#####
#####For Write Status#####

If you enter event-driven mode, you cannot be in non-blocking mode, will automatically switch to ...