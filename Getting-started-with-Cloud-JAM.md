Cloud-JAM is the product accelerator (production grade solution) of ST functional pack P-NUCLEO-CLD1 that combines:

- NUCLEO F401RE
- NUCLEO SHIELD IKS01A2
- NUCLEO SHIELD NFC01A1
- NUCLEO SHIELD IDW01M1

At a firmware level the Cloud-JAM works the same way as those 4 hardware combined.

It means that any tutorial or guide regarding the **Nucleo F401RE** can work on Cloud-JAM.

This is a guide that aims to help those that are not familiar with stm32.



## STEP 1 - Install the IDE

There are many IDEs that can work with Cloud-JAM, like IAR WorkBench, Keil, mbed, Platformio and more.

In this guide we will download **System Workbench for STM32**, a free IDE based on Eclipse provided by ST that allows build and debug completely for free.

You need to register [here](http://www.openstm32.org/Downloading+the+System+Workbench+for+STM32+installer) and follow the installation guide.

When prompted to install some drivers say always "Yes".



## STEP 2 -  Download the example

ST provides a cool example for the Nucleo F401RE (and so, for Cloud-JAM too) that connects the board to IBM Watson Cloud using the MQTT protocol.

The example will register the board on IBM using the board's UUID and by using the NFC of your smartphone you will get a URL where you can see all the data read from the Cloud-JAM.

Download [this](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/getting-started-res/en.fp-cld-watson1.zip) and extract the archive.

**Note**: You can also get the example [here](http://www.st.com/en/embedded-software/fp-cld-watson1.html) by registering on ST website.



## STEP 3 - Import the project

1) Open System Workbench

![s1](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/getting-started-res/s1.png)

2) File -> Open Project from File System

3) Click "Directory" and navigate down to the following folder:

*STM32CubeFunctionPack\_WATSON1\_F4\_V2.1.0\Projects\\Multi\Applications\MQTT_IBM\SW4STM32\STM32F401RE-Nucleo\STM32F4xx-Nucleo-MQTT_IBM*

![s2](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/getting-started-res/s2.png)

4) Click "Finish"

The Cloud-JAM ships the sensors from IKS01A2, but the project defaults to IKS01A1 (older sensor shield). So we need to change the build configuration.

5) Left click on the main project folder and click "Properties" on the bottom.

6) Select "C/C++ Build"

7)  Click "Manage configuration"

8) Select IKS01A2 and click"Set as Active"

9) Select IKS01A1 and click "Delete"

You should get the following:

![s3](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/getting-started-res/s3.png)

Click "Apply" and "Ok"



## STEP 4 - Configure the credentials

The project allows you to configure Wi-Fi SSID and password via NFC but this time we will configure the credentials by code.

1) Open *main.c* and go at line 211

2) Fill **ssid** and **seckey** with your credentials.

![s4](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/getting-started-res/s4.png)

If ssid and seckey are NULL, credentials will be read from flash memory (or can be programmed via NFC).

## STEP 5 - Run the application

1) Plug the Cloud-JAM with the USB cable

2) Click Run->Run

When the deploy is finished take your smartphone (NFC must be enabled!) and put it very near the Cloud-JAM.

The smartphone should ask you to open a webpage.

After some seconds you should get the data on the cloud.

![s5](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/getting-started-res/s5.png)

If you have some problems or your smartphone does not have NFC, you can see the URL and some other debug information on the Virtual COM.

1) Install [TeraTerm](https://osdn.net/projects/ttssh2/releases/)

2) Setup->Serial Port

3) Detect in which COM your Cloud-JAM is, if you have more then one you can unplug the board and plug it again to see what COM gets added.

4) Set the serial port settings:

![s6](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/getting-started-res/s6.png)

5) Press "OK"

6) Click the "RESET" button on the Cloud-JAM

![s7](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/getting-started-res/s7.png)



## Common issues

Using Eclipse on windows you may get some strange error during the build like "missing dependency file xxxx.d". That's due to windows having problems with long paths.

Try to move the project to a directory closer to the drive, like C:/TEST

## Additional information about the example

As said before, the example was created for Nucleo F401RE by ST. You can find a lot of information on their website:

http://www.st.com/en/embedded-software/fp-cld-watson1.html

The quick start guide explain also how you can program the Wi-Fi credential via NFC.



## More examples

[Mems examples](http://www.st.com/en/embedded-software/x-cube-mems1.html) with [GUI software](http://www.st.com/en/embedded-software/unicleo-gui.html)

[Wifi examples](http://www.st.com/content/st_com/en/products/embedded-software/mcus-embedded-software/stm32-embedded-software/stm32cube-expansion-software/x-cube-wifi1.html)

[NFC examples](http://www.st.com/content/st_com/en/products/embedded-software/mcus-embedded-software/stm32-embedded-software/stm32cube-expansion-software/x-cube-nfc1.html)

[Nucleo F4 general examples](http://www.st.com/content/st_com/en/products/embedded-software/mcus-embedded-software/stm32-embedded-software/stm32cube-embedded-software/stm32cubef4.html)