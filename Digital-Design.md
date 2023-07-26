

## Logic Simplification: Karnaugh Maps (K-Maps)

"Gray Code": only a single bit (variable) changes from one code word and the next code word


# Timing
## Combinational Circuit Timing

* Contamination delay (`t_cd`): delay until the output starts changing.
* Propagation delay (`t_pd`): delay until the output finishes changing.

* Longest (Critical) & Shortest Delay Paths

### Output Glitches
one input transition causes multiple output transitions

Fixing glitches is undesirable:
* More chip area
* More power consumption
* More design effort

The circuit is eventually guaranteed to converge to the right value regardless of glitchiness

## Sequential Circuit Timing