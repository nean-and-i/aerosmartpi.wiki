# serial interface 

## serial settings

I use following serial options on in the python script 

```python
#initialization and open the port
ser = serial.Serial()
ser.port = "/dev/ttyUSB0"
ser.baudrate = 115200
ser.bytesize = serial.EIGHTBITS     #number of bits per bytes
ser.parity = serial.PARITY_NONE     #set parity check: no parity
ser.stopbits = serial.STOPBITS_ONE  #number of stop bits
#ser.timeout = None                 #block read
ser.timeout = 0                     #non-block read
#ser.timeout = 2                    #timeout block read
ser.xonxoff = True                  #disable software flow control
ser.rtscts = False                  #disable hardware (RTS/CTS) flow control
ser.dsrdtr = False                  #disable hardware (DSR/DTR) flow control
ser.writeTimeout = 2                #timeout for write
```

## settings on the aerosmart device
no further settings required

please use the serial communication with care and on your own risk!
In case you change something on the communications it is very important that you understand what you are doing else you might break/brick your device, even it never happened to me.

I haven't experienced much difference, but it could possibly help to switch _Serial Interface_ to _Debug Mode_ on your device panel.

```
ID130:M:LU
27/27
Betriebsart: Serial Interface
Debug Mode
```




