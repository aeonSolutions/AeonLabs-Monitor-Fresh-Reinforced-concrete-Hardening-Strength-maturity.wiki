The Smart Concrete Curing Monitor device has the ability to download and install other languages other than the default English language that is installed. 
To install another language into the smart device is required first the device to be configured and connected to a WIFI network with internet connectivity.  To download the language of your choice, on the serial terminal app type the following GBRL command:

                    - $lang dw [country code]            - Download a language pack to the smart device (requires internet conn.)

make sure the country code is a valid ISO 3166 country code. See a list [here](https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes). For example, to install a language pack for Japanese the command to type is `$lang dw jp`. To install a language pack for Swedish type `$lang dw se`. 

**Smart Device Language Selection**

                    - $lang set [country code]           - Change the smart device language