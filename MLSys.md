* https://infrasys-ai.github.io/
* https://mlsys-learner-resources.github.io/Awesome-MLSys-Blogger/
* https://github.com/gpu-mode/awesomeMLSys

# Parallelization

---

https://www.cs.cmu.edu/~zhihaoj2/15-779/slides/13-ML-parallelization-part2.pdf

<img width="100%" alt="WXWorkCapture_17683769567193" src="https://github.com/user-attachments/assets/b1709762-a952-41ef-b78b-b19495307eb0" />
<img width="100%" alt="WXWorkCapture_17683769689459" src="https://github.com/user-attachments/assets/2fec450e-caa3-40b2-a17f-5b18e0fc6539" />
<img width="100%" alt="WXWorkCapture_17683769793176" src="https://github.com/user-attachments/assets/1211d41a-fd3d-4988-9882-3db359d3bd2f" />

<img width="100%" alt="WXWorkCapture_17683771475806" src="https://github.com/user-attachments/assets/6762ae7f-a3dd-4ac5-b6d6-633d6a3e703c" />

<img width="100%" alt="WXWorkCapture_1768377839999" src="https://github.com/user-attachments/assets/e6570d87-28d9-4eca-b8b8-42c7d9abf042" />


---

## Data parallelism
## Model parallelism
### Inter-Operator Parallelism

<img width="853" height="389" alt="WXWorkCapture_17637155023837" src="https://github.com/user-attachments/assets/eadaa35a-ec91-436d-a8b9-bfe1692c08e7" />

#### Synchronous Pipeline Parallel Schedules

* Pros: 
* * Keep the convergence semantics. The training process is exactly the same as training the neural network on a single device.
* Cons: 
* * Pipeline bubbles. 
* * Reducing pipeline bubbles typically requires splitting inputs into smaller components, but too small input to the neural network will reduce the hardware efficiency.

##### GPipe

<img width="100%" alt="WXWorkCapture_17683773556526" src="https://github.com/user-attachments/assets/962d65b3-aa95-41fb-adaf-42403fb241c0" />
<img width="876" height="548" alt="WXWorkCapture_17683774214441" src="https://github.com/user-attachments/assets/bb12d0ae-0fb5-4ad4-854f-b6c614e50f8a" />

###### Improving Pipeline Parallelism Efficiency

* `m`: number of micro-batches in a mini-batch
* * Increase mini-batch size or reduce micro-batch size
* * Caveat:
* * * large mini-batch sizes can lead to accuracy loss
* * * small micro-batch sizes reduce GPU utilization
* `𝑝`: number of pipeline stages
* * Decrease pipeline depth
* * Caveat: increase stage size

<img width="864" height="450" alt="WXWorkCapture_17637130546338" src="https://github.com/user-attachments/assets/293d4e4c-d5b0-46f4-84eb-7aba356014d1" />
<img width="894" height="471" alt="WXWorkCapture_17637130856385" src="https://github.com/user-attachments/assets/6afc9cf0-b6ba-47f5-9446-3f6adefa04b9" />

##### 1F1B (1 Forward 1 Backward) Schedule

<img width="893" height="442" alt="WXWorkCapture_1763713156495" src="https://github.com/user-attachments/assets/67d76ea8-45a1-49a2-9543-4925bb925ec9" />
<img width="875" height="463" alt="WXWorkCapture_17637131765156" src="https://github.com/user-attachments/assets/90a60b72-cc9f-478e-9ccc-eac0eb669b48" />

##### Interleaved 1F1B

<img width="919" height="296" alt="WXWorkCapture_17637132354585" src="https://github.com/user-attachments/assets/a88457b6-dd8f-4c11-bc1b-d2c1caa8396d" />

* Pro: Higher pipeline efficiency with fewer pipeline bubbles.
* Con: More communication overhead between stages.

<img width="920" height="565" alt="WXWorkCapture_17683777312981" src="https://github.com/user-attachments/assets/78f9e690-1693-4293-a018-08cc92803408" />
<img width="100%" alt="WXWorkCapture_17683777925510" src="https://github.com/user-attachments/assets/149b936a-85f1-4f54-baf8-686f06d7841e" />


##### TeraPipe

<img width="420" height="425" alt="WXWorkCapture_17637133374205" src="https://github.com/user-attachments/assets/4b7ef361-fc84-4a64-8c70-73c3a7e0066e" />

##### Chimera

<img width="885" height="397" alt="WXWorkCapture_17637135571434" src="https://github.com/user-attachments/assets/145a1a7c-bad0-4d6d-a45d-271cc6c7ff0d" />

#### Asynchronous Pipeline Parallel Schedule

* Pros: 
* * No Pipeline bubbles. 
* Cons: 
* * Break the synchronous training semantics. Now the training will involve stalled gradient. 
* * Algorithms may store multiple versions of model weights for consistency.

##### AMPNet

<img width="908" height="426" alt="WXWorkCapture_17637138291209" src="https://github.com/user-attachments/assets/d3933422-1192-4f51-9a4f-d56617b94a44" />

##### Pipedream

<img width="854" height="455" alt="WXWorkCapture_17637139801931" src="https://github.com/user-attachments/assets/605bc8e4-4c64-4862-8474-0cd9ff3c54f2" />

##### Pipedream-2BW

<img width="896" height="455" alt="WXWorkCapture_17637141034852" src="https://github.com/user-attachments/assets/b5739d25-bed8-4758-b55b-b1c35228562d" />

#### Imbalanced Pipeline Stages
#### Automatic Stage Partitioning

Goal: Minimize maximum stage latency & maximize parallelization

### Intra-op Parallelism
#### Parallelize One Operator

<img width="850" height="180" alt="WXWorkCapture_17637158635641" src="https://github.com/user-attachments/assets/325dcaad-d376-42c1-b831-b11c69a83332" />
<img width="929" height="294" alt="WXWorkCapture_17637158821565" src="https://github.com/user-attachments/assets/ddbff4bf-d991-44c3-afb3-9fcd9f95f49e" />

#### Parallelize All Operators in a Graph

Minimize Node costs (computation + communication) + Edge costs (re-partition communication)

Solution:
* Manual design
* Randomized search
* Dynamic programming
* Integer linear programming

#### Model-specific Intra-op Parallel Strategies
##### AlexNet: Assign a group convolution layer to 2 GPUs
##### Megaton-LM

<img width="473" height="259" alt="WXWorkCapture_1763716769959" src="https://github.com/user-attachments/assets/3d375b8f-09e1-466f-a290-ed54e590b14c" />

##### GShard MoE

<img width="468" height="271" alt="WXWorkCapture_17637168137585" src="https://github.com/user-attachments/assets/e22ccc92-3f87-46f5-97ad-f0eb0b71fe06" />

##### ZeRO Optimizer

##### Mesh-Tensorflow

##### GSPMD

##### Tofu

##### FlexFlow

## Auto-parallelization

<img width="912" height="296" alt="WXWorkCapture_17637174825608" src="https://github.com/user-attachments/assets/4fe8ab56-e482-4f0f-b0b4-3306d2aeb96a" />

* Search-based methods
* * MCMC
* * Heuristics
* Learning-based methods
* * Reinforcement Learning
* * ML-based cost model
* * Bayesian optimization
* Optimization-based methods
* * Dynamic programming
* * Integer linear programming
* * Hierarchical Optimization