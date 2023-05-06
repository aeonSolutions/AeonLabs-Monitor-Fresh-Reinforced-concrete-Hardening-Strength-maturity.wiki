The Smart Concrete Curing Monitor device has the ability to download and install other languages other than the default English language that is installed. 

<br>

**Smart Device Language Pack Instalation**

To install another language into the smart device is required first the device to be configured and connected to a WIFI network with internet connectivity.  To download the language of your choice, on the serial terminal app type the following GBRL command:

<br>

                    - $lang dw [country code]            - Download a language pack to the smart device (requires internet conn.)

<br>

Ensure the country code is a valid [ISO 3166 country code](https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes) code. For example, to install a language pack for Japanese the command to type is `$lang dw jp`. To install a language pack for Swedish type `$lang dw se`. 

<br>

During installation, the smart device will make a request to GitHub to download 2 files. One is located in the [translation](https://github.com/aeonSolutions/aeonlabs-ESP32-C-Base-Firmware-Libraries/tree/main/translation) folder located on the [ESP32 C++ Base Firmware Libraries](https://github.com/aeonSolutions/aeonlabs-ESP32-C-Base-Firmware-Libraries#readme) repository.  And the second is located in the [translation](https://github.com/aeonSolutions/AeonLabs-Monitor-Fresh-Reinforced-concrete-Hardening-Strength-maturity/tree/main/translation) folder of this repository. 

<br>

**Smart Device Language Pack Selection**

After the installation of a language pack, the language will be available to select and use. To change the smart device's language type the following $GBRL command on an Serial Terminal app. Again, make sure the country code is a valid [ISO 3166 country code](https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes) code. For example, to select the Japanese language pack the command to type is `$lang set jp`. To select the Swedish language pack type `$lang set se`. 

                    - $lang set [country code]           - Change the smart device language


<br>
<br>

