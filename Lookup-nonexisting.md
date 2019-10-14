Tries to find a non-existing entry in the Map of size `N` (using the missing key `N/2`).

![Chart](https://fshade.org/images/lookup_nonexisting.svg)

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
|      **HashMapOkasaki_tryFind** |     **0** |  **18.51 ns** | **0.0545 ns** | **0.0483 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |     0 |  12.68 ns | 0.0544 ns | 0.0508 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |     0 |  70.18 ns | 0.9053 ns | 0.8468 ns | 0.0075 |     - |     - |      48 B |
| ImmutableDictionary_tryFind |     0 |  24.61 ns | 0.5719 ns | 0.5349 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |    **10** |  **26.78 ns** | **0.0685 ns** | **0.0641 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |    10 |  46.16 ns | 0.0994 ns | 0.0881 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |    10 | 149.24 ns | 1.7665 ns | 1.6524 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |    10 |  31.76 ns | 0.5547 ns | 0.5189 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |    **20** |  **29.33 ns** | **0.1927 ns** | **0.1709 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |    20 |  61.11 ns | 0.3193 ns | 0.2987 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |    20 | 144.13 ns | 1.5916 ns | 1.4887 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |    20 |  34.03 ns | 0.5234 ns | 0.4896 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |    **30** |  **28.71 ns** | **0.1564 ns** | **0.1463 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |    30 |  80.22 ns | 0.3881 ns | 0.3630 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |    30 | 145.35 ns | 2.5202 ns | 2.3574 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |    30 |  35.85 ns | 0.8516 ns | 0.8364 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |    **40** |  **31.84 ns** | **0.1397 ns** | **0.1307 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |    40 |  77.86 ns | 0.6256 ns | 0.5546 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |    40 | 143.10 ns | 0.9169 ns | 0.7656 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |    40 |  35.85 ns | 0.5979 ns | 0.4993 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |    **50** |  **33.31 ns** | **0.0641 ns** | **0.0599 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |    50 |  90.99 ns | 0.5182 ns | 0.4847 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |    50 | 146.66 ns | 2.1279 ns | 1.9905 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |    50 |  38.33 ns | 0.8781 ns | 0.9395 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |   **100** |  **35.14 ns** | **0.3087 ns** | **0.2737 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |   100 | 105.77 ns | 0.7600 ns | 0.6737 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |   100 | 157.08 ns | 0.9238 ns | 0.7714 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |   100 |  39.97 ns | 0.5443 ns | 0.4825 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |   **200** |  **37.13 ns** | **0.3923 ns** | **0.3670 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |   200 | 122.55 ns | 0.7844 ns | 0.6953 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |   200 | 155.33 ns | 2.7920 ns | 2.6117 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |   200 |  43.13 ns | 0.3844 ns | 0.3408 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |   **300** |  **40.16 ns** | **0.1419 ns** | **0.1258 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |   300 | 121.84 ns | 0.9736 ns | 0.9107 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |   300 | 156.55 ns | 1.9977 ns | 1.8687 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |   300 |  42.63 ns | 0.6357 ns | 0.5947 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |   **400** |  **39.78 ns** | **0.2642 ns** | **0.2472 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |   400 | 137.05 ns | 0.8081 ns | 0.7559 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |   400 | 158.92 ns | 2.0822 ns | 1.8458 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |   400 |  44.73 ns | 0.6519 ns | 0.6098 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |   **500** |  **39.76 ns** | **0.2095 ns** | **0.1749 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |   500 | 140.77 ns | 1.0926 ns | 1.0220 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |   500 | 158.52 ns | 1.0904 ns | 1.0200 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |   500 |  44.73 ns | 1.5271 ns | 1.3537 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |  **1000** |  **43.13 ns** | **0.2480 ns** | **0.2320 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |  1000 | 158.61 ns | 0.3483 ns | 0.3258 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |  1000 | 156.94 ns | 1.6471 ns | 1.5407 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |  1000 |  46.14 ns | 0.8017 ns | 0.7499 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |  **2000** |  **45.44 ns** | **0.5325 ns** | **0.4981 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |  2000 | 174.99 ns | 2.2726 ns | 1.8977 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |  2000 | 161.21 ns | 2.8486 ns | 2.6646 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |  2000 |  49.37 ns | 0.5767 ns | 0.5395 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |  **3000** |  **80.64 ns** | **0.3582 ns** | **0.3351 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |  3000 | 189.30 ns | 0.3431 ns | 0.3209 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |  3000 | 206.13 ns | 2.1583 ns | 2.0189 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |  3000 |  50.23 ns | 0.6283 ns | 0.5878 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |  **4000** |  **47.45 ns** | **0.3350 ns** | **0.3133 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |  4000 | 190.10 ns | 0.5359 ns | 0.4751 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |  4000 | 203.21 ns | 2.0739 ns | 1.9399 ns | 0.0148 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |  4000 |  50.74 ns | 0.3529 ns | 0.2947 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** |  **5000** |  **51.06 ns** | **0.1654 ns** | **0.1547 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind |  5000 | 183.96 ns | 1.0909 ns | 1.0205 ns |      - |     - |     - |         - |
|         FSharpX_containsKey |  5000 | 201.13 ns | 1.0461 ns | 0.9785 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind |  5000 |  50.93 ns | 0.5713 ns | 0.5344 ns | 0.0038 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** | **10000** |  **54.11 ns** | **0.3461 ns** | **0.3238 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind | 10000 | 198.66 ns | 1.4658 ns | 1.3712 ns |      - |     - |     - |         - |
|         FSharpX_containsKey | 10000 | 200.10 ns | 1.8365 ns | 1.7178 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind | 10000 |  52.71 ns | 0.8616 ns | 0.8059 ns | 0.0037 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** | **20000** |  **56.79 ns** | **0.2977 ns** | **0.2785 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind | 20000 | 215.72 ns | 0.4816 ns | 0.4505 ns |      - |     - |     - |         - |
|         FSharpX_containsKey | 20000 | 173.71 ns | 2.0347 ns | 1.9033 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind | 20000 |  57.03 ns | 0.5556 ns | 0.4639 ns | 0.0037 |     - |     - |      24 B |
|      **HashMapOkasaki_tryFind** | **30000** |  **55.34 ns** | **0.3295 ns** | **0.2752 ns** |      **-** |     **-** |     **-** |         **-** |
|           FSharpMap_tryFind | 30000 | 232.30 ns | 1.3803 ns | 1.2911 ns |      - |     - |     - |         - |
|         FSharpX_containsKey | 30000 | 173.06 ns | 2.1846 ns | 2.0435 ns | 0.0150 |     - |     - |      96 B |
| ImmutableDictionary_tryFind | 30000 |  58.81 ns | 0.2543 ns | 0.2123 ns | 0.0037 |     - |     - |      24 B |
