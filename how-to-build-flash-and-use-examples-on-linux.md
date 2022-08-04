# How to build flash and use examples on Linux

## Build the firmware source code for HydraUSB3(CH569W MCU) with MounRiver_Studio_Community_Linux_x64
### Prerequisites
* It is recommended to use MounRiver Studio "RISC-V IDE (Community)" to build the source code 
  * See http://www.mounriver.com/download
* Tested on Ubuntu 20.04 LTS x64 + [MounRiver_Studio_Community_Linux_x64_V120.tar.xz](http://file.mounriver.com/upgrade/MounRiver_Studio_Community_Linux_x64_V120.tar.xz)
  * Extract the archive and install it like described in the README
* Install git
  * `sudo apt-get install git`

#### Clone the hydrausb3_fw repository with git
```
cd ~
git clone https://github.com/hydrausb3/hydrausb3_fw.git
```

#### Import and build the examples projects in MounRiver Studio (it is based on Eclipse IDE)
* Launch MounRiver Studio Community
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
    * Left Click on any project(s) (or choose multiple projects too) to highlight them
    * Right click on the highlighted project(s) and choose `Build Project` or `Build Projects`
    * If all is ok the project(s) shall build fine and display in `Console` "Build Finished. 0 errors, 0 warnings."

## Flash and use hydrausb3_fw example(s)

### Prerequisites
* Install pkg-config and libusb-1.0-0-dev
  * `sudo apt-get install pkg-config libusb-1.0-0-dev`

### Clone wch-isp repository with git
```
cd ~
git clone https://github.com/hydrausb3/wch-isp.git
```
### Build wch-isp code
```
cd ~
cd wch-isp
make
```
### Flash hydrausb3_fw example(*.bin) with wch-isp
1. On HydraUSB3 (disconnect any cable/power supply) and add a Jumper on `Flash Mode P3`
1. Connect “USB A Male to USB A male cable” to HydraUSB3 then the other side to PC(USB2 or USB3 port)
1. The PC shall detect the WCH CH569W Bootloader (enumeration with USB2 HS)
   * You can check it is well recognized with `lsusb` which shall find "ID 4348:55e0 WinChipHead"
   * Note after 10s of inactivity the bootloader exit and run the program
     * You can just reset the board to re-enter in bootloader by pressing & releasing `3V3 DISABLE` button(at left of USB3 connector)
1. Launch(quickly to avoid 10s timeout) `wch-isp` to flash(and verify) the hydrausb3_fw example (here `HydraUSB3_Blink_ULED`)
   * `sudo ./wch-isp -v flash ~/hydrausb3_fw/HydraUSB3_Blink_ULED/obj/HydraUSB3_Blink_ULED.bin`
1. The expected output shall be similar to that output(date/time are removed for clarity and libusb version replaced by XX):
```
Start time
(0.000 s) Using libusb vXX.XX.XX
(0.004 s) Found chip: CH569 [0x1069] Flash 448K
(0.005 s) Chip uid: 84 97 3B 26 3B 38 FA F5
(0.006 s) bootloader: v2.7
(0.008 s) Flash file: /home/ben/hydrausb3_fw/HydraUSB3_Blink_ULED/obj/HydraUSB3_Blink_ULED.bin
(0.008 s) File length: 1904 (size aligned: 1920)
(0.008 s) isp_flash start (max sectors=1792)
(0.008 s) cmd_erase 8 sectors start
(0.025 s) cmd_erase end
(0.025 s) cmd_program start
(0.073 s) cmd_program end with success
(0.073 s) isp_flash end
(0.073 s) isp_verify start
(0.109 s) isp_verify end with success
End time (Duration 0.109 s)
```
1. On HydraUSB3 Remove the Jumper on `Flash Mode P3`
1. On HydraUSB3 Press & Release the `3V3 DISABLE` button(at left of USB3 connector) to reset the board
* The HydraUSB3 board shall execute the HydraUSB3_Blink_ULED firmware example by blinking the ULED
  * Note: If you press UBTN the ULED blink very fast

