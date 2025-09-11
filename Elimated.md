[50565df2411e3eebd0bc99cbea37a8ea8263e401](https://github.com/wuke32767/Private-SomeRandomBenchmark/blob/50565df2411e3eebd0bc99cbea37a8ea8263e401/SomeRandomBenchmark/Elimated.cs#L12)

A test for dead code elimation. see https://discord.com/channels/403698615446536203/908809001834274887/1414253260981796874 for more context.
```

BenchmarkDotNet v0.14.0, Ubuntu 24.04.3 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 9.0.305
  [Host]     : .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2
  DefaultJob : .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2


```
| Method         | Mean      | Error     | StdDev    | Median    |
|--------------- |----------:|----------:|----------:|----------:|
| _Padding       | 0.0006 ns | 0.0011 ns | 0.0010 ns | 0.0000 ns |
| RunNotImported | 0.6238 ns | 0.0018 ns | 0.0016 ns | 0.6239 ns |
| RunFailed      | 0.6215 ns | 0.0012 ns | 0.0010 ns | 0.6214 ns |
| RunOk          | 0.6216 ns | 0.0007 ns | 0.0006 ns | 0.6216 ns |
| RunLateOk      | 0.9333 ns | 0.0017 ns | 0.0015 ns | 0.9331 ns |


// * Detailed results *

Elimated._Padding: DefaultJob

Runtime = .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2; GC = Concurrent Workstation

Mean = 0.001 ns, StdErr = 0.000 ns (43.66%), N = 15, StdDev = 0.001 ns

Min = 0.000 ns, Q1 = 0.000 ns, Median = 0.000 ns, Q3 = 0.000 ns, Max = 0.003 ns

IQR = 0.000 ns, LowerFence = -0.001 ns, UpperFence = 0.001 ns

ConfidenceInterval = [-0.000 ns; 0.002 ns] (CI 99.9%), Margin = 0.001 ns (180.75% of Mean)

Skewness = 1.29, Kurtosis = 2.9, MValue = 2.67

-------------------- Histogram --------------------

[-0.000 ns ; 0.001 ns) | @@@@@@@@@@@@

[ 0.001 ns ; 0.002 ns) | 

[ 0.002 ns ; 0.003 ns) | @@@

---------------------------------------------------



Elimated.RunNotImported: DefaultJob

Runtime = .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2; GC = Concurrent Workstation

Mean = 0.624 ns, StdErr = 0.000 ns (0.07%), N = 15, StdDev = 0.002 ns

Min = 0.622 ns, Q1 = 0.622 ns, Median = 0.624 ns, Q3 = 0.625 ns, Max = 0.626 ns

IQR = 0.003 ns, LowerFence = 0.618 ns, UpperFence = 0.630 ns

ConfidenceInterval = [0.622 ns; 0.626 ns] (CI 99.9%), Margin = 0.002 ns (0.28% of Mean)

Skewness = 0.07, Kurtosis = 1.35, MValue = 2

-------------------- Histogram --------------------

[0.621 ns ; 0.627 ns) | @@@@@@@@@@@@@@@

---------------------------------------------------



Elimated.RunFailed: DefaultJob

Runtime = .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2; GC = Concurrent Workstation

Mean = 0.622 ns, StdErr = 0.000 ns (0.04%), N = 13, StdDev = 0.001 ns

Min = 0.620 ns, Q1 = 0.621 ns, Median = 0.621 ns, Q3 = 0.622 ns, Max = 0.623 ns

IQR = 0.002 ns, LowerFence = 0.618 ns, UpperFence = 0.625 ns

ConfidenceInterval = [0.620 ns; 0.623 ns] (CI 99.9%), Margin = 0.001 ns (0.19% of Mean)

Skewness = 0.09, Kurtosis = 1.42, MValue = 2

-------------------- Histogram --------------------

[0.620 ns ; 0.624 ns) | @@@@@@@@@@@@@

---------------------------------------------------



Elimated.RunOk: DefaultJob

Runtime = .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2; GC = Concurrent Workstation

Mean = 0.622 ns, StdErr = 0.000 ns (0.02%), N = 13, StdDev = 0.001 ns

Min = 0.621 ns, Q1 = 0.621 ns, Median = 0.622 ns, Q3 = 0.622 ns, Max = 0.622 ns

IQR = 0.001 ns, LowerFence = 0.620 ns, UpperFence = 0.623 ns

ConfidenceInterval = [0.621 ns; 0.622 ns] (CI 99.9%), Margin = 0.001 ns (0.11% of Mean)

Skewness = -0.34, Kurtosis = 1.83, MValue = 2

-------------------- Histogram --------------------

[0.620 ns ; 0.623 ns) | @@@@@@@@@@@@@

---------------------------------------------------



Elimated.RunLateOk: DefaultJob

Runtime = .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2; GC = Concurrent Workstation

Mean = 0.933 ns, StdErr = 0.000 ns (0.04%), N = 14, StdDev = 0.002 ns

Min = 0.931 ns, Q1 = 0.932 ns, Median = 0.933 ns, Q3 = 0.934 ns, Max = 0.936 ns

IQR = 0.002 ns, LowerFence = 0.929 ns, UpperFence = 0.937 ns

ConfidenceInterval = [0.932 ns; 0.935 ns] (CI 99.9%), Margin = 0.002 ns (0.18% of Mean)

Skewness = 0.18, Kurtosis = 1.77, MValue = 2

-------------------- Histogram --------------------

[0.930 ns ; 0.937 ns) | @@@@@@@@@@@@@@

---------------------------------------------------



// * Summary *



BenchmarkDotNet v0.14.0, Ubuntu 24.04.3 LTS (Noble Numbat)

AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores

.NET SDK 9.0.305

  [Host]     : .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2

  DefaultJob : .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2





| Method         | Mean      | Error     | StdDev    | Median    |

|--------------- |----------:|----------:|----------:|----------:|

| _Padding       | 0.0006 ns | 0.0011 ns | 0.0010 ns | 0.0000 ns |

| RunNotImported | 0.6238 ns | 0.0018 ns | 0.0016 ns | 0.6239 ns |

| RunFailed      | 0.6215 ns | 0.0012 ns | 0.0010 ns | 0.6214 ns |

| RunOk          | 0.6216 ns | 0.0007 ns | 0.0006 ns | 0.6216 ns |

| RunLateOk      | 0.9333 ns | 0.0017 ns | 0.0015 ns | 0.9331 ns |



// * Warnings *

ZeroMeasurement

  Elimated._Padding: Default -> The method duration is indistinguishable from the empty method duration



// * Hints *

Outliers

  Elimated.RunFailed: Default -> 2 outliers were removed (2.26 ns, 2.26 ns)

  Elimated.RunOk: Default     -> 2 outliers were removed (2.26 ns, 2.27 ns)

  Elimated.RunLateOk: Default -> 1 outlier  was  removed (2.58 ns)



// * Legends *

  Mean   : Arithmetic mean of all measurements

  Error  : Half of 99.9% confidence interval

  StdDev : Standard deviation of all measurements

  Median : Value separating the higher half of all measurements (50th percentile)

  1 ns   : 1 Nanosecond (0.000000001 sec)



// ***** BenchmarkRunner: End *****

Run time: 00:02:28 (148.01 sec), executed benchmarks: 5



Global total time: 00:02:34 (154.76 sec), executed benchmarks: 5

// * Artifacts cleanup *

Artifacts cleanup is finished

