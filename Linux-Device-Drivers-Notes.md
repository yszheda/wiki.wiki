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

## open and release
### readv and writev

```cpp
ssize_t (*readv) (struct file *filp, const struct iovec *iov,
unsigned long count, loff_t *ppos);
ssize_t (*writev) (struct file *filp, const struct iovec *iov,
unsigned long count, loff_t *ppos);
```

# Chapter 6: Advanced Char Driver Operations
## Blocking I/O
### Introduction to Sleeping
1. never sleep when you are running in an atomic context.
  * your driver cannot sleep while holding a spinlock, seqlock, or RCU lock.
  * You also cannot sleep if you have disabled interrupts.
  * It is legal to sleep while holding a semaphore, but you should look very carefully at any code that does so.
2. when you wake up, you never know how long your process may have been out of the CPU or what may have changed in the mean time. The end result is that you can make no assumptions about the state of the system after you wake up, and you must check to ensure that the condition you were waiting for is, indeed, true.
3. your process cannot sleep unless it is assured that somebody else, somewhere, will wake it up.
### Simple Sleeping
```
wait_event(queue, condition)
wait_event_interruptible(queue, condition)
wait_event_timeout(queue, condition, timeout)
wait_event_interruptible_timeout(queue, condition, timeout)
```

```
void wake_up(wait_queue_head_t *queue);
void wake_up_interruptible(wait_queue_head_t *queue);
```

### Blocking and Nonblocking Operations

> The behavior of `read` and `write` is different if `O_NONBLOCK` is specified. In this case, the calls simply return `-EAGAIN` (“try it again”) if a process calls `read` when no data is available or if it calls `write` when there’s no space in the buffer.

> Sometimes, however, opening the device requires a long initialization, and you may choose to support `O_NONBLOCK` in your open method by returning immediately with `-EAGAIN` if the flag is set, after starting the device initialization process. The driver may also implement a blocking `open` to support access policies in a way similar to file locks.

> Only the `read`, `write`, and `open` file operations are affected by the nonblocking flag.

### Advanced Sleeping

## poll and select
1. Call `poll_wait` on one or more wait queues that could indicate a change in the `poll` status. If no file descriptors are currently available for I/O, the kernel causes the process to wait on the wait queues for all file descriptors passed to the system call.
2. Return a bit mask describing the operations (if any) that could be immediately performed without blocking.
### Interaction with read and write

#### Flushing pending output
```
int (*fsync) (struct file *file, struct dentry *dentry, int datasync);
```

### The Underlying Data Structure

## Asynchronous Notification
User programs have to execute two steps to enable asynchronous notification from an input file.
* First, they specify a process as the “owner” of the file. When a process invokes the `F_SETOWN` command using the fcntl system call, the process ID of the owner process is saved in `filp->f_owner` for later use. This step is necessary for the kernel to know just whom to notify.
* In order to actually enable asynchronous notification, the user programs must set the `FASYNC` flag in the device by means of the `F_SETFL` `fcntl` command.

* After these two calls have been executed, the input file can request delivery of a `SIGIO` signal whenever new data arrives. The signal is sent to the process (or process group, if the value is negative) stored in `filp->f_owner`.

e.g.

```c
signal(SIGIO, &input_handler); /* dummy sample; sigaction( ) is better */
fcntl(STDIN_FILENO, F_SETOWN, getpid( ));
oflags = fcntl(STDIN_FILENO, F_GETFL);
fcntl(STDIN_FILENO, F_SETFL, oflags | FASYNC);
```

### The Driver’s Point of View
1. When `F_SETOWN` is invoked, nothing happens, except that a value is assigned to `filp->f_owner` .
2. When `F_SETFL` is executed to turn on `FASYNC` , the driver’s `fasync` method is called. This method is called whenever the value of `FASYNC` is changed in `filp->f_flags` to notify the driver of the change, so it can respond properly. The flag is cleared by default when the file is opened.
3. When data arrives, all the processes registered for asynchronous notification must be sent a `SIGIO` signal.
