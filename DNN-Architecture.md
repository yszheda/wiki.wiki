# Systolic Array
* [Understanding Matrix Multiplication on a Weight-Stationary Systolic Architecture](https://www.telesens.co/2018/07/30/systolic-architectures/)

## Simulator
* https://scalesim-project.github.io/tutorials-2021-isca.html
* https://github.com/scalesim-project/scale-sim-v2

### Notes on "SCALE-Sim: Systolic CNN Accelerator Simulator"
#### III. B. Modelling Dataflow
![Fig. 2: Schematic showing the mapping in various dataflows (a) Output stationary; (b) Weight stationary; (c) Input stationary](https://user-images.githubusercontent.com/1416342/144999015-5f70c73c-f094-45fb-95af-5b89cf2f7a59.PNG)

##### Output Stationary (OS)
> The data is fed from left and top edges of the array, where the left edges stream in input pixels while the top edge streams in pixels from the filter or weight matrices. In a given column PEs in each row are responsible for generating adjacent output pixels in a single channel. Each column however generates pixels corresponding to different output channels.
##### Weight Stationary (WS)
> The mapping takes place in two steps. First each column is assigned to a given filter. For a given column, the elements of the assigned filter matrix are fed in from the top edge, till all the PEs in the given column has one element each. After the filter elements are placed, the pixels of input feature
map are then fed in from the left edge. During this phase, the partial sums for a given output pixel is generated every cycle. For a given output pixel, the corresponding partial sums are distributed over a column. These partial sums are then reduced over the given column in next n cycles, where n is the number of partial sums generated for a given pixel. The weight pixels are kept in the array until all the computations which require these values as operands are not over. Once the computations corresponding to the mapped weight are done, the mapping is repeated with new set of weights.

* The number of SRAM banks needed to support this implementation is lower than output stationary implementation for a given array.
* However, partial sums corresponding multiple output pixels are now required to be kept in the array, until they are reduced, which leads to increase in implementation cost.
##### Input Stationary (IS)
> Similar to WS, this mapping also takes place in two stages. However, in this case, each column is assigned to a convolution window. The Convolution window is defined as the set of all the pixels in the IFMAP which are required to generate a single OFMAP pixel. As in the case of WS, for a given column the pixels corresponding to a given convolution window are streamed in from the top edge. Once the input pixels are fed in, the elements of the weight matrices are streamed in from the left edge. Again similar to WS, reduction is performed over a given column, and the convolutions windows are kept around until all the computations requiring these elements are done, before remapping the array with elements belonging to new convolution windows.

* This dataflow also enjoys the benefits of lower SRAM bank requirements, as compared to OS.
* However the cost and runtime compared to WS varies by workload.

# EyerissF
* https://github.com/jneless/EyerissF

# ShiDianNao
* [AI芯片：寒武纪ShiDianNao结构分析](https://blog.csdn.net/evolone/article/details/82594250)

# Habana
* https://habana.ai/
* [Hot Chips 31 Live Blogs: Habana's Approach to AI Scaling](https://www.anandtech.com/show/14760/hot-chips-31-live-blogs-habanas-approach-to-ai-scaling)