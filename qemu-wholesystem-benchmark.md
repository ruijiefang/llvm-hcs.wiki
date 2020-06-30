## qemu x86_64 wholesystem benchmark

We used the scripts from unixbench: https://github.com/kdlucas/byte-unixbench to perform the wholesystem benchmark. The following benchmark programs in unixbench are used:
```
pipe
spawn
context1
syscall 
dhry2
```
A script is registered to crontab on the guest qemu OS to perform these benchmarks upon startup, and then shutdown the system immediately.

## Results
We averaged perf data across 6 runs. The standard deviation is shown in the right column. The runtime did not change, but we do see an improvement in icache misses:

### Baseline (PGO)
```
     6,340,961,198      instructions              #    1.24  insn per cycle           ( +-  0.94% )
     1,072,825,058      branches                  #   27.828 M/sec                    ( +-  0.83% )
        18,154,956      branch-misses             #    1.69% of all branches          ( +-  0.49% )                                
        34,467,405      icache.misses             #    0.894 M/sec                    ( +-  0.93% )                                                                                             
     1,803,675,781      icache.hit                #   46.785 M/sec                    ( +-  0.71% )  
     38.66 seconds (stddev: +- 0.12%)
```
icache miss percentage: 1.912%

### Without placing cold functions in the same section
```
     6,362,617,959      instructions              #    1.24  insn per cycle           ( +-  0.68% )                                                                                             
     1,077,844,624      branches                  #   27.950 M/sec                    ( +-  0.58% )                                                                                             
        18,162,748      branch-misses             #    1.69% of all branches          ( +-  0.59% )                                         
        36,445,758      icache.misses             #    0.945 M/sec                    ( +-  0.49% )                                                                                             
     1,812,236,990      icache.hit                #   46.994 M/sec                    ( +-  0.86% )          
      38.692907455 seconds time elapsed                                          ( +-  0.17% )  
```
icache miss percentage: 2.012%

### With placing cold functions in the same section
```
     6,455,092,850      instructions              #    1.25  insn per cycle           ( +-  2.52% )
     1,093,595,548      branches                  #   28.352 M/sec                    ( +-  2.37% )
        18,432,321      branch-misses             #    1.69% of all branches          ( +-  2.68% )
        34,524,517      L1-icache-load-misses                                         ( +-  3.70% )
        34,524,517      icache.misses             #    0.895 M/sec                    ( +-  3.70% )
     1,862,240,225      icache.hit                #   48.280 M/sec                    ( +-  3.66% )
      38.730258754 seconds time elapsed                                          ( +-  0.28% )
```
icache miss percentage: 1.854%