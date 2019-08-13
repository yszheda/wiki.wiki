* https://lwn.net/Kernel/LDD3/
* https://www.oreilly.com/openbook/linuxdrive3/book/

# Chapter 1: An Introduction to Device Drivers
## The Role of the Device Driver
* the role of a device driver is providing mechanism (“what capabilities are to be provided”), not policy (“how those capabilities can be used”)

> When writing drivers, a programmer should pay particular attention to this funda-
mental concept: write kernel code to access the hardware, but don’t force particular
policies on the user, since different users have different needs. The driver should deal
with making the hardware available, leaving all the issues about how to use the hard-
ware to the applications. A driver, then, is flexible if it offers access to the hardware
capabilities without adding constraints.

## Classes of Devices and Modules
* Character devices: one that can be accessed as a stream of bytes (like a file)
  * usually implements at least the `open`, `close`, `read`, and `write` system calls
  * The only relevant difference between a char device and a regular file is that you can always move back and forth in the regular file, whereas most char devices are just data channels, which you can only access sequentially.
* Block devices: a device (e.g., a disk) that can host a filesystem.
  * block and char devices differ only in the way data is managed internally by the kernel, and thus in the kernel/driver software interface.
* Network interfaces

# Chapter 2: Building and Running Modules


# Chapter 3: Char Drivers
## Some Important Data Structures