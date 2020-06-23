HCS-enabled run:
```

       3301.091496      task-clock (msec)         #    0.979 CPUs utilized          
             5,393      context-switches          #    0.002 M/sec                  
               239      cpu-migrations            #    0.072 K/sec                  
             9,794      page-faults               #    0.003 M/sec                  
     2,859,367,465      cycles                    #    0.866 GHz                    
     1,797,363,646      instructions              #    0.63  insn per cycle         
       362,433,750      branches                  #  109.792 M/sec                  
        11,391,683      branch-misses             #    3.14% of all branches        
       521,291,906      L1-dcache-loads           #  157.915 M/sec                  
        60,986,395      L1-dcache-load-misses     #   11.70% of all L1-dcache hits  
         6,545,201      LLC-loads                 #    1.983 M/sec                  
           859,735      LLC-load-misses           #   13.14% of all LL-cache hits   

       3.372413565 seconds time elapsed


```
Baseline:
```
 Performance counter stats for './run-good.sh':

       5273.420788      task-clock (msec)         #    0.989 CPUs utilized          
             6,494      context-switches          #    0.001 M/sec                  
               291      cpu-migrations            #    0.055 K/sec                  
             9,553      page-faults               #    0.002 M/sec                  
     3,014,270,183      cycles                    #    0.572 GHz                    
     1,927,450,090      instructions              #    0.64  insn per cycle         
       391,582,597      branches                  #   74.256 M/sec                  
        12,629,494      branch-misses             #    3.23% of all branches        
       564,869,843      L1-dcache-loads           #  107.116 M/sec                  
        65,548,861      L1-dcache-load-misses     #   11.60% of all L1-dcache hits  
         7,708,286      LLC-loads                 #    1.462 M/sec                  
           914,686      LLC-load-misses           #   11.87% of all LL-cache hits   

       5.331762591 seconds time elapsed
