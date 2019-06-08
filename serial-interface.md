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


## demystify communication 

alright, so how does this actually work.

It is quite simple, basically there are 2 modes:
* read
* write

If you want to read out a register of a certain module (LU=130/WP=140) you have to write a <value> to the serial bus which consists of the module code (130 or 140) and the related `<number for the register> + 1`

**+1** ->  this is very, very important, else it would be a write operation without value and might overwrite registers or lead to malfunction!

so in case of readout inhouse temperature which is register number "200" of the "LU" module you have to write a value of "130 201" into the bus.

example:

REG['innentemp.value'] = str(LU) + " " + str(200+1)
Serial bus -> "130 201"

if you use aerosmartty.py a more lowlevel command this would look like

```bash
root@aerosmartpi:~# /root/aerosmartty.py -t 130 -m 201
130
################################################################################
# LOCK aeroserial
################################################################################
write data: 130 201
OK:
130 201 25736
```
here you can see you will get back following
```
130 201 25736
```

`25736` is the temperature value and needs to be divided by 1.000 to get the human readable value `25,73C`



### pyserial
manual readout via pyserial:

on pyserial enter "130 201" and you'll get back the values from the device as shown below:

```bash
root@aerosmartpi:~# miniterm.py -p /dev/ttyUSB0 -b 115200
--- Miniterm on /dev/ttyUSB0: 115200,8,N,1 ---
--- Quit: Ctrl+]  |  Menu: Ctrl+T | Help: Ctrl+T followed by Ctrl+H ---
130 201 25789
130 201 25789
```
