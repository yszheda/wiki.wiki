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
  * 
* block module
* network module
