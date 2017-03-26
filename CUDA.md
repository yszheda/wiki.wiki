# Device Memory Spaces

Table 1. Salient Features of Device Memory
Memory	Location on/off chip	Cached	Access	Scope	Lifetime
Register	On	n/a	R/W	1 thread	Thread
Local	Off	Yes††	R/W	1 thread	Thread
Shared	On	n/a	R/W	All threads in block	Block
Global	Off	†	R/W	All threads + host	Host allocation
Constant	Off	Yes	R	All threads + host	Host allocation
Texture	Off	Yes	R	All threads + host	Host allocation


Read more at: http://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#ixzz4cRuKGN6w 
Follow us: @GPUComputing on Twitter | NVIDIA on Facebook


