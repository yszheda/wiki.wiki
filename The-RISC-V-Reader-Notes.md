# Chap 1. Why RISC-V?
## 1.2 Modular vs. Incremental ISAs
At the core is a base ISA, called RV32I, which runs a full software stack. RV32I is frozen and will never change, which gives compiler writers, operating system developers, and assembly language programmers a stable target.
## 1.3 ISA Design 101

* cost (US dollar coin icon)
* simplicity (wheel)
* performance (speedometer)
* isolation of architecture from implementation (detached halves of a circle)
* room for growth (accordion)
* program size (opposing arrows compressing line)
* ease of programming / compiling / linking (children’s blocks for “as easy as ABC”).

---

* macro-fusion: High-end processors can gain performance by combining simple instructions together without burdening all lower-end implementations with a larger, more complicated ISA.

* It’s useful for an ISA to support position independent code (PIC), because it supports dynamic linking, since shared library code can reside at different addresses in different programs. PC-relative branches and data addressing are a boon to PIC.

# Chap 2. RV32I: RISC-V Base Integer ISA


# Chap 8. RV32V: Vector
## 8.3 Vector Registers and Dynamic Typing
RV32V takes the novel approach of associating the data type and length with the _vector registers_ rather than with the _instruction opcodes_.

## 8.4 Vector Loads and Stores
* dense arrays
  * single-dimension arrays: `vld`, `vst`
  * multi-dimension arrays (strided data transfers): `vlds`, `vsts`
* sparse arrays (indexed data transfers / gather and scatter): `vldx`, `vstx`

## 8.10 Concluding Remarks
* SIMD vs. vector:
  * dynamic instruction count
  * SIMD violates the ISA design principle of isolating the architecture from implementation