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
* The number of SRAM banks needed to support this implementation is lower than output stationary implementation for a given array.
* However, partial sums corresponding multiple output pixels are now required to be kept in the array, until they are reduced, which leads to increase in implementation cost.
##### Input Stationary (IS)
* This dataflow also enjoys the benefits of lower SRAM bank requirements, as compared to OS.
* However the cost and runtime compared to WS varies by workload.

# EyerissF
* https://github.com/jneless/EyerissF

# ShiDianNao
* [AI芯片：寒武纪ShiDianNao结构分析](https://blog.csdn.net/evolone/article/details/82594250)

# Habana
* https://habana.ai/
* [Hot Chips 31 Live Blogs: Habana's Approach to AI Scaling](https://www.anandtech.com/show/14760/hot-chips-31-live-blogs-habanas-approach-to-ai-scaling)