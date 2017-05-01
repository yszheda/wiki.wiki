# Cache

## Types of Caches
* Direct mapping: a memory value can only be placed at a single corresponding location in the cache.
* Set-associative mapping: a memory value can be placed in any location of a set in the cache.
* Fully-associative mapping: a memory value can be placed anywhere in the cache.

## Three (or Four) Cs (Cache Miss Terms)
* Compulsory Misses:
* * cold start misses (Caches do not have valid data at the start of the program)
* Capacity Misses:  
* * Increase cache size
* Conflict Misses:  
* * Increase cache size and/or associativity.
* * Associative caches reduce conflict misses
* Coherence Misses: 
* * In multiprocessor systems

## Reducing Conflict Misses
* Set associative (SA) cache
* * multiple possible locations in a set

* Fully associative (FA) cache
* * any location in the cache

* Hardware and speed overhead
* * Comparators 
* * Multiplexors
* * Data selection only after Hit/Miss determination (i.e., after tag comparison) 

## Cache Write Policy
* Write through: The value is written to both the cache line and to the lower-level memory.

* Write back: The value is written only to the cache line. The modified cache line is written to main memory only when it has to be replaced.

## On Write Miss	
* Write allocate
* * The line is allocated on a write miss, followed by the write hit actions above.  
* * Write misses first act like read misses
* No write allocate 
* * Write misses do not interfere cache
* * Line is only modified in the lower level memory
* * Mostly use with write-through cache

## Write buffers
* A small cache that can hold a few values waiting to go to main memory.
* To avoid stalling on writes, many CPUs use a write buffer.
* This buffer helps when writes are clustered.
* It does not entirely eliminate stalls since it is possible for the buffer to fill if the burst is larger than the buffer.


