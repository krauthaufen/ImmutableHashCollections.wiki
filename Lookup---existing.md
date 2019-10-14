Tries to find an existing entry in the Map of size `N` (using the key `N/2`).

![Chart](https://fshade.org/images/lookup_existing.svg)


``` ini

BenchmarkDotNet=v0.11.5, OS=ubuntu 14.04
Intel Xeon CPU E5-2620 0 2.00GHz, 2 CPU, 4 logical and 12 physical cores
.NET Core SDK=2.2.300
  [Host]     : .NET Core 2.1.11 (CoreCLR 4.6.27617.04, CoreFX 4.6.27617.02), 64bit RyuJIT DEBUG
  Job-UZHSGM : .NET Core 2.1.11 (CoreCLR 4.6.27617.04, CoreFX 4.6.27617.02), 64bit RyuJIT

MaxIterationCount=100  

```
|                      Method |     N |      Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
|---------------------------- |------ |----------:|----------:|----------:|-------:|------:|------:|----------:|
|      **HashMapOkasaki_tryFind** |     **0** |  **19.15 ns** | **0.1762 ns** | **0.1649 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |     0 |  12.32 ns | 0.0512 ns | 0.0479 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |     0 |  69.03 ns | 0.4793 ns | 0.4483 ns | 0.0075 |     - |     - |      48 B |
| ImmutableDictionary_tryFind |     0 |  24.52 ns | 0.1923 ns | 0.1605 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |    **10** |  **44.88 ns** | **0.4763 ns** | **0.4455 ns** | **0.0038** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind |    10 |  58.00 ns | 0.6773 ns | 0.6335 ns | 0.0037 |     - |     - |      24 B |
|         FSharpX_containsKey |    10 | 211.17 ns | 1.9221 ns | 1.7979 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |    10 |  44.87 ns | 0.4436 ns | 0.4150 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |    **20** |  **46.86 ns** | **1.0114 ns** | **0.8966 ns** | **0.0038** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind |    20 |  63.73 ns | 0.9221 ns | 0.8174 ns | 0.0037 |     - |     - |      24 B |
|         FSharpX_containsKey |    20 | 209.22 ns | 1.9297 ns | 1.8051 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |    20 |  45.20 ns | 0.5342 ns | 0.4997 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |    **30** |  **48.31 ns** | **0.7658 ns** | **0.6788 ns** | **0.0038** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind |    30 |  92.71 ns | 0.3373 ns | 0.3155 ns | 0.0037 |     - |     - |      24 B |
|         FSharpX_containsKey |    30 | 212.98 ns | 1.8709 ns | 1.7500 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |    30 |  47.86 ns | 0.9909 ns | 0.9269 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |    **40** |  **49.81 ns** | **0.4952 ns** | **0.4632 ns** | **0.0038** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind |    40 |  62.81 ns | 0.6887 ns | 0.6442 ns | 0.0037 |     - |     - |      24 B |
|         FSharpX_containsKey |    40 | 215.47 ns | 3.1652 ns | 2.9608 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |    40 |  45.45 ns | 0.6726 ns | 0.6292 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |    **50** |  **49.60 ns** | **0.5340 ns** | **0.4995 ns** | **0.0038** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind |    50 | 102.66 ns | 0.7837 ns | 0.6947 ns | 0.0037 |     - |     - |      24 B |
|         FSharpX_containsKey |    50 | 214.00 ns | 2.7430 ns | 2.4316 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |    50 |  49.25 ns | 0.6857 ns | 0.6078 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |   **100** |  **52.41 ns** | **0.7135 ns** | **0.6674 ns** | **0.0037** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind |   100 | 109.72 ns | 1.4860 ns | 1.3173 ns | 0.0037 |     - |     - |      24 B |
|         FSharpX_containsKey |   100 | 211.41 ns | 1.8791 ns | 1.7577 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |   100 |  49.85 ns | 0.7757 ns | 0.7256 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |   **200** |  **54.79 ns** | **0.6050 ns** | **0.5659 ns** | **0.0037** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind |   200 | 110.45 ns | 1.1964 ns | 0.9991 ns | 0.0036 |     - |     - |      24 B |
|         FSharpX_containsKey |   200 | 209.52 ns | 2.3511 ns | 2.0842 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |   200 |  50.18 ns | 0.6648 ns | 0.6218 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |   **300** |  **57.92 ns** | **0.5149 ns** | **0.4565 ns** | **0.0037** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind |   300 | 124.79 ns | 1.0248 ns | 0.9586 ns | 0.0036 |     - |     - |      24 B |
|         FSharpX_containsKey |   300 | 228.34 ns | 2.7634 ns | 2.5849 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |   300 |  50.79 ns | 0.6844 ns | 0.6067 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |   **400** |  **58.20 ns** | **0.7138 ns** | **0.6677 ns** | **0.0037** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind |   400 | 108.51 ns | 1.2769 ns | 1.1944 ns | 0.0037 |     - |     - |      24 B |
|         FSharpX_containsKey |   400 | 227.80 ns | 3.6629 ns | 3.2470 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |   400 |  49.89 ns | 0.7883 ns | 0.7374 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |   **500** |  **58.66 ns** | **0.9303 ns** | **0.8702 ns** | **0.0037** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind |   500 | 147.57 ns | 0.6654 ns | 0.5899 ns | 0.0036 |     - |     - |      24 B |
|         FSharpX_containsKey |   500 | 228.66 ns | 1.8810 ns | 1.5707 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |   500 |  52.55 ns | 0.4868 ns | 0.4316 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |  **1000** |  **60.70 ns** | **0.7346 ns** | **0.6872 ns** | **0.0037** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind |  1000 | 146.17 ns | 0.6178 ns | 0.5779 ns | 0.0036 |     - |     - |      24 B |
|         FSharpX_containsKey |  1000 | 228.78 ns | 2.9913 ns | 2.6517 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |  1000 |  51.89 ns | 1.0359 ns | 0.8651 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |  **2000** |  **63.59 ns** | **0.5561 ns** | **0.5202 ns** | **0.0037** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind |  2000 | 145.56 ns | 0.7472 ns | 0.6989 ns | 0.0036 |     - |     - |      24 B |
|         FSharpX_containsKey |  2000 | 227.41 ns | 3.5963 ns | 3.3640 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |  2000 |  52.00 ns | 0.6647 ns | 0.6218 ns | 0.0037 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |  **3000** |  **66.49 ns** | **0.5544 ns** | **0.5185 ns** | **0.0037** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind |  3000 | 175.28 ns | 1.2559 ns | 1.1747 ns | 0.0036 |     - |     - |      24 B |
|         FSharpX_containsKey |  3000 | 227.63 ns | 2.5225 ns | 2.1064 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |  3000 |  55.78 ns | 0.9115 ns | 0.8526 ns | 0.0037 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |  **4000** |  **69.47 ns** | **0.8913 ns** | **0.8337 ns** | **0.0037** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind |  4000 | 145.28 ns | 0.7970 ns | 0.7065 ns | 0.0036 |     - |     - |      24 B |
|         FSharpX_containsKey |  4000 | 225.63 ns | 2.2313 ns | 2.0872 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |  4000 |  51.73 ns | 0.6119 ns | 0.5425 ns | 0.0037 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |  **5000** |  **68.79 ns** | **1.4139 ns** | **1.3225 ns** | **0.0037** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind |  5000 | 169.84 ns | 2.4130 ns | 2.2571 ns | 0.0036 |     - |     - |      24 B |
|         FSharpX_containsKey |  5000 | 226.20 ns | 3.9124 ns | 3.2670 ns | 0.0148 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |  5000 |  57.77 ns | 0.6999 ns | 0.6547 ns | 0.0037 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** | **10000** |  **71.50 ns** | **0.8721 ns** | **0.7731 ns** | **0.0037** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind | 10000 | 170.91 ns | 1.9281 ns | 1.7093 ns | 0.0036 |     - |     - |      24 B |
|         FSharpX_containsKey | 10000 | 271.08 ns | 4.2846 ns | 4.0078 ns | 0.0148 |     - |     - |      96 B |
| ImmutableDictionary_tryFind | 10000 |  58.27 ns | 1.8046 ns | 1.5069 ns | 0.0037 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** | **20000** |  **74.09 ns** | **0.9153 ns** | **0.8562 ns** | **0.0037** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind | 20000 | 169.75 ns | 1.8210 ns | 1.7034 ns | 0.0036 |     - |     - |      24 B |
|         FSharpX_containsKey | 20000 | 269.76 ns | 2.4277 ns | 2.1521 ns | 0.0148 |     - |     - |      96 B |
| ImmutableDictionary_tryFind | 20000 |  58.62 ns | 0.9551 ns | 0.8934 ns | 0.0037 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** | **30000** |  **74.05 ns** | **0.7701 ns** | **0.7204 ns** | **0.0037** |     **-** |     **-** |      **24 B** |
|           FSharpMap_tryFind | 30000 | 203.07 ns | 1.6334 ns | 1.4480 ns | 0.0036 |     - |     - |      24 B |
|         FSharpX_containsKey | 30000 | 270.17 ns | 1.4472 ns | 1.2829 ns | 0.0148 |     - |     - |      96 B |
| ImmutableDictionary_tryFind | 30000 |  62.44 ns | 0.7140 ns | 0.6330 ns | 0.0037 |     - |     - |      24 B |
