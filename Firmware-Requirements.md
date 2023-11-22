 [Index](https://github.com/aeonSolutions/AeonLabs-Monitor-Fresh-Reinforced-concrete-Hardening-Strength-maturity/wiki) >> Firmware Requirements


<div align="right">
 <a href="https://translate.google.com/translate?sl=en&tl=pt&hl=en&u=https://github.com/aeonSolutions/AeonLabs-Monitor-Fresh-Reinforced-concrete-Hardening-Strength-maturity/wiki&client=webapp">Change language</a> <br>
Last update 22-11-2023
</div>

<br>

## Firmware Download / Burner

To program the smart DAQ device for concrete monitoring **using USB serial interface** is necessary a Firmware downloader device able to download into it a binary program. 

Anyone can use the PCB available on this repository [AeonLabs-MCU-Burner-USB-to-UART-TTL](https://github.com/aeonSolutions/AeonLabs-MCU-Burner-USB-to-UART-TTL) to fabricate a USB to UART MCU program downloader. Compatible with Arduino Studio, VS Code, and Visual Studio programming IDEs (among many others). 

Those who prefer buying already assembled, ready-to-deploy, and do live monitoring at a construction site can buy at my [Tindie store](https://www.tindie.com/stores/aeonlabs/).  

<p align="center">
   <img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/progIDE.png" width=400>
</p>

<br />

The standard OEM firmware code is available [here](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/releases) on the repository for anyone to download and use. It can be installed using 
- the onboard UART SH 8-pin connector
- Over the Air (OTA) using a WIFI network with internet connectivity

<br>

### Partition Table for hardware with 8MB Flash SPI onboard

The 8MB version of the hardware electronics has available approx. 1.8Mb of local storage. Below is the partition table required.

```
# Name,   Type, SubType,  Offset,   Size,  Flags
nvs,      data, nvs,      0x9000,   0x5000,
otadata,  data, ota,      0xe000,   0x2000,
factory,  app,  factory,  0x10000,    0x1C0000,
ota_0,    app,  ota_0,     ,    0x1C0000,
ota_1,    app,  ota_1,     ,    0x1C0000,
eeprom,   data, 0x99,      , 0x10000,
storage,  data, fat,       ,  0x1C0000,
```


<br>
<br>