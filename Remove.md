add an existing element (N/2) from the Map of size N.

![Chart](https://fshade.org/images/remove.svg)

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
|      **HashMapOkasaki_remove** |     **0** |    **39.00 ns** |  **0.5713 ns** |  **0.5344 ns** | **0.0038** |     **-** |     **-** |      **24 B** |
|           FSharpMap_remove |     0 |    29.74 ns |  0.5865 ns |  0.5486 ns | 0.0063 |     - |     - |      40 B |
|             FSharpX_remove |     0 |    71.44 ns |  0.5573 ns |  0.5213 ns | 0.0075 |     - |     - |      48 B |
| ImmutableDictionary_remove |     0 |    61.20 ns |  0.6215 ns |  0.5510 ns |      - |     - |     - |         - |
|      **HashMapOkasaki_remove** |    **10** |   **151.03 ns** |  **2.2282 ns** |  **2.0842 ns** | **0.0226** |     **-** |     **-** |     **144 B** |
|           FSharpMap_remove |    10 |   265.76 ns |  3.0128 ns |  2.8182 ns | 0.0291 |     - |     - |     184 B |
|             FSharpX_remove |    10 |   735.85 ns | 12.4285 ns | 11.6257 ns | 0.0973 |     - |     - |     616 B |
| ImmutableDictionary_remove |    10 |   538.75 ns |  5.5952 ns |  4.3684 ns | 0.0324 |     - |     - |     208 B |
|      **HashMapOkasaki_remove** |    **20** |   **183.73 ns** |  **1.2610 ns** |  **1.1795 ns** | **0.0291** |     **-** |     **-** |     **184 B** |
|           FSharpMap_remove |    20 |   295.22 ns |  4.0535 ns |  3.3849 ns | 0.0339 |     - |     - |     216 B |
|             FSharpX_remove |    20 |   725.20 ns |  9.1996 ns |  8.1552 ns | 0.0973 |     - |     - |     616 B |
| ImmutableDictionary_remove |    20 |   662.01 ns | 10.4613 ns |  8.7356 ns | 0.0410 |     - |     - |     264 B |
|      **HashMapOkasaki_remove** |    **30** |   **182.80 ns** |  **2.9211 ns** |  **2.7324 ns** | **0.0291** |     **-** |     **-** |     **184 B** |
|           FSharpMap_remove |    30 |   398.00 ns |  4.8137 ns |  4.5027 ns | 0.0367 |     - |     - |     232 B |
|             FSharpX_remove |    30 |   741.68 ns |  8.6663 ns |  8.1064 ns | 0.0973 |     - |     - |     616 B |
| ImmutableDictionary_remove |    30 |   653.10 ns | 12.2933 ns | 11.4991 ns | 0.0410 |     - |     - |     264 B |
|      **HashMapOkasaki_remove** |    **40** |   **218.30 ns** |  **4.0115 ns** |  **3.3498 ns** | **0.0355** |     **-** |     **-** |     **224 B** |
|           FSharpMap_remove |    40 |   369.93 ns |  3.1027 ns |  2.7505 ns | 0.0467 |     - |     - |     296 B |
|             FSharpX_remove |    40 |   726.92 ns |  8.2317 ns |  7.2972 ns | 0.0973 |     - |     - |     616 B |
| ImmutableDictionary_remove |    40 |   778.01 ns |  6.9094 ns |  6.4630 ns | 0.0505 |     - |     - |     320 B |
|      **HashMapOkasaki_remove** |    **50** |   **211.58 ns** |  **2.6402 ns** |  **2.4697 ns** | **0.0355** |     **-** |     **-** |     **224 B** |
|           FSharpMap_remove |    50 |   485.62 ns |  5.8063 ns |  5.4312 ns | 0.0439 |     - |     - |     280 B |
|             FSharpX_remove |    50 |   724.17 ns |  4.2420 ns |  3.3119 ns | 0.0973 |     - |     - |     616 B |
| ImmutableDictionary_remove |    50 |   790.29 ns | 15.4844 ns | 12.0892 ns | 0.0505 |     - |     - |     320 B |
|      **HashMapOkasaki_remove** |   **100** |   **248.26 ns** |  **4.6016 ns** |  **4.3044 ns** | **0.0415** |     **-** |     **-** |     **264 B** |
|           FSharpMap_remove |   100 |   585.76 ns |  3.1364 ns |  2.7803 ns | 0.0563 |     - |     - |     360 B |
|             FSharpX_remove |   100 |   847.11 ns | 12.7777 ns | 11.3271 ns | 0.1078 |     - |     - |     680 B |
| ImmutableDictionary_remove |   100 |   917.55 ns | 10.3858 ns |  9.7149 ns | 0.0591 |     - |     - |     376 B |
|      **HashMapOkasaki_remove** |   **200** |   **276.09 ns** |  **2.1964 ns** |  **2.0546 ns** | **0.0482** |     **-** |     **-** |     **304 B** |
|           FSharpMap_remove |   200 |   652.19 ns |  6.5807 ns |  5.8336 ns | 0.0696 |     - |     - |     440 B |
|             FSharpX_remove |   200 |   883.20 ns |  9.1203 ns |  7.6159 ns | 0.1278 |     - |     - |     808 B |
| ImmutableDictionary_remove |   200 | 1,035.43 ns | 10.2332 ns |  9.0715 ns | 0.0668 |     - |     - |     432 B |
|      **HashMapOkasaki_remove** |   **300** |   **305.12 ns** |  **2.1828 ns** |  **2.0418 ns** | **0.0544** |     **-** |     **-** |     **344 B** |
|           FSharpMap_remove |   300 |   688.32 ns |  7.7827 ns |  7.2800 ns | 0.0639 |     - |     - |     408 B |
|             FSharpX_remove |   300 | 1,062.16 ns |  9.0879 ns |  8.0562 ns | 0.1507 |     - |     - |     960 B |
| ImmutableDictionary_remove |   300 | 1,031.45 ns | 11.2298 ns |  9.9549 ns | 0.0668 |     - |     - |     432 B |
|      **HashMapOkasaki_remove** |   **400** |   **310.75 ns** |  **4.1401 ns** |  **3.6701 ns** | **0.0544** |     **-** |     **-** |     **344 B** |
|           FSharpMap_remove |   400 |   725.42 ns | 13.1380 ns | 12.2893 ns | 0.0820 |     - |     - |     520 B |
|             FSharpX_remove |   400 | 1,030.21 ns | 11.0013 ns |  9.1866 ns | 0.1507 |     - |     - |     960 B |
| ImmutableDictionary_remove |   400 | 1,151.81 ns |  8.3696 ns |  7.8289 ns | 0.0763 |     - |     - |     488 B |
|      **HashMapOkasaki_remove** |   **500** |   **306.78 ns** |  **3.4211 ns** |  **3.0327 ns** | **0.0544** |     **-** |     **-** |     **344 B** |
|           FSharpMap_remove |   500 |   784.49 ns |  9.8184 ns |  8.7038 ns | 0.0715 |     - |     - |     456 B |
|             FSharpX_remove |   500 | 1,120.56 ns | 22.2654 ns | 21.8676 ns | 0.1507 |     - |     - |     960 B |
| ImmutableDictionary_remove |   500 | 1,149.45 ns | 10.6092 ns |  8.8592 ns | 0.0763 |     - |     - |     488 B |
|      **HashMapOkasaki_remove** |  **1000** |   **342.74 ns** |  **6.5589 ns** |  **6.1352 ns** | **0.0606** |     **-** |     **-** |     **384 B** |
|           FSharpMap_remove |  1000 |   842.86 ns |  6.8762 ns |  6.0956 ns | 0.0849 |     - |     - |     536 B |
|             FSharpX_remove |  1000 | 1,027.60 ns |  5.7718 ns |  5.3990 ns | 0.1507 |     - |     - |     960 B |
| ImmutableDictionary_remove |  1000 | 1,256.35 ns | 15.2613 ns | 14.2754 ns | 0.0858 |     - |     - |     544 B |
|      **HashMapOkasaki_remove** |  **2000** |   **374.46 ns** |  **5.5229 ns** |  **5.1661 ns** | **0.0672** |     **-** |     **-** |     **424 B** |
|           FSharpMap_remove |  2000 |   928.94 ns | 11.8484 ns | 11.0830 ns | 0.0973 |     - |     - |     616 B |
|             FSharpX_remove |  2000 | 1,088.55 ns | 12.3778 ns | 10.3360 ns | 0.1507 |     - |     - |     960 B |
| ImmutableDictionary_remove |  2000 | 1,403.40 ns | 18.1186 ns | 16.0617 ns | 0.0935 |     - |     - |     600 B |
|      **HashMapOkasaki_remove** |  **3000** |   **404.51 ns** |  **5.0083 ns** |  **4.6848 ns** | **0.0734** |     **-** |     **-** |     **464 B** |
|           FSharpMap_remove |  3000 | 1,055.18 ns | 13.8421 ns | 12.2707 ns | 0.0992 |     - |     - |     632 B |
|             FSharpX_remove |  3000 | 1,126.17 ns | 26.6825 ns | 27.4009 ns | 0.1621 |     - |     - |    1024 B |
| ImmutableDictionary_remove |  3000 | 1,552.51 ns | 30.2925 ns | 34.8849 ns | 0.1030 |     - |     - |     656 B |
|      **HashMapOkasaki_remove** |  **4000** |   **399.56 ns** |  **5.2950 ns** |  **4.9530 ns** | **0.0734** |     **-** |     **-** |     **464 B** |
|           FSharpMap_remove |  4000 | 1,025.72 ns | 13.0416 ns | 12.1991 ns | 0.1087 |     - |     - |     696 B |
|             FSharpX_remove |  4000 | 1,080.52 ns | 10.3954 ns |  9.2152 ns | 0.1621 |     - |     - |    1024 B |
| ImmutableDictionary_remove |  4000 | 1,520.07 ns | 15.0563 ns | 14.0836 ns | 0.1030 |     - |     - |     656 B |
|      **HashMapOkasaki_remove** |  **5000** |   **459.67 ns** |  **6.4275 ns** |  **5.6978 ns** | **0.0796** |     **-** |     **-** |     **504 B** |
|           FSharpMap_remove |  5000 | 1,057.26 ns | 12.2145 ns | 10.8279 ns | 0.0992 |     - |     - |     632 B |
|             FSharpX_remove |  5000 | 1,151.46 ns | 22.3134 ns | 23.8751 ns | 0.1717 |     - |     - |    1088 B |
| ImmutableDictionary_remove |  5000 | 1,540.39 ns | 29.8659 ns | 33.1959 ns | 0.1030 |     - |     - |     656 B |
|      **HashMapOkasaki_remove** | **10000** |   **505.64 ns** |  **8.4329 ns** |  **7.4755 ns** | **0.0858** |     **-** |     **-** |     **544 B** |
|           FSharpMap_remove | 10000 | 1,158.26 ns | 22.4603 ns | 24.0323 ns | 0.1125 |     - |     - |     712 B |
|             FSharpX_remove | 10000 | 1,382.48 ns | 12.8557 ns | 10.7351 ns | 0.2060 |     - |     - |    1304 B |
| ImmutableDictionary_remove | 10000 | 1,676.71 ns | 18.7976 ns | 17.5833 ns | 0.1125 |     - |     - |     712 B |
|      **HashMapOkasaki_remove** | **20000** |   **547.24 ns** |  **4.0626 ns** |  **3.6014 ns** | **0.0925** |     **-** |     **-** |     **584 B** |
|           FSharpMap_remove | 20000 | 1,221.17 ns | 12.9526 ns | 12.1159 ns | 0.1240 |     - |     - |     792 B |
|             FSharpX_remove | 20000 | 1,397.56 ns | 19.5767 ns | 18.3121 ns | 0.2060 |     - |     - |    1304 B |
| ImmutableDictionary_remove | 20000 | 1,835.77 ns | 16.8354 ns | 15.7479 ns | 0.1202 |     - |     - |     768 B |
|      **HashMapOkasaki_remove** | **30000** |   **542.38 ns** |  **2.8457 ns** |  **2.6618 ns** | **0.0925** |     **-** |     **-** |     **584 B** |
|           FSharpMap_remove | 30000 | 1,341.69 ns | 18.8811 ns | 16.7376 ns | 0.1278 |     - |     - |     808 B |
|             FSharpX_remove | 30000 | 1,456.28 ns | 23.5531 ns | 22.0316 ns | 0.2060 |     - |     - |    1304 B |
| ImmutableDictionary_remove | 30000 | 1,964.19 ns | 11.0663 ns | 10.3514 ns | 0.1297 |     - |     - |     824 B |
