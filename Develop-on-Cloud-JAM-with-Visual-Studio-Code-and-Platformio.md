[Platformio IDE](http://platformio.org) allows you to develop on Cloud-JAM using Visual Studio Code and many other IDEs

## 1. Requirements

* Install [Visual Studio Code](https://code.visualstudio.com/)
* Install Python 2.7
* Install Platformio IDE plugin

![](http://cdn.platformio.org/images/platformio-ide-vscode-pkg-installer.eb69eca2.png)

## 2. Dowload the example

`git clone https://github.com/rushup/Cloud-JAM-Platformio.git`

and open the downloaded folder with Visual Studio Code.

Now Platformio will install the toolchain and all the libraries, it will take a while.

The project has different entry points configurable in _main.h_

## 3. Update and debug options

To configure the project open the _platformio.ini_ file:

```bash
upload_port = H:/  #TO CHANGE WITH THE LABEL OF THE BOARD

monitor_port = COM5 #SERIAL PORT USED TO DEBUG

monitor_baud = 9600
```

## 4. Run the sample

Click the build button:

![](http://docs.platformio.org/en/latest/_images/platformio-ide-vscode-toolbar.png)

* PlatformIO: Build
* PlatformIO: Upload
* PlatformIO: Clean
* PlatformIO: Run Other Tasks
* Initialize new PlatformIO Project or Update existing...
* Library Manager
* Serial Port Monitor
* PIO Terminal

Visit [here](http://docs.platformio.org/en/latest/ide/vscode.html) for additional informations of the IDE.

## 5. Framework information

The downloaded project use the mbed framework, but you can also build your own project using STM32Cube or StdLib libraries.

Check [here](https://developer.mbed.org/handbook/mbed-SDK) to have a documentation of the framework.
