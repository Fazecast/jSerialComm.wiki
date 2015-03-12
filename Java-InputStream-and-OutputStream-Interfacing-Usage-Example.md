If you prefer to use the standardized Java [[InputStream|d]]/[[OutputStream|d]] interfaces to interact with your serial port, you can do so with requesting these interfaces directly from the COM port object, as follows:

InputStream in = comPort.getInputStream();
try
{
   for (int j = 0; j < 1000; ++j)
      System.out.print((char)in.read());
   in.close();
} catch (Exception e) { e.printStackTrace(); }
		