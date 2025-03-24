

## Logic Simplification: Karnaugh Maps (K-Maps)

"Gray Code": only a single bit (variable) changes from one code word and the next code word


# Timing
## Combinational Circuit Timing

* Contamination delay (`t_cd`): delay until the output starts changing. minimum possible delay
* Propagation delay (`t_pd`): delay until the output finishes changing. maximum possible delay

* Longest (Critical) & Shortest Delay Paths

![WXWorkCapture_169779110941](https://github.com/yszheda/wiki/assets/1416342/e90d8a49-c317-479c-8783-e2c5af6c7fc4)

![WXWorkCapture_16977911424964](https://github.com/yszheda/wiki/assets/1416342/ac2486dd-3a58-481b-9fae-2ebd1fadd85b)


### Output Glitches
one input transition causes multiple output transitions

![WXWorkCapture_16977914482788](https://github.com/yszheda/wiki/assets/1416342/ca3ec426-fd48-486a-8655-2528286a1c18)


Fixing glitches is undesirable:
* More chip area
* More power consumption
* More design effort

The circuit is eventually guaranteed to converge to the right value regardless of glitchiness

## Sequential Circuit Timing

### D Flip-Flop Input Timing Constraints

* Setup time (`t_setup`): time before the clock edge that data must be stable (i.e. not changing)
* Hold time (`t_hold`): time after the clock edge that data must be stable
* Aperture time (`t_a`): time around clock edge that datamust be stable (`t_a = t_setup + t_hold`)

![WXWorkCapture_16977915763474](https://github.com/yszheda/wiki/assets/1416342/39516083-0166-42c1-a1d7-30c726cda469)

### Flip-Flop Output Timing

* Contamination delay clock-to-q (`tccq`): earliest time after the clock edge that Q starts to change (i.e., is unstable)
* Propagation delay clock-to-q (`t_pcq`): latest time after the clock edge that Q stops changing (i.e., is stable)

![WXWorkCapture_16977917567916](https://github.com/yszheda/wiki/assets/1416342/8254e63c-584e-41a9-9574-0e010a886d97)

### Clock Skew

![WXWorkCapture_16977935131755](https://github.com/yszheda/wiki/assets/1416342/64825d94-a9bb-42f0-9ec2-7f7ad827aade)

![WXWorkCapture_1697793557948](https://github.com/yszheda/wiki/assets/1416342/2df736cd-19ef-4c7f-ab81-896240ab68ef)


# Design Flow
* [芯片设计中的ECO是什么？](https://cloud.tencent.com/developer/article/1892478)