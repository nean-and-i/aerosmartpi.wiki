# Workflow

## aerosmartpi:
connect Rasperry pi via USB cable to the D&W unit's maintanance USB socket, which is a serial interface.
cronjob triggers aeroserial.py to safely readout the unit and saves output to a file "/var/lib/munin-node/plugin-state/dw.state" (and sdtout)

D&W -> USB -> /dev/USBtty01 -> crontab:\*5m:aeroserial.py -> /var/lib/munin-node/plugin-state/dw.state

## fhempi:
A remote Raspberry Pi that hosts fhem is periodically pulling the dw.state file (aeroserial.py output) and make it available for fhem CustomReadings function.

aerosmartpi:/var/lib/munin-node/plugin-state/dw.state -> ssh -> crontab:\*5m:/opt/fhem/dwlog.sh -> /opt/fhem/log/dw-<YYYY-MM>.log -> fhem:CustomReadings

Via fhem a system function can be used to trigger a remote command (aerosmartty.py) on the Aerosmart Pi to control the d&w unit.

fhem:dummy -> define Luefterstufe_3 notify Luefterstufe:3 {system('ssh pi@<aerosmartpi> "/usr/local/bin/aerosmartty.py -t 130 -m 5002 -v 3"');;}

