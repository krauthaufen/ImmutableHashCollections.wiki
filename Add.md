add a non-existing element (`N/2`) to the Map of size `N`.

![Chart](https://fshade.org/images/add.svg)

``` ini

BenchmarkDotNet=v0.11.5, OS=ubuntu 14.04
Intel Xeon CPU E5-2620 0 2.00GHz, 2 CPU, 4 logical and 12 physical cores
.NET Core SDK=2.2.300
  [Host]     : .NET Core 2.1.11 (CoreCLR 4.6.27617.04, CoreFX 4.6.27617.02), 64bit RyuJIT DEBUG
  Job-UZHSGM : .NET Core 2.1.11 (CoreCLR 4.6.27617.04, CoreFX 4.6.27617.02), 64bit RyuJIT

MaxIterationCount=100  

```
|                  Method |     N |        Mean |      Error |     StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------------------ |------ |------------:|-----------:|-----------:|-------:|------:|------:|----------:|
|      **HashMapOkasaki_add** |     **0** |    **52.20 ns** |  **0.7698 ns** |  **0.6824 ns** | **0.0089** |     **-** |     **-** |      **56 B** |
|           FSharpMap_add |     0 |    39.24 ns |  0.5023 ns |  0.4452 ns | 0.0101 |     - |     - |      64 B |
|             FSharpX_add |     0 |    87.99 ns |  1.1280 ns |  0.9999 ns | 0.0139 |     - |     - |      88 B |
| ImmutableDictionary_add |     0 |   286.53 ns |  3.1711 ns |  2.9663 ns | 0.0148 |     - |     - |      96 B |
|      **HashMapOkasaki_add** |    **10** |   **150.53 ns** |  **1.5748 ns** |  **1.4731 ns** | **0.0341** |     **-** |     **-** |     **216 B** |
|           FSharpMap_add |    10 |   238.02 ns |  2.9747 ns |  2.4840 ns | 0.0291 |     - |     - |     184 B |
|             FSharpX_add |    10 |   725.67 ns |  7.8720 ns |  7.3634 ns | 0.1135 |     - |     - |     720 B |
| ImmutableDictionary_add |    10 |   729.91 ns |  6.9927 ns |  6.5409 ns | 0.0410 |     - |     - |     264 B |
|      **HashMapOkasaki_add** |    **20** |   **206.26 ns** |  **2.1989 ns** |  **1.9493 ns** | **0.0405** |     **-** |     **-** |     **256 B** |
|           FSharpMap_add |    20 |   331.17 ns |  5.0253 ns |  4.7007 ns | 0.0367 |     - |     - |     232 B |
|             FSharpX_add |    20 |   670.26 ns |  9.1783 ns |  7.6643 ns | 0.1135 |     - |     - |     720 B |
| ImmutableDictionary_add |    20 |   851.15 ns | 14.2937 ns | 13.3703 ns | 0.0505 |     - |     - |     320 B |
|      **HashMapOkasaki_add** |    **30** |   **207.19 ns** |  **2.0280 ns** |  **1.8970 ns** | **0.0405** |     **-** |     **-** |     **256 B** |
|           FSharpMap_add |    30 |   420.03 ns |  6.3034 ns |  5.8962 ns | 0.0443 |     - |     - |     280 B |
|             FSharpX_add |    30 |   680.60 ns |  5.8456 ns |  4.8813 ns | 0.1135 |     - |     - |     720 B |
| ImmutableDictionary_add |    30 |   979.93 ns | 11.2218 ns | 10.4969 ns | 0.0591 |     - |     - |     376 B |
|      **HashMapOkasaki_add** |    **40** |   **234.60 ns** |  **2.4810 ns** |  **2.1993 ns** | **0.0470** |     **-** |     **-** |     **296 B** |
|           FSharpMap_add |    40 |   426.44 ns |  4.5837 ns |  4.2876 ns | 0.0443 |     - |     - |     280 B |
|             FSharpX_add |    40 |   674.82 ns |  8.3993 ns |  7.8567 ns | 0.1135 |     - |     - |     720 B |
| ImmutableDictionary_add |    40 |   982.11 ns | 12.7744 ns | 11.9492 ns | 0.0591 |     - |     - |     376 B |
|      **HashMapOkasaki_add** |    **50** |   **229.15 ns** |  **3.0918 ns** |  **2.8921 ns** | **0.0470** |     **-** |     **-** |     **296 B** |
|           FSharpMap_add |    50 |   519.39 ns |  5.2782 ns |  4.6790 ns | 0.0515 |     - |     - |     328 B |
|             FSharpX_add |    50 |   733.45 ns |  6.9820 ns |  6.1894 ns | 0.1135 |     - |     - |     720 B |
| ImmutableDictionary_add |    50 | 1,139.31 ns |  8.5297 ns |  7.9787 ns | 0.0668 |     - |     - |     432 B |
|      **HashMapOkasaki_add** |   **100** |   **255.36 ns** |  **4.3492 ns** |  **4.0682 ns** | **0.0529** |     **-** |     **-** |     **336 B** |
|           FSharpMap_add |   100 |   620.47 ns |  9.2299 ns |  8.6337 ns | 0.0591 |     - |     - |     376 B |
|             FSharpX_add |   100 |   723.01 ns |  9.8291 ns |  8.7132 ns | 0.1049 |     - |     - |     664 B |
| ImmutableDictionary_add |   100 | 1,312.66 ns | 18.2814 ns | 17.1004 ns | 0.0763 |     - |     - |     488 B |
|      **HashMapOkasaki_add** |   **200** |   **279.20 ns** |  **3.7897 ns** |  **3.3595 ns** | **0.0596** |     **-** |     **-** |     **376 B** |
|           FSharpMap_add |   200 |   718.76 ns | 10.6808 ns |  9.4682 ns | 0.0668 |     - |     - |     424 B |
|             FSharpX_add |   200 |   777.99 ns |  9.8356 ns |  9.2002 ns | 0.1154 |     - |     - |     728 B |
| ImmutableDictionary_add |   200 | 1,414.34 ns | 14.6804 ns | 13.7320 ns | 0.0858 |     - |     - |     544 B |
|      **HashMapOkasaki_add** |   **300** |   **308.58 ns** |  **3.7393 ns** |  **3.1225 ns** | **0.0658** |     **-** |     **-** |     **416 B** |
|           FSharpMap_add |   300 |   708.59 ns |  6.4241 ns |  5.6948 ns | 0.0668 |     - |     - |     424 B |
|             FSharpX_add |   300 |   806.17 ns |  6.9200 ns |  6.1344 ns | 0.1202 |     - |     - |     760 B |
| ImmutableDictionary_add |   300 | 1,396.09 ns | 17.4944 ns | 14.6086 ns | 0.0858 |     - |     - |     544 B |
|      **HashMapOkasaki_add** |   **400** |   **307.63 ns** |  **2.1967 ns** |  **1.8343 ns** | **0.0658** |     **-** |     **-** |     **416 B** |
|           FSharpMap_add |   400 |   807.07 ns | 13.6399 ns | 12.7588 ns | 0.0744 |     - |     - |     472 B |
|             FSharpX_add |   400 |   971.67 ns | 11.2707 ns | 10.5426 ns | 0.1678 |     - |     - |    1064 B |
| ImmutableDictionary_add |   400 | 1,539.85 ns | 17.2385 ns | 14.3950 ns | 0.0935 |     - |     - |     600 B |
|      **HashMapOkasaki_add** |   **500** |   **305.86 ns** |  **3.4728 ns** |  **3.2485 ns** | **0.0658** |     **-** |     **-** |     **416 B** |
|           FSharpMap_add |   500 |   815.46 ns | 16.4391 ns | 18.2720 ns | 0.0744 |     - |     - |     472 B |
|             FSharpX_add |   500 |   970.75 ns | 18.9470 ns | 22.5550 ns | 0.1678 |     - |     - |    1064 B |
| ImmutableDictionary_add |   500 | 1,552.45 ns | 18.3747 ns | 17.1877 ns | 0.0916 |     - |     - |     600 B |
|      **HashMapOkasaki_add** |  **1000** |   **331.32 ns** |  **2.1487 ns** |  **1.9047 ns** | **0.0720** |     **-** |     **-** |     **456 B** |
|           FSharpMap_add |  1000 |   905.84 ns |  7.6971 ns |  7.1999 ns | 0.0820 |     - |     - |     520 B |
|             FSharpX_add |  1000 |   979.80 ns |  5.0200 ns |  4.1919 ns | 0.1678 |     - |     - |    1064 B |
| ImmutableDictionary_add |  1000 | 1,695.50 ns |  9.6783 ns |  9.0531 ns | 0.1030 |     - |     - |     656 B |
|      **HashMapOkasaki_add** |  **2000** |   **367.02 ns** |  **4.0126 ns** |  **3.7534 ns** | **0.0787** |     **-** |     **-** |     **496 B** |
|           FSharpMap_add |  2000 | 1,005.10 ns | 16.4129 ns | 13.7055 ns | 0.0896 |     - |     - |     568 B |
|             FSharpX_add |  2000 |   986.62 ns | 17.3462 ns | 15.3770 ns | 0.1678 |     - |     - |    1064 B |
| ImmutableDictionary_add |  2000 | 1,831.35 ns | 20.9752 ns | 19.6202 ns | 0.1125 |     - |     - |     712 B |
|      **HashMapOkasaki_add** |  **3000** |   **382.11 ns** |  **6.4401 ns** |  **6.0241 ns** | **0.0849** |     **-** |     **-** |     **536 B** |
|           FSharpMap_add |  3000 | 1,107.15 ns |  8.8749 ns |  8.3016 ns | 0.0973 |     - |     - |     616 B |
|             FSharpX_add |  3000 | 1,073.23 ns | 14.2022 ns | 12.5899 ns | 0.1583 |     - |     - |    1008 B |
| ImmutableDictionary_add |  3000 | 2,110.22 ns | 45.1665 ns | 42.2488 ns | 0.1183 |     - |     - |     768 B |
|      **HashMapOkasaki_add** |  **4000** |   **386.92 ns** |  **5.1771 ns** |  **4.3231 ns** | **0.0849** |     **-** |     **-** |     **536 B** |
|           FSharpMap_add |  4000 | 1,133.26 ns | 21.7116 ns | 20.3091 ns | 0.0973 |     - |     - |     616 B |
|             FSharpX_add |  4000 | 1,060.27 ns | 14.0225 ns | 12.4306 ns | 0.1583 |     - |     - |    1008 B |
| ImmutableDictionary_add |  4000 | 2,013.08 ns | 20.3958 ns | 19.0782 ns | 0.1183 |     - |     - |     768 B |
|      **HashMapOkasaki_add** |  **5000** |   **415.68 ns** |  **6.7622 ns** |  **5.9945 ns** | **0.0911** |     **-** |     **-** |     **576 B** |
|           FSharpMap_add |  5000 | 1,094.00 ns |  9.9519 ns |  9.3090 ns | 0.0973 |     - |     - |     616 B |
|             FSharpX_add |  5000 | 1,210.79 ns |  8.9809 ns |  7.9613 ns | 0.1640 |     - |     - |    1040 B |
| ImmutableDictionary_add |  5000 | 2,029.17 ns | 34.8109 ns | 29.0687 ns | 0.1183 |     - |     - |     768 B |
|      **HashMapOkasaki_add** | **10000** |   **470.86 ns** |  **5.7885 ns** |  **5.4146 ns** | **0.0978** |     **-** |     **-** |     **616 B** |
|           FSharpMap_add | 10000 | 1,224.43 ns | 14.7588 ns | 13.8054 ns | 0.1049 |     - |     - |     664 B |
|             FSharpX_add | 10000 | 1,129.66 ns | 20.8623 ns | 18.4939 ns | 0.1736 |     - |     - |    1104 B |
| ImmutableDictionary_add | 10000 | 2,197.37 ns | 25.1973 ns | 22.3367 ns | 0.1297 |     - |     - |     824 B |
|      **HashMapOkasaki_add** | **20000** |   **493.16 ns** |  **5.1753 ns** |  **4.8410 ns** | **0.1040** |     **-** |     **-** |     **656 B** |
|           FSharpMap_add | 20000 | 1,316.49 ns | 12.8429 ns | 12.0132 ns | 0.1125 |     - |     - |     712 B |
|             FSharpX_add | 20000 | 1,330.79 ns | 26.6178 ns | 24.8983 ns | 0.2232 |     - |     - |    1408 B |
| ImmutableDictionary_add | 20000 | 2,355.42 ns | 14.5301 ns | 12.8805 ns | 0.1373 |     - |     - |     880 B |
|      **HashMapOkasaki_add** | **30000** |   **498.76 ns** |  **3.1691 ns** |  **2.4742 ns** | **0.1040** |     **-** |     **-** |     **656 B** |
|           FSharpMap_add | 30000 | 1,446.81 ns | 28.6066 ns | 26.7587 ns | 0.1202 |     - |     - |     760 B |
|             FSharpX_add | 30000 | 1,283.22 ns | 14.9546 ns | 13.2568 ns | 0.2232 |     - |     - |    1408 B |
| ImmutableDictionary_add | 30000 | 2,524.20 ns | 22.6591 ns | 18.9213 ns | 0.1450 |     - |     - |     936 B |
