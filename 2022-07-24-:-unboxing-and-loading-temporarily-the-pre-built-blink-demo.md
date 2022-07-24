# Unboxing of Colorlight i9

Open the box, the module is already installed on the extension board in it's ESD-protected ziplocked bag. Get the module out of the bag, plug to an USB port using the provided USB-A to USB-C cable. (_Or wait until having installed the tools and setup udev rules_)

> I use ubuntu 20.04 LTS

Recommended reading : 

* [Getting Started with ECP5 FPGAs on the Colorlight i5 FPGA Development Board](https://tomverbeure.github.io/2021/01/22/The-Colorlight-i5-as-FPGA-development-board.html)

# Loading temporarily the pre-built blink demo

## Prerequisites

### The toolchain

For ease of use, I use the [oss-cad-suite](https://github.com/YosysHQ/oss-cad-suite-build). Download, uncompress, copy to your folder of choice, and source the `environment` file.

### udev rules

Install the udev rules that as explained here : https://github.com/adamgreig/ecpdap/blob/master/drivers

This is my version as I didn't cloned that project : 

```
sudo wget -O /etc/udev/rules.d/99-cmsis-dap.rules https://github.com/adamgreig/ecpdap/raw/master/drivers/99-cmsis-dap.rules
sudo udevadm control --reload
```

If the Colorlight was plugged to your computer, unplug and replug it.

Now `ecpdap probes` should find the DAP link.

```
$ ecpdap probes
Found 1 CMSIS-DAP probe:
  0d28:0204:07000001005000404d0000054e514137a5a5a5a597969908 DAPLink CMSIS-DAP
```

## Loading the demo bitstream

### ecpdap checks

Probing (as done in the prerequisites):

```
$ ecpdap probes
Found 1 CMSIS-DAP probe:
  0d28:0204:07000001005000404d0000054e514137a5a5a5a597969908 DAPLink CMSIS-DAP
```

Scanning :

```
$ ecpdap scan
Detected JTAG chain, closest to TDO first:
 - 0: 0x41112043 (Lattice Semi.) [IR length: 8] [LFE5U-45]
```

### Getting the demos

Clone https://github.com/wuxx/Colorlight-FPGA-Projects and go the demo directory for the right version. The blink demo with some variants is the only one available

```
git clone https://github.com/wuxx/Colorlight-FPGA-Projects
cd Colorlight-FPGA-Projects/demo/i9
```

### Loading the demo

> the demo will stay until the next power cycle.

```
$ ecpdap program --freq 5000 blink.bit 
 Programming [========================================] 1008.13KB/1008.13KB (26.82KB/s; 0s)
Finished in 37.68s
```
![2022-07-24--blinking-colorlight-i9](https://user-images.githubusercontent.com/5870528/180638431-d749f1ec-2029-41e3-9ae9-39402e987094.jpg)


