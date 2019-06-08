# modes

The script covers readout for both LU (ventilation == Lüftung) & WP (heatpump == Wärmepumpe)

## LU
`LU ID = 130`


## WP

`WP ID = 140`


In case your aerosmart device just support LU, you just need to comment out (disable) or remove the Register lines in the beginning of the script that mention WP.
(Of course one can refactoring the code and implement it in a more convenient way eg. via switch, or consider to user areosmartty.py instead)


```python
# WP
REG['boilertemp.value'] = str(WP) + " " + str(212+1)
REG['boilerwaermepumpetemp.value'] = str(WP) + " " + str(214+1)
REG['waermepumpestatus.value'] = str(WP) + " " + str(1044+1)
REG['boilerverdampfregistertemp.value'] = str(WP) + " " + str(210+1)
# WP HST
REG['heizungplusstatus.value'] = str(WP) + " " + str(5492+1)
REG['heizstufe1anforderungstatus.value'] = str(WP) + " " + str(1032+1)
# = K-HST2 = PTC
REG['heizstufe2anforderungstatus.value'] = str(WP) + " " + str(1034+1)
# badplusstatu == elektroheizstababforderung == boilerheizstababforderung
#REG['badplusstatus.value'] = str(WP) + " " + str(5036+1)
REG['boilerheizstabanforderungstatus.value'] = str(WP) + " " + str(1038+1)
```
