## VideoCore IV GPU

### Components

* 12 QPUs
* 3 SFUs
* 16 semaphores
* 1 global hardware mutex
* L2 cache, separate instruction and uniform cache
* 1 shared VPM
* 6 TMU
* 2 Threads per QPU


### QPU

- Quad Processing Unit, a processor core. 
- The Raspberry Pi has 12 QPUs, 3 "slices" with 4 cores each.
- Has a 16-way virtual parallelism (16-way SIMD) by executing an instruction with a 4-way data parallelism, 4 cycles in a row 
- 4-stage pipeline, thus every instruction takes 4 cycles. But since every cycle an instruction is started/finished, it executes 1 instruction per clock cycle
- Fixed clock rate of 250MHz (300MHz for newer models)
- each register has 512 bit (16-way SIMD, 4 Byte per element)
- 2 physical register banks with 32 general purpose registers each, 5 accumulators of which 2 have special functions
- Additional hardware is accessed via special instructions (only semaphores) or 64 additional registers for periphery access
- 2 asymmetric ALUs
- 1 ALU for "addition" operations: add/sub, min/max (float and int), bitwise-operators, etc.
- 1 ALU for "multiply" operations: fmul, mul24 (24-bit integer multiplication), ...
- no hardware-support for division (float or int), modulo, integer-multiplication

### SFU

- Special Functions Unit
- One per slice, so the VideoCore IV in the Raspberry Pi models has  QPUs
- Calculation of mathematical functions: 2^x, log2(x), 1/sqrt(x), 1/x
- inaccurate approximation, accuracy of 11 to 13 binary digits (relative error of 2048 to 8192 ULP)
- Calculation is initiated by writing into special periphery-registers
- Calculation takes 4 cycles, after which result is available at one of the accumulators

### Semaphores

- 16 global semaphores, all QPUs share access to
- special instruction to increment/decrement semaphore
- 4 bit counting, blocks if decremented beneath zero or incremented above 15

### Mutex

- single hardware binary mutex
- used to synchronize access to VPM

### VPM

- Vertex Pipe Memory
- component used to read/write RAM
- contains internal cache of 4KB to 12KB
- accessed RAM via DMA (no MMU between GPU and RAM)
- shared between all QPUs
- very flexible configuration for accessing the internal cache and RAM
- used for general purpose memory writes
- rates up to 1GB/s (write, [source](http://imrc.noip.me/blog/vc4/QV53/)) and 700MB/s (read, [source](http://imrc.noip.me/blog/vc4/QV52/)) with 16-way 4 Byte vectors; 300MB/s (write) and 200MB/s (read) for single 32-bit values (between RAM and VPM)
- reading from the VPM cache introduces a delay of at least 5 instructions ([source](http://imrc.noip.me/blog/vc4/QV56/))

### TMU

- Texture and Memory Unit
- can be used to read 16 separate values (4 Byte) from 16 separate memory addresses at once!
- supports image lookup (calculation of coordinates, image-format, interpolation)
- no write-access to RAM, very simple read access
- used to read images and for general purpose memory reads
- internal cache -> cannot read values written by VPM (since cache is not updated)
- per-QPU request pipeline with up to 4 requests (per QPU per TMU), no synchronization required
- reading RAM takes 9 to 20 instructions, depending on whether the data is read from TMU cache, L2 or RAM
- two TMUs per slice, every QPU has access to both TMUs
- automatically configured for QPU0 and QPU1 to use TMU0, QPU1 and QPU2 to use TMU1, can be disabled

### Threads

- 2 hardware threads per QPU
- thread switching purely cooperative via signal
- threaded program can only use registers 0-15 on both physical register files, registers 16-31 are the backup of the other thread
- accumulators and flags are not automatically preserved on thread switch
- programs need to be marked "threadable" via host-side control list
- threading is only available for shader programs via Control Lists
- TMU is shared across threads, e.g. a thread should only use half of the TMU queue and texture fetching is continued while after thread switch