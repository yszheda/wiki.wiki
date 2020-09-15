* https://github.com/Xilinx/embeddedsw
* https://forums.xilinx.com/
* http://www.openhw.org/

# BSP

* [ZYNQ上手教程1-软硬件协同设计流程](http://blog.fpgaplayer.com/2017/02/26/zynqflow-1/)

## Interrupt
* [Learn ZYNQ Programming(1)](http://www.cnblogs.com/shenerguang/p/3730047.html)
* [Run you first gpio-ps interrupt application](http://www.cnblogs.com/dragen/p/3141898.html)
* [Interrupt Controller Documentation and Example](http://ecen330wiki.groups.et.byu.net/wiki/doku.php?id=interrupt_controller_documentation_and_example)
* [PL-PS FPGA Interrupt for FreeRTOS](https://sourceforge.net/p/freertos/discussion/382005/thread/d0774f70/)
* [第十三章 ZYNQ-MIZ702 PL中断请求](http://www.cnblogs.com/milinker/p/5906004.html)
* [Problem understending interrupt handling example in The Zynq Book](https://electronics.stackexchange.com/questions/305820/problem-understending-interrupt-handling-example-in-the-zynq-book)
* [MicroBlaze AXI总线 GPIO中断使用（On Atyls Board）](http://www.cnblogs.com/elitezhe/p/axi-atyls-Interrupt-MicroBlaze.html)
* [Scu gic in depth – 1](http://www.cnblogs.com/dragen/archive/2013/06/11/3131957.html)

* [让 Linux 接收来自 PL 的自定义中断信号](http://power.21ic.com/poc/technical/201709/57558.html)

* [Zynq的中断号在dts中的表示](http://blog.csdn.net/jackyard/article/details/30485841)

* [How to change the interrupt trigger type to "Rising/Falling edge triggered"?](http://zedboard.org/content/how-change-interrupt-trigger-type-risingfalling-edge-triggered)

-----
* [[!] Zynq中断例程分析，带你熟知zynq中断执行过程](http://www.openhw.org/topic-1073)

`\ps7_cortexa9_0\libsrc\standalone_v5_2\src\asm_vectors.s`:
```
.globl _vector_table

.section .vectors
_vector_table:
	B	_boot
	B	Undefined
	B	SVCHandler
	B	PrefetchAbortHandler
	B	DataAbortHandler
	NOP	/* Placeholder for address exception vector*/
	B	IRQHandler
	B	FIQHandler


IRQHandler:					/* IRQ vector handler */

	stmdb	sp!,{r0-r3,r12,lr}		/* state save from compiled code*/
#ifdef __ARM_NEON__
	vpush {d0-d7}
	vpush {d16-d31}
	vmrs r1, FPSCR
	push {r1}
	vmrs r1, FPEXC
	push {r1}
#endif

#ifdef PROFILING
	ldr	r2, =prof_pc
	subs	r3, lr, #0
	str	r3, [r2]
#endif

	bl	IRQInterrupt			/* IRQ vector */

#ifdef __ARM_NEON__
	pop 	{r1}
	vmsr    FPEXC, r1
	pop 	{r1}
	vmsr    FPSCR, r1
	vpop    {d16-d31}
	vpop    {d0-d7}
#endif
	ldmia	sp!,{r0-r3,r12,lr}		/* state restore from compiled code */


	subs	pc, lr, #4			/* adjust return */

```

`\ps7_cortexa9_0\libsrc\standalone_v5_2\src\vectors.c`:
```
typedef struct {
	Xil_ExceptionHandler Handler;
	void *Data;
} XExc_VectorTableEntry;


/*****************************************************************************/
/**
*
* This is the C level wrapper for the IRQ interrupt called from the vectors.s
* file.
*
* @param	None.
*
* @return	None.
*
* @note		None.
*
******************************************************************************/
void IRQInterrupt(void)
{
	XExc_VectorTable[XIL_EXCEPTION_ID_IRQ_INT].Handler(XExc_VectorTable[
					XIL_EXCEPTION_ID_IRQ_INT].Data);
}

```


-----


# Device Tree
* [A Tutorial on the Device Tree (Zynq) -- Part IV](http://xillybus.com/tutorials/device-tree-zynq-4)



## Timer
* [Implementing the Zynq SoC's Private Timer: Adam Taylor’s MicroZed Chronicles Part 15](https://forums.xilinx.com/t5/Xcell-Daily-Blog/Implementing-the-Zynq-SoC-s-Private-Timer-Adam-Taylor-s-MicroZed/ba-p/402203)

## AXI
* [Xilinx Zynq器件要点（3）](http://blog.csdn.net/haoxingheng/article/details/41920957)
* ["30年---我与赛灵思FPGA的故事”：ZYNQ-7000使用总结（6）——AXI接口简述](http://xilinx.eetrend.com/blog/7320)
* [【OpenHW参赛手记】AXI-Stream接口开发详细流程](http://blog.csdn.net/kkk584520/article/details/9290069)

* https://www.xilinx.com/support/documentation/ip_documentation/axi_ref_guide/v13_4/ug761_axi_reference_guide.pdf

# IP core
* [Vivado IP集成器（IPI）基本设计流程](http://blog.fpgaplayer.com/2017/02/08/vivadobase-ipi-1/)
* [Vivado IP集成器（IPI）必知必会IP核](http://blog.fpgaplayer.com/2017/02/08/vivadobase-ipi-2/)
* [zc702-自定义AXI-IP核实验](http://blog.csdn.net/shushm/article/details/49536845)
* [Creating a custom IP block in Vivado](http://www.fpgadeveloper.com/2014/08/creating-a-custom-ip-block-in-vivado.html)
* [Creating a custom AXI-Streaming IP in Vivado](http://www.fpgadeveloper.com/2017/11/creating-a-custom-axi-streaming-ip-in-vivado.html)

# TCL
* [Vivado使用技巧（一）：使用Tcl在Shell中进行FPGA开发](http://blog.csdn.net/FPGADesigner/article/details/75304641)