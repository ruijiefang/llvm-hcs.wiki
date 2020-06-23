HCS-enabled run:
```

       3179.306525      task-clock (msec)         #    0.962 CPUs utilized          
             5,397      context-switches          #    0.002 M/sec                  
               229      cpu-migrations            #    0.072 K/sec                  
             9,531      page-faults               #    0.003 M/sec                  
     2,816,788,590      cycles                    #    0.886 GHz                    
     1,763,543,757      instructions              #    0.63  insn per cycle         
       355,066,639      branches                  #  111.681 M/sec                  
        11,215,947      branch-misses             #    3.16% of all branches        
       512,650,759      L1-dcache-loads           #  161.246 M/sec                  
        60,876,348      L1-dcache-load-misses     #   11.87% of all L1-dcache hits  
         6,765,903      LLC-loads                 #    2.128 M/sec                  
           856,056      LLC-load-misses           #   12.65% of all LL-cache hits   

       3.304043591 seconds time elapsed



```
Baseline:
```

       3272.444345      task-clock (msec)         #    0.972 CPUs utilized          
             5,618      context-switches          #    0.002 M/sec                  
               298      cpu-migrations            #    0.091 K/sec                  
             9,720      page-faults               #    0.003 M/sec                  
     2,893,104,749      cycles                    #    0.884 GHz                    
     1,807,229,561      instructions              #    0.62  insn per cycle         
       365,296,352      branches                  #  111.628 M/sec                  
        11,520,090      branch-misses             #    3.15% of all branches        
       531,652,543      L1-dcache-loads           #  162.463 M/sec                  
        62,132,367      L1-dcache-load-misses     #   11.69% of all L1-dcache hits  
         6,952,609      LLC-loads                 #    2.125 M/sec                  
           877,260      LLC-load-misses           #   12.62% of all LL-cache hits   

       3.367710560 seconds time elapsed

