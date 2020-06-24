### Synposis

I collected profiling information of a complete QEMU compilation run from an instrumented version of clang. Then I used the profile data to build two versions of clang: one with PGO enabled, and one with both PGO and HCS enabled. Both are built with build type release and `-O2` optimization. Next, I recompiled QEMU using these two builds and timed them. 

### Results

Results are averaged across multiple runs, with frequency scaling disabled.
Standard (Non-PGO) build:
```
real    13m38s
user    49m49s

```
PGO-enabled build:
```
mean: 12m 23.28s (real)  45m 39.76s (user)

```
PGO+HCS build:
```
mean: 12m 25s (real) 45m 25s (real)

```
There is a _slight_ performance improvement, although rather insignificant.

Profiling data output:
```
Instrumentation level: IR
Total functions: 120271
Maximum function count: 52886117340
Maximum internal block count: 7840642147
Top 10 functions with the largest internal block counts: 
  _ZN4llvm7hashing6detail29hash_combine_recursive_helperC2Ev, max count = 52886117340
  _ZN4llvm13StringMapImpl15LookupBucketForENS_9StringRefE, max count = 11495566712
  _ZNK5clang13SourceManager16getSLocEntryByIDEiPb, max count = 10705434372
  _ZN4llvm12hash_combineIJPKNS_15DILocalVariableEjPKNS_10DILocationEEEENS_9hash_codeEDpRKT_, max count = 10612643958
  _ZN4llvm19SmallPtrSetImplBase10insert_impEPKv, max count = 8952779423
  _ZN4llvm19SmallPtrSetImplBase14insert_imp_bigEPKv, max count = 7840642147
  _ZN4llvm5APIntC2Ejmb, max count = 7134500079
  /home/rjf/Projects/gsoc/llvm-project/clang/lib/Basic/SourceManager.cpp:_ZL18ComputeLineNumbersRN5clang17DiagnosticsEngineEPNS_6SrcMgr12ContentCacheERN4llvm20BumpPtrAllocatorImplINS5_15MallocAllocatorELm4096ELm4096ELm128EEERKNS_13SourceManagerERb, max count = 6460575539
  _ZN4llvm19SmallPtrSetImplBase4GrowEj, max count = 6039774432
  _ZN5clang5Lexer13LexIdentifierERNS_5TokenEPKc, max count = 5552068925
Total number of blocks: 1542039
Total count: 1482999275933
Detailed summary:
5729 blocks with count >= 38040030 account for 80 percentage of the total counts.
11658 blocks with count >= 15402824 account for 90 percentage of the total counts.
19025 blocks with count >= 6299480 account for 95 percentage of the total counts.
39797 blocks with count >= 1105845 account for 99 percentage of the total counts.
71253 blocks with count >= 110318 account for 99.9 percentage of the total counts.
104647 blocks with count >= 9157 account for 99.99 percentage of the total counts.
131060 blocks with count >= 1561 account for 99.999 percentage of the total counts.
```
The profiling data is here: https://github.com/ruijiefang/llvm-hcs/tree/master/llvm/profiles. `merged.profdata` contains the profiling data in its final, merged form.

**Script**

The script used to run this benchmark is located here: https://github.com/ruijiefang/llvm-hcs/blob/master/llvm/utils/benchmark-qemu.sh
