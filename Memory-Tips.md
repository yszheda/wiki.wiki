* [What every programmer should know about memory, Part 1](https://lwn.net/Articles/250967/)
* https://github.com/121786404/C_Memory


# What every programmer should know about memory

#### 3.3.3 Write Behavior
> Write-combining is a limited caching optimization more often used for RAM on devices such as graphics cards. Since the transfer costs to the devices are much higher than the local RAM access it is even more important to avoid doing too many transfers. Transferring an entire cache line just because a word in the line has been written is wasteful if the next operation modifies the next word. One can easily imagine that this is a common occurrence, the memory for horizontal neighboring pixels on a screen are in most cases neighbors, too. As the name suggests, write-combining combines multiple write accesses before the cache line is written out. In ideal cases the entire cache line is modified word by word and, only after the last word is written, the cache line is written to the device. This can speed up access to RAM on devices significantly.

## 4 Virtual Memory
### 4.1 Simplest Address Translation
### 4.2 Multi-Level Page Tables


# SRAM DRAM

* [SRAM与SDRAM的区别](http://www.cnblogs.com/spartan/archive/2011/05/06/2038747.html)
* [DRAM核心设计的新旧存取技术差异](http://www.eepw.com.cn/article/201711/371352.htm)

# Page

* [What are memory mapped page and anonymous page?](https://stackoverflow.com/questions/13024087/what-are-memory-mapped-page-and-anonymous-page)