## Develop on Cloud-JAM with Visual Studio Community

We can also develop on Cloud-JAM using Visual Studio Community 2017 thanks to the [VisualGDB](https://visualgdb.com/) addon.
This addon installs all the libraries and toolchains required for development on STM32 and others.

#### Requirements

- Visual Studio Community 2017

  - Visual C++ support must be installed

- [TeraTerm](https://ttssh2.osdn.jp/index.html.en)

- FP-CLD-AZURE1-VSGDB functional pack ported to VisualGDB [Download here](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/vs-res/FP-CLD-AZURE1-VSGDB.zip)

  This application embeds all the drivers of the Cloud-JAM in a single project.



#### STEP 1: Install VisualGDB

![s1](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/vs-res/s1.png)

![s2](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/vs-res/s2.png)

Select "Custom installation":

![s4](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/vs-res/s4.png)

![s3](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/vs-res/s3.png)

Disable android support:

![s4](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/vs-res/s4.png)



Now restart Visual Studio.



**Note**: VisualGDB is not free, but you can do a 30 day trial.



#### STEP 2: Install toolchain

Select:

- File->New Project->VisualGDB->Embedded Project Wizard
- Select a project path **WITHOUT SPACE**

Click Next until you get "Device selection tab"

From the dropdown list select "ARM (will be automatically installed)" and press Install

![s4.1](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/vs-res/s4.1.png)

Now click "Cancel", we only needed to install the toolchain.



#### STEP 2: Load the sample

Open the FP-CLD-AZURE1-VSGDB project with visual studio.

Go to Project -> VisualGDB Project Properties -> MSBuild Settings



Click on "The 'Toolchain' property is not set correctly. Click to repair", and then "Apply"

![s5](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/vs-res/s5.png)

Select Debug Settings, install OpenOCD and set the following configuration:

![s6](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/vs-res/s6.png)

![s7](https://raw.githubusercontent.com/wiki/rushup/cloud-jam/vs-res/s7.png)

And then Apply.



#### STEP3: Run the sample

Plug the Cloud-JAM with a Micro-USB cable, and then Click 'Debug'.

The application should now be downloaded into the board.

Open a terminal like TeraTerm and check the debug information with the following parameters:

- BaudRate : 460800
- Data : 8 bit
- Parity : none
- Stop : 1 bit
- Flow Control : none

#### MORE

Fore more information about Azure IoT Hub [click here](https://catalog.azureiotsuite.com/details?title=Cloud_JAM)

Like NUCLEO-F401RE the Cloud-JAM supports many ides focused on firmware developing ( IAR, KEIL, SW4STM32). You can find all the samples and functional packs on ST website [HERE](http://www.st.com/en/evaluation-tools/p-nucleo-cld1.html).