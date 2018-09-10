# Appendix B. Why Memory Barriers?
## B.1 Cache Structure

* capacity miss
* associativity miss
* write miss
* communication miss


## B.2 Cache-Coherence Protocols
### B.2.1 MESI States
* MESI stands for “modified”, “exclusive”, “shared”, and “invalid”

* A line in the “modified” state has been subject to a recent memory store from the corresponding CPU, and the corresponding memory is guaranteed not to appear in any other CPU’s cache.
* "exclusive": the cache line has not yet been modified by the corresponding CPU, which in turn means that the copy of the cache line’s data that resides in memory is up-to-date.
* A line in the “shared” state might be replicated in at least one other CPU’s cache, so that this CPU is not permitted to store to the line without first consulting with other CPUs.
* A line in the “invalid” state is empty, in other words, it holds no data.

### B.2.2 MESI Protocol Messages
* Read: The “read” message contains the physical address of the cache line to be read.
* Read Response: The “read response” message contains the data requested by an earlier “read” message. This “read response” message might be supplied either by memory or by one of the other caches.
* Invalidate: The “invalidate” message contains the physical address of the cache line to be invalidated. All other caches must remove the corresponding data from their caches and respond.
* Invalidate Acknowledge: A CPU receiving an “invalidate” message must respond with an “invalidate acknowledge” message after removing the specified data from its cache.
* Read Invalidate: The “read invalidate” message contains the physical address of the cache line to be read, while at the same time directing other caches to remove the data. A “read invalidate” message requires both a “read response” and a set of “invalidate acknowledge” messages in reply.
* Writeback: The “writeback” message contains both the address and the data to be written back to memory (and perhaps “snooped” into other CPUs’ caches along the way). This message permits caches to eject lines in the “modified” state as needed to make room for other data.