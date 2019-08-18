* Download the flash tool utility from espressif:
https://www.espressif.com/en/products/hardware/esp32/resources
* Uncompress the package
* Execute `flash_download_tools`
* Choose ESP32 DownloadTool

* Download the [OpenMQTTGateway binaries](https://github.com/1technophile/OpenMQTTGateway/releases) if not done
* Uncompress the package
* Set the files and the adress as below:
![](https://community.openmqttgateway.com/uploads/default/original/1X/14306852a48c1cccb315b345a15aceea753a47d0.png)
And set the parameters used by arduino IDE, we are able to upload to ESP32 a binary file containing OpenMQTTGateway.
* Set the config as above
* Connect your ESP32 board and select the COM port 
* Click on start
The upload details appears in the rear shell windows, you can see also the progress bar changing
* Once done the flash tool display "FINISH" like below
![](https://community.openmqttgateway.com/uploads/default/original/1X/4bed672d67da9c26d6db9fc802c82a4ad7e59a71.png)
