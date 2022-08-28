# How to build flash and use examples on Windows with MounRiver Studio IDE
## Build the firmware source code for HydraUSB3(CH569W MCU) with with MounRiver Studio IDE
### How to build the firmware source code for HydraUSB3(CH569 MCU) with MounRiver Studio(Eclipse based) IDE
It is recommended to use MounRiver Studio "Embedded RISC-V IDE" or "RISC-V IDE (Community)" to build the source code 
* See http://www.mounriver.com/download
* Windows 10 x64 + MounRiver Studio V181 tested with success
* Windows 10 x64 + MounRiver Studio Community Win V120 tested with success

### Prerequisites
* Install [MSYS2/MINGW64](https://www.msys2.org/)
  * Follow all the steps including "Now MSYS2 is ready for you. You will probably want to install some tools and the mingw-w64 GCC to start compiling:" 
    * `pacman -S --needed base-devel mingw-w64-x86_64-toolchain`
* Start mingw64
* Prerequisites
  * Install git
    * `pacman -S git`

### Clone the hydrausb3_fw repository with git
* Start mingw64
```
cd ~
git clone --recursive https://github.com/hydrausb3/hydrausb3_fw.git
```

### Import examples project(s) in MounRiver Studio (it is based on Eclipse IDE)
* Launch MounRiver Studio (any version MounRiver Studio V181 or MounRiver Studio Community V120 the interface is the same)
  * Select a directory workspace (use the default one)
  * Select Menu `File` => `Import...`
    * In Import Windows choose `General` => `Existing Projects into Workspace`
      * Select `Next >`
      * A window `Import Projects` appears
        * Click on  `Browse` near "Select root directory:" and choose `hydrausb3_fw` directory
          * Click on `Select Folder`
        * Select the different project(s) you want to import (in `Projects`)
        * Click on `Finish`
  * Project Explorer now show all imported projects
    * Left Click on any project (or choose multiple projects too) to highlight them
    * Right click on the highlighted project and choose `Build Project` or `Build Projects`
    * If all is ok the project shall build fine and display in `Console` "Build Finished. 0 errors, 0 warnings."

### How to flash the firmware for HydraUSB3(CH569 MCU) with In-system programming(ISP) tool(over USB)
#### Windows with MounRiver Studio IDE
* Windows 10 x64 + MounRiver Studio V181 execute menu Tools => WCH In-System Programmer
  * See also https://github.com/hydrausb3/wch-isp
* Windows 10 x64 + MounRiver Studio Community Win V120 does not include WCHISPTool / wch-isp so it shall be downloaded and installed
  * See https://github.com/hydrausb3/wch-isp
     * It is the recommended to use the open source multiplatform(Linux&Windows) command line tool wch-isp to flash the HydraUSB3 CH569W chipset
  	 * Example usage: wch-isp.exe -vr flash fullpath/file.bin
  	 * Example usage with HydraUSB3_Blink_ULED with MSYS2/MINGW64: 
	   * `./wch-isp -vr flash ~/hydrausb3_fw/HydraUSB3_Blink_ULED/build/HydraUSB3_Blink_ULED.bin`	 
  * See alternative application https://www.wch.cn/downloads/WCHISPTool_Setup_exe.html

## Flash and use hydrausb3_fw example(s) with wch-isp with [MSYS2/MINGW64](https://www.msys2.org/)
### Prerequisites
* Install pkg-config and libusb-1.0-0-dev
  * `pacman -S mingw-w64-x86_64-pkgconf mingw-w64-x86_64-libusb`

### Clone & build wch-isp
* Start mingw64
```
cd ~
git clone --recursive https://github.com/hydrausb3/wch-isp.git
cd wch-isp
make
```
### Flash and use hydrausb3_fw example
1. On HydraUSB3 (disconnect any cable/power supply) and add a Jumper on `Flash Mode P3`
1. Connect “USB A Male to USB A male cable” to HydraUSB3 then the other side to PC(USB2 or USB3 port)
1. The PC shall detect the WCH CH569W Bootloader (enumeration with USB2 HS)
   * Download & Execute [Zadig 2.7](https://github.com/pbatard/libwdi/releases/download/v1.4.1/zadig-2.7.exe)
     * Install driver "WinUSB" with Zadig for the `USB ID 4348 55E0`
       * Note after 10s of inactivity the bootloader exit and run the program
         * You can just reset the board to re-enter in bootloader by pressing(1s) & releasing `3V3 DISABLE` button(at left of USB3 connector)
   * You can check it is well recognized with windows `PowerShell` with command `Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -match '^USB\\VID_4348' } | Format-List` which shall find `HardwareID                  : {USB\VID_4348&PID_55E0&REV_2700, USB\VID_4348&PID_55E0}
Manufacturer                : WinChipHead
PNPClass                    : USBDevice
Present                     : True
Service                     : WinUSB`
   * Note after 10s of inactivity the bootloader exit and run the program
     * You can just reset the board to re-enter in bootloader by pressing(1s) & releasing `3V3 DISABLE` button(at left of USB3 connector)
1. Launch(quickly to avoid 10s timeout) `wch-isp` to flash(and verify) the hydrausb3_fw example (here `HydraUSB3_Blink_ULED`)
   * `./wch-isp -v flash ~/hydrausb3_fw/HydraUSB3_Blink_ULED/obj/HydraUSB3_Blink_ULED.bin`
1. On HydraUSB3 Remove the Jumper on `Flash Mode P3`
1. On HydraUSB3 Press(1s) & Release the `3V3 DISABLE` button(at left of USB3 connector) to reset the board
* The HydraUSB3 board shall execute the HydraUSB3_Blink_ULED firmware example by blinking the ULED
  * Note: If you press UBTN the ULED blink very fast
