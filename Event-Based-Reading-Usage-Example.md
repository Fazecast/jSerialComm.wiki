If you would like to use the *jSerialComm* library in a completely asynchronous fashion, you can enable event-based callbacks via the [[addDataListener()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#addDataListener-com.fazecast.jSerialComm.SerialPortDataListener-]] method. This method takes your own custom callback object as a parameter which must implement the [[SerialPortDataListener|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPortDataListener.html]] interface.

In any of the event-driven callback modes, you can register your own custom callback to be triggered upon certain serial I/O events. Note that none of the timeouts you may have specified in an earlier call to [[setComPortTimeouts()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#setComPortTimeouts-int-int-int-]] will be adhered to in this mode.

The events you can listen for are:

#####*For Data Availability*#####

In this case, your callback will be triggered whenever there is **any** data available to be read over the serial port. Once your callback is triggered, you can optionally call [[bytesAvailable()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#bytesAvailable--]] to determine how much data is available to read, and you actually read the data using any of the `read()` or `readBytes()` methods.

To specify this mode of operation, you simply register a [[SerialPortDataListener|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPortDataListener.html]] that implements your custom callback using the [[addDataListener()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#addDataListener-com.fazecast.jSerialComm.SerialPortDataListener-]] method. Note that you must override the [[getListeningEvents()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPortDataListener.html#getListeningEvents--]] method to return [[LISTENING_EVENT_DATA_AVAILABLE|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#LISTENING_EVENT_DATA_AVAILABLE]] to enable this mode. Please refer to [[this|Event Based Reading Usage Example]] usage wiki for an example of how to use this functionality.

#####*For Write Status*#####

In this case, your callback will be triggered whenever all data you have written using any of the `write()` or `writeBytes()` methods has actually been transmitted.

Note that this mode of operation is only functional on Windows operating systems due to limitations in Linux's handling of serial writes.

To specify this mode of operation, you simply register a [[SerialPortDataListener|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPortDataListener.html]] that implements your custom callback using the [[addDataListener()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#addDataListener-com.fazecast.jSerialComm.SerialPortDataListener-]] method. Note that you must override the [[getListeningEvents()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPortDataListener.html#getListeningEvents--]] method to return [[LISTENING_EVENT_DATA_WRITTEN|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#LISTENING_EVENT_DATA_WRITTEN]] to enable this mode.

#####*For Full Packet Data Reception*#####

In this case, your callback will be triggered whenever a set amount of data has been read from the serial port. This raw data will be returned to you within your own callback, so there is no further need to read directly from the serial port.

To specify this mode of operation, you simply register a [[SerialPortPacketListener|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPortPacketListener.html]] that implements your custom callback using the [[addDataListener()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#addDataListener-com.fazecast.jSerialComm.SerialPortDataListener-]] method. Note that in order to enable this mode, you must override both the [[getListeningEvents()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPortDataListener.html#getListeningEvents--]] method to return [[LISTENING_EVENT_DATA_RECEIVED|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPort.html#LISTENING_EVENT_DATA_RECEIVED]] **and** the [[getPacketSize()|http://fazecast.github.io/jSerialComm/javadoc/com/fazecast/jSerialComm/SerialPortPacketListener.html#getPacketSize--]] method to return the number of data bytes you expect receive when your callback is triggered. Please refer to [[this|Event Based Reading Usage Example]] usage wiki for an example of how to use this functionality.

```
SerialPort comPort = SerialPort.getCommPorts()[0];
comPort.openPort();
comPort.setComPortTimeouts(SerialPort.TIMEOUT_READ_SEMI_BLOCKING, 100, 0);
try {
   while (true)
   {
      byte[] readBuffer = new byte[1024];
      int numRead = comPort.readBytes(readBuffer, readBuffer.length);
      System.out.println("Read " + numRead + " bytes.");
   }
} catch (Exception e) { e.printStackTrace(); }
```

If you would like to ensure that the `readBytes()` call **never** returns until at least a single data byte has been read, simply replace the `setComPortTimeouts()` line with the following:

```
comPort.setComPortTimeouts(SerialPort.TIMEOUT_READ_SEMI_BLOCKING, 0, 0);
```