# How to build flash and use examples on Windows with MSY2/MINGW64 shell
## Build the firmware source code for HydraUSB3(CH569W MCU) with MSY2/MINGW64 shell
### How to build the firmware source code for HydraUSB3(CH569 MCU) with MSY2/MINGW64 shell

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

#### Windows 10 x64 + MounRiver Studio V181 / MounRiver Studio Community Win V120 with [MSYS2/MINGW64](https://www.msys2.org/)
* Install [MSYS2/MINGW64](https://www.msys2.org/)
  * Follow all the steps including "Now MSYS2 is ready for you. You will probably want to install some tools and the mingw-w64 GCC to start compiling:" 
    * `pacman -S --needed base-devel mingw-w64-x86_64-toolchain`
* Start mingw64
* Add the path to "RISC-V Embedded GCC" bin directory
  * For MounRiver Studio V181
    * `PATH="/c/MounRiver/MounRiver_Studio/toolchain/RISC-V Embedded GCC/bin/":$PATH`
  * For MounRiver Studio Community Win V120
    * `PATH="/c/MounRiver/MRS_Community/toolchain/RISC-V Embedded GCC/bin/":$PATH`
* Prerequisites
  * Install git
    * `pacman -S git`
  * Clone `hydrausb3_fw` repository with git
    * `cd ~`
    * `git clone --recursive https://github.com/hydrausb3/hydrausb3_fw.git`
* Change current directory to firmware example (here HydraUSB3_Blink_ULED)
  * `cd ~/hydrausb3_fw/HydraUSB3_Blink_ULED`
* Clean and build the firmware example
  * `make clean all`
* The flashable firmware with `wch-isp` (*.bin) is available in `~/hydrausb3_fw/HydraUSB3_Blink_ULED/build/HydraUSB3_Blink_ULED.bin`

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