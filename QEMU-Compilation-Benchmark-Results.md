### Synposis

I collected profiling information of a complete QEMU compilation run from an instrumented version of clang. Then I used the profile data to build two versions of clang: one with PGO enabled, and one with both PGO and HCS enabled. Both are built with build type release and `-O2` optimization. Next, I recompiled QEMU using these two builds and timed them. 

### Results

PGO-enabled build: 
```
real    13m38.273s
user    49m49.269s
sys     2m33.792s

```
PGO+HCS build:
```
real    13m35.472s
user    49m37.097s
```