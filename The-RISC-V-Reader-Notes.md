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