If you would like to use the *jSerialComm* library in a completely asynchronous fashion, you can enable event-based callbacks via the [[addDataListener()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#addDataListener-com.fazecast.jSerialComm.SerialPortDataListener-]] method. This method takes your own custom callback object as a parameter which must implement the [[SerialPortDataListener|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPortDataListener.html]] interface.

In any of the event-driven callback modes, you can register your own custom callback to be triggered upon certain serial I/O events. Note that none of the timeouts you may have specified in an earlier call to [[setComPortTimeouts()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#setComPortTimeouts-int-int-int-]] will be adhered to in this mode.

The events you can listen for are:

  * Data Available for Reading ([[SerialPort.LISTENING_EVENT_DATA_AVAILABLE|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#LISTENING_EVENT_DATA_AVAILABLE]]),
  * Data Writing Successful ([[SerialPort.LISTENING_EVENT_DATA_WRITTEN|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#LISTENING_EVENT_DATA_WRITTEN]]), and
  * Fixed-Length Data Packet Received ([[SerialPort.LISTENING_EVENT_DATA_RECEIVED|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#LISTENING_EVENT_DATA_RECEIVED]])

####Data Available for Reading Example####

In this case, your callback will be triggered whenever there is **any** data available to be read over the serial port. Once your callback is triggered, you can optionally call [[bytesAvailable()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#bytesAvailable--]] to determine how much data is available to read, and you must actually read the data using any of the `read()` or `readBytes()` methods.

The following example shows how to use this event trigger:

#####Data Writing Successful Example#####

In this case, your callback will be triggered whenever all data you have written using any of the `write()` or `writeBytes()` methods has actually been transmitted.

Note that this mode of operation is only functional on Windows operating systems due to limitations in Linux's handling of serial writes.

The following example shows how to use this event trigger:

#####Fixed-Length Data Packet Received#####

In this case, your callback will be triggered whenever a set amount of data has been read from the serial port. This raw data will be returned to you within your own callback, so there is no further need to read directly from the serial port.

*Note* that in this case, you must implement the [[SerialPortPacketListener|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPortPacketListener.html]] which is itself a sub-class of the [[SerialPortDataListener|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPortDataListener.html]].

The following example shows how to use this event trigger: