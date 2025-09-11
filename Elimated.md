[b38c0a992ee7fe85aae8771080e7c9fc04b63f42](https://github.com/wuke32767/Private-SomeRandomBenchmark/blob/b38c0a992ee7fe85aae8771080e7c9fc04b63f42/SomeRandomBenchmark/Elimated.cs#L12)

A test for dead code elimation. see https://discord.com/channels/403698615446536203/908809001834274887/1414253260981796874 for more context.
```

BenchmarkDotNet v0.14.0, Ubuntu 24.04.3 LTS (Noble Numbat)
AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores
.NET SDK 9.0.305
  [Host]     : .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2
  DefaultJob : .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2


```
| Method                  | Mean      | Error     | StdDev    |
|------------------------ |----------:|----------:|----------:|
| _Padding                | 0.0000 ns | 0.0000 ns | 0.0000 ns |
| RunNotImported          | 0.6217 ns | 0.0009 ns | 0.0007 ns |
| RunFailed               | 0.6215 ns | 0.0009 ns | 0.0008 ns |
| RunOk                   | 0.6214 ns | 0.0012 ns | 0.0009 ns |
| RunLateOk               | 0.9330 ns | 0.0014 ns | 0.0012 ns |
| RunNotImported_ColdPath | 0.6214 ns | 0.0014 ns | 0.0012 ns |


// * Detailed results *

Elimated._Padding: DefaultJob

Runtime = .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2; GC = Concurrent Workstation

Mean = 0.000 ns, StdErr = 0.000 ns (NaN%), N = 14, StdDev = 0.000 ns

Min = 0.000 ns, Q1 = 0.000 ns, Median = 0.000 ns, Q3 = 0.000 ns, Max = 0.000 ns

IQR = 0.000 ns, LowerFence = 0.000 ns, UpperFence = 0.000 ns

ConfidenceInterval = [0.000 ns; 0.000 ns] (CI 99.9%), Margin = 0.000 ns (NaN% of Mean)

Skewness = NaN, Kurtosis = NaN, MValue = 2

-------------------- Histogram --------------------

[-0.500 ns ; 0.500 ns) | @@@@@@@@@@@@@@

---------------------------------------------------



Elimated.RunNotImported: DefaultJob

Runtime = .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2; GC = Concurrent Workstation

Mean = 0.622 ns, StdErr = 0.000 ns (0.03%), N = 12, StdDev = 0.001 ns

Min = 0.620 ns, Q1 = 0.621 ns, Median = 0.622 ns, Q3 = 0.622 ns, Max = 0.623 ns

IQR = 0.001 ns, LowerFence = 0.619 ns, UpperFence = 0.624 ns

ConfidenceInterval = [0.621 ns; 0.623 ns] (CI 99.9%), Margin = 0.001 ns (0.15% of Mean)

Skewness = -0.23, Kurtosis = 1.7, MValue = 2

-------------------- Histogram --------------------

[0.620 ns ; 0.623 ns) | @@@@@@@@@@@@

---------------------------------------------------



Elimated.RunFailed: DefaultJob

Runtime = .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2; GC = Concurrent Workstation

Mean = 0.621 ns, StdErr = 0.000 ns (0.03%), N = 13, StdDev = 0.001 ns

Min = 0.620 ns, Q1 = 0.621 ns, Median = 0.621 ns, Q3 = 0.622 ns, Max = 0.623 ns

IQR = 0.001 ns, LowerFence = 0.619 ns, UpperFence = 0.624 ns

ConfidenceInterval = [0.621 ns; 0.622 ns] (CI 99.9%), Margin = 0.001 ns (0.15% of Mean)

Skewness = 0.18, Kurtosis = 1.55, MValue = 2

-------------------- Histogram --------------------

[0.620 ns ; 0.623 ns) | @@@@@@@@@@@@@

---------------------------------------------------



Elimated.RunOk: DefaultJob

Runtime = .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2; GC = Concurrent Workstation

Mean = 0.621 ns, StdErr = 0.000 ns (0.04%), N = 12, StdDev = 0.001 ns

Min = 0.620 ns, Q1 = 0.621 ns, Median = 0.621 ns, Q3 = 0.622 ns, Max = 0.624 ns

IQR = 0.001 ns, LowerFence = 0.619 ns, UpperFence = 0.623 ns

ConfidenceInterval = [0.620 ns; 0.623 ns] (CI 99.9%), Margin = 0.001 ns (0.19% of Mean)

Skewness = 1.3, Kurtosis = 4.01, MValue = 2

-------------------- Histogram --------------------

[0.620 ns ; 0.624 ns) | @@@@@@@@@@@@

---------------------------------------------------



Elimated.RunLateOk: DefaultJob

Runtime = .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2; GC = Concurrent Workstation

Mean = 0.933 ns, StdErr = 0.000 ns (0.04%), N = 14, StdDev = 0.001 ns

Min = 0.931 ns, Q1 = 0.932 ns, Median = 0.933 ns, Q3 = 0.934 ns, Max = 0.935 ns

IQR = 0.002 ns, LowerFence = 0.929 ns, UpperFence = 0.937 ns

ConfidenceInterval = [0.932 ns; 0.934 ns] (CI 99.9%), Margin = 0.001 ns (0.15% of Mean)

Skewness = -0.3, Kurtosis = 1.49, MValue = 2

-------------------- Histogram --------------------

[0.930 ns ; 0.935 ns) | @@@@@@@@@@@@@@

---------------------------------------------------



Elimated.RunNotImported_ColdPath: DefaultJob

Runtime = .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2; GC = Concurrent Workstation

Mean = 0.621 ns, StdErr = 0.000 ns (0.05%), N = 13, StdDev = 0.001 ns

Min = 0.620 ns, Q1 = 0.621 ns, Median = 0.621 ns, Q3 = 0.622 ns, Max = 0.624 ns

IQR = 0.001 ns, LowerFence = 0.618 ns, UpperFence = 0.624 ns

ConfidenceInterval = [0.620 ns; 0.623 ns] (CI 99.9%), Margin = 0.001 ns (0.23% of Mean)

Skewness = 0.98, Kurtosis = 3, MValue = 2

-------------------- Histogram --------------------

[0.619 ns ; 0.625 ns) | @@@@@@@@@@@@@

---------------------------------------------------



// * Summary *



BenchmarkDotNet v0.14.0, Ubuntu 24.04.3 LTS (Noble Numbat)

AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores

.NET SDK 9.0.305

  [Host]     : .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2

  DefaultJob : .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2





| Method                  | Mean      | Error     | StdDev    |

|------------------------ |----------:|----------:|----------:|

| _Padding                | 0.0000 ns | 0.0000 ns | 0.0000 ns |

| RunNotImported          | 0.6217 ns | 0.0009 ns | 0.0007 ns |

| RunFailed               | 0.6215 ns | 0.0009 ns | 0.0008 ns |

| RunOk                   | 0.6214 ns | 0.0012 ns | 0.0009 ns |

| RunLateOk               | 0.9330 ns | 0.0014 ns | 0.0012 ns |

| RunNotImported_ColdPath | 0.6214 ns | 0.0014 ns | 0.0012 ns |



// * Warnings *

ZeroMeasurement

  Elimated._Padding: Default -> The method duration is indistinguishable from the empty method duration



// * Hints *

Outliers

  Elimated._Padding: Default                -> 1 outlier  was  removed (1.63 ns)

  Elimated.RunNotImported: Default          -> 3 outliers were removed (2.26 ns..2.26 ns)

  Elimated.RunFailed: Default               -> 2 outliers were removed (2.26 ns, 2.27 ns)

  Elimated.RunLateOk: Default               -> 1 outlier  was  removed (2.58 ns)

  Elimated.RunNotImported_ColdPath: Default -> 2 outliers were removed (2.26 ns, 2.26 ns)



// * Legends *

  Mean   : Arithmetic mean of all measurements

  Error  : Half of 99.9% confidence interval

  StdDev : Standard deviation of all measurements

  1 ns   : 1 Nanosecond (0.000000001 sec)



// ***** BenchmarkRunner: End *****

Run time: 00:02:56 (176.47 sec), executed benchmarks: 6



Global total time: 00:03:02 (182.95 sec), executed benchmarks: 6

// * Artifacts cleanup *

Artifacts cleanup is finished

