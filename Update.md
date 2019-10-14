updates an existing element (`N/2`) in the Map of size `N`.

![Chart](https://fshade.org/images/update.svg)

``` ini

BenchmarkDotNet=v0.11.5, OS=ubuntu 14.04
Intel Xeon CPU E5-2620 0 2.00GHz, 2 CPU, 4 logical and 12 physical cores
.NET Core SDK=2.2.300
  [Host]     : .NET Core 2.1.11 (CoreCLR 4.6.27617.04, CoreFX 4.6.27617.02), 64bit RyuJIT DEBUG
  Job-UZHSGM : .NET Core 2.1.11 (CoreCLR 4.6.27617.04, CoreFX 4.6.27617.02), 64bit RyuJIT

MaxIterationCount=100  

```
|                     Method |     N |        Mean |      Error |     StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
|--------------------------- |------ |------------:|-----------:|-----------:|-------:|------:|------:|----------:|
|             **FSharpX_update** |     **0** |    **86.37 ns** |  **0.5881 ns** |  **0.4911 ns** | **0.0139** |     **-** |     **-** |      **88 B** |
|      HashMapOkasaki_update |     0 |    52.27 ns |  0.6127 ns |  0.5431 ns | 0.0089 |     - |     - |      56 B |
|           FSharpMap_update |     0 |    40.03 ns |  0.9467 ns |  0.9722 ns | 0.0101 |     - |     - |      64 B |
| ImmutableDictionary_update |     0 |   291.81 ns |  2.5740 ns |  2.2818 ns | 0.0148 |     - |     - |      96 B |
|             **FSharpX_update** |    **10** |   **968.76 ns** | **18.1987 ns** | **15.1968 ns** | **0.1068** |     **-** |     **-** |     **680 B** |
|      HashMapOkasaki_update |    10 |   187.10 ns |  2.1425 ns |  2.0041 ns | 0.0341 |     - |     - |     216 B |
|           FSharpMap_update |    10 |   222.57 ns |  2.6653 ns |  2.4931 ns | 0.0253 |     - |     - |     160 B |
| ImmutableDictionary_update |    10 |   765.41 ns | 10.0592 ns |  9.4094 ns | 0.0410 |     - |     - |     264 B |
|             **FSharpX_update** |    **20** |   **855.57 ns** |  **8.2372 ns** |  **7.7051 ns** | **0.1078** |     **-** |     **-** |     **680 B** |
|      HashMapOkasaki_update |    20 |   210.93 ns |  2.4695 ns |  2.1891 ns | 0.0405 |     - |     - |     256 B |
|           FSharpMap_update |    20 |   249.31 ns |  3.2515 ns |  3.0414 ns | 0.0291 |     - |     - |     184 B |
| ImmutableDictionary_update |    20 |   770.69 ns |  7.8551 ns |  6.5594 ns | 0.0410 |     - |     - |     264 B |
|             **FSharpX_update** |    **30** |   **848.17 ns** |  **5.4800 ns** |  **4.5760 ns** | **0.1078** |     **-** |     **-** |     **680 B** |
|      HashMapOkasaki_update |    30 |   210.50 ns |  1.0903 ns |  0.9665 ns | 0.0405 |     - |     - |     256 B |
|           FSharpMap_update |    30 |   407.98 ns |  3.5488 ns |  2.9634 ns | 0.0405 |     - |     - |     256 B |
| ImmutableDictionary_update |    30 |   895.76 ns |  6.9079 ns |  6.4617 ns | 0.0505 |     - |     - |     320 B |
|             **FSharpX_update** |    **40** |   **854.28 ns** | **13.4969 ns** | **11.9647 ns** | **0.1078** |     **-** |     **-** |     **680 B** |
|      HashMapOkasaki_update |    40 |   233.56 ns |  2.1474 ns |  1.9036 ns | 0.0467 |     - |     - |     296 B |
|           FSharpMap_update |    40 |   252.81 ns |  8.1223 ns |  7.2002 ns | 0.0291 |     - |     - |     184 B |
| ImmutableDictionary_update |    40 |   772.85 ns |  7.3994 ns |  6.1788 ns | 0.0410 |     - |     - |     264 B |
|             **FSharpX_update** |    **50** |   **859.02 ns** | **14.4112 ns** | **13.4802 ns** | **0.1078** |     **-** |     **-** |     **680 B** |
|      HashMapOkasaki_update |    50 |   236.28 ns |  1.2489 ns |  1.1071 ns | 0.0467 |     - |     - |     296 B |
|           FSharpMap_update |    50 |   501.31 ns |  3.6923 ns |  3.2732 ns | 0.0477 |     - |     - |     304 B |
| ImmutableDictionary_update |    50 | 1,058.31 ns | 13.9057 ns | 13.0074 ns | 0.0591 |     - |     - |     376 B |
|             **FSharpX_update** |   **100** |   **863.69 ns** |  **6.5011 ns** |  **5.7630 ns** | **0.1173** |     **-** |     **-** |     **744 B** |
|      HashMapOkasaki_update |   100 |   262.37 ns |  2.5429 ns |  2.2542 ns | 0.0529 |     - |     - |     336 B |
|           FSharpMap_update |   100 |   547.76 ns |  8.3990 ns |  7.8565 ns | 0.0515 |     - |     - |     328 B |
| ImmutableDictionary_update |   100 | 1,067.47 ns |  9.0000 ns |  8.4186 ns | 0.0591 |     - |     - |     376 B |
|             **FSharpX_update** |   **200** |   **894.84 ns** | **15.2687 ns** | **13.5353 ns** | **0.1383** |     **-** |     **-** |     **872 B** |
|      HashMapOkasaki_update |   200 |   299.66 ns |  5.6938 ns |  5.3260 ns | 0.0596 |     - |     - |     376 B |
|           FSharpMap_update |   200 |   541.43 ns |  9.9982 ns |  8.8632 ns | 0.0515 |     - |     - |     328 B |
| ImmutableDictionary_update |   200 | 1,059.50 ns |  9.3937 ns |  8.3272 ns | 0.0591 |     - |     - |     376 B |
|             **FSharpX_update** |   **300** | **1,186.09 ns** | **23.2322 ns** | **22.8172 ns** | **0.1621** |     **-** |     **-** |    **1024 B** |
|      HashMapOkasaki_update |   300 |   312.81 ns |  2.3431 ns |  2.0771 ns | 0.0658 |     - |     - |     416 B |
|           FSharpMap_update |   300 |   636.89 ns |  3.5848 ns |  3.3533 ns | 0.0591 |     - |     - |     376 B |
| ImmutableDictionary_update |   300 | 1,210.11 ns | 17.5711 ns | 16.4360 ns | 0.0668 |     - |     - |     432 B |
|             **FSharpX_update** |   **400** | **1,198.05 ns** | **23.4676 ns** | **24.0995 ns** | **0.1621** |     **-** |     **-** |    **1024 B** |
|      HashMapOkasaki_update |   400 |   317.61 ns |  5.7699 ns |  5.1149 ns | 0.0658 |     - |     - |     416 B |
|           FSharpMap_update |   400 |   536.50 ns |  3.5775 ns |  2.9873 ns | 0.0515 |     - |     - |     328 B |
| ImmutableDictionary_update |   400 | 1,059.81 ns | 13.6998 ns | 12.8148 ns | 0.0591 |     - |     - |     376 B |
|             **FSharpX_update** |   **500** | **1,271.20 ns** | **16.0729 ns** | **15.0346 ns** | **0.1621** |     **-** |     **-** |    **1024 B** |
|      HashMapOkasaki_update |   500 |   314.82 ns |  5.6310 ns |  4.7021 ns | 0.0658 |     - |     - |     416 B |
|           FSharpMap_update |   500 |   732.46 ns |  4.9741 ns |  4.4094 ns | 0.0668 |     - |     - |     424 B |
| ImmutableDictionary_update |   500 | 1,325.15 ns | 11.9046 ns | 11.1356 ns | 0.0763 |     - |     - |     488 B |
|             **FSharpX_update** |  **1000** | **1,178.53 ns** | **10.2173 ns** |  **9.5573 ns** | **0.1621** |     **-** |     **-** |    **1024 B** |
|      HashMapOkasaki_update |  1000 |   333.71 ns |  2.1515 ns |  2.0125 ns | 0.0720 |     - |     - |     456 B |
|           FSharpMap_update |  1000 |   734.74 ns |  8.2545 ns |  7.7212 ns | 0.0668 |     - |     - |     424 B |
| ImmutableDictionary_update |  1000 | 1,355.86 ns | 18.5289 ns | 17.3320 ns | 0.0763 |     - |     - |     488 B |
|             **FSharpX_update** |  **2000** | **1,186.78 ns** | **13.6563 ns** | **12.7741 ns** | **0.1621** |     **-** |     **-** |    **1024 B** |
|      HashMapOkasaki_update |  2000 |   374.79 ns |  2.7472 ns |  2.5698 ns | 0.0787 |     - |     - |     496 B |
|           FSharpMap_update |  2000 |   731.54 ns | 11.6263 ns | 10.8752 ns | 0.0668 |     - |     - |     424 B |
| ImmutableDictionary_update |  2000 | 1,324.59 ns | 12.2699 ns | 11.4773 ns | 0.0763 |     - |     - |     488 B |
|             **FSharpX_update** |  **3000** | **1,204.73 ns** | **15.2043 ns** | **13.4782 ns** | **0.1717** |     **-** |     **-** |    **1088 B** |
|      HashMapOkasaki_update |  3000 |   417.76 ns |  4.7813 ns |  4.2385 ns | 0.0849 |     - |     - |     536 B |
|           FSharpMap_update |  3000 |   941.50 ns |  6.5248 ns |  6.1033 ns | 0.0820 |     - |     - |     520 B |
| ImmutableDictionary_update |  3000 | 1,641.72 ns | 23.3535 ns | 19.5012 ns | 0.0935 |     - |     - |     600 B |
|             **FSharpX_update** |  **4000** | **1,214.92 ns** | **22.7565 ns** | **21.2864 ns** | **0.1717** |     **-** |     **-** |    **1088 B** |
|      HashMapOkasaki_update |  4000 |   401.42 ns |  7.7156 ns |  7.2172 ns | 0.0849 |     - |     - |     536 B |
|           FSharpMap_update |  4000 |   733.52 ns | 11.9595 ns |  9.3372 ns | 0.0668 |     - |     - |     424 B |
| ImmutableDictionary_update |  4000 | 1,349.77 ns | 13.4846 ns | 12.6135 ns | 0.0763 |     - |     - |     488 B |
|             **FSharpX_update** |  **5000** | **1,206.58 ns** | **23.1385 ns** | **21.6437 ns** | **0.1812** |     **-** |     **-** |    **1152 B** |
|      HashMapOkasaki_update |  5000 |   439.30 ns |  3.5564 ns |  3.3267 ns | 0.0911 |     - |     - |     576 B |
|           FSharpMap_update |  5000 |   942.73 ns | 17.9970 ns | 16.8344 ns | 0.0820 |     - |     - |     520 B |
| ImmutableDictionary_update |  5000 | 1,622.24 ns | 14.3467 ns | 13.4199 ns | 0.0935 |     - |     - |     600 B |
|             **FSharpX_update** | **10000** | **1,503.05 ns** | **17.7561 ns** | **15.7403 ns** | **0.2155** |     **-** |     **-** |    **1368 B** |
|      HashMapOkasaki_update | 10000 |   474.65 ns |  3.5653 ns |  3.1605 ns | 0.0978 |     - |     - |     616 B |
|           FSharpMap_update | 10000 |   945.33 ns | 17.8336 ns | 15.8091 ns | 0.0820 |     - |     - |     520 B |
| ImmutableDictionary_update | 10000 | 1,629.10 ns | 15.6573 ns | 13.0746 ns | 0.0935 |     - |     - |     600 B |
|             **FSharpX_update** | **20000** | **1,527.98 ns** | **25.4063 ns** | **23.7651 ns** | **0.2155** |     **-** |     **-** |    **1368 B** |
|      HashMapOkasaki_update | 20000 |   517.27 ns |  4.0251 ns |  3.5682 ns | 0.1040 |     - |     - |     656 B |
|           FSharpMap_update | 20000 |   937.95 ns |  8.8343 ns |  8.2636 ns | 0.0820 |     - |     - |     520 B |
| ImmutableDictionary_update | 20000 | 1,629.80 ns | 16.6590 ns | 15.5828 ns | 0.0935 |     - |     - |     600 B |
|             **FSharpX_update** | **30000** | **1,500.40 ns** | **23.6566 ns** | **20.9709 ns** | **0.2136** |     **-** |     **-** |    **1368 B** |
|      HashMapOkasaki_update | 30000 |   559.29 ns |  6.8635 ns |  5.7313 ns | 0.1040 |     - |     - |     656 B |
|           FSharpMap_update | 30000 | 1,139.79 ns | 14.7531 ns | 13.0783 ns | 0.0973 |     - |     - |     616 B |
| ImmutableDictionary_update | 30000 | 1,961.78 ns | 19.9364 ns | 18.6485 ns | 0.1106 |     - |     - |     712 B |
