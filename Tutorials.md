
Here are the main steps of installation process:

* Install STM32 Workbench (Go to [openstm32.org](https://www.openstm32.org/HomePage) for instruction)
* Clone RFSkipper repository
* Download libopencm3 submodule
* Build libopencm3 submodule
* Open RFSkipper sources in STM32 Workbench
* Build the code
* TODO: Flashing (Work in progress)

# Get RFSkipper source code 

```
# Clone the repo
#
$ mkdir ~/my_workspace
$ cd ~/my_workspace
$ git clone https://github.com/ofauchon/rfskipper.git
$ cd rfskipper

# Download libopencm3 submodule and build it
#
$ git submodule update
$ cd libopencm3
$ <TODO> Windows Instructions for building libopencm3 with STM32 toolchain 

$ Build only libopencm3 for stm32/f1 ... that is enough for RFSkipper
$ make stm32/f1
$ cd ..

```

At this point, RFSkipper sources and libopencm3 should be ready


# Open project with STM32 Workbench

* Start  STM32 Workbench
* Go to "Open Project from File System"
* Choose "Import source" and set point to your rfskipper copy (eg: ~/my_workspace/rfskipper) and validate
* Build All, and verify on the console the firmware is build properly : 


# Flashing to the device

<Work in progress>