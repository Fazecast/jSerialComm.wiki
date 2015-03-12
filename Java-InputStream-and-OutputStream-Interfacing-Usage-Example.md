If you prefer to use the standardized Java [[InputStream|http://docs.oracle.com/javase/7/docs/api/java/io/InputStream.html]]/[[OutputStream|http://docs.oracle.com/javase/7/docs/api/java/io/OutputStream.html]] interfaces to interact with the serial port, you can do so by requesting these interfaces directly from the [[SerialPort|d]] object as follows:

```
SerialPort comPort = SerialPort.getCommPorts()[0];
comPort.openPort();
comPort.setComPortTimeouts(SerialPort.TIMEOUT_READ_BLOCKING, 100, 0);
InputStream in = comPort.getInputStream();
try
{
   for (int j = 0; j < 1000; ++j)
      System.out.print((char)in.read());
   in.close();
} catch (Exception e) { e.printStackTrace(); }
```