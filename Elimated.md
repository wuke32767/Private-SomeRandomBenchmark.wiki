[626c39f5419198b3340c1522049c365b26f6a4b7](https://github.com/wuke32767/Private-SomeRandomBenchmark/blob/626c39f5419198b3340c1522049c365b26f6a4b7/SomeRandomBenchmark/Elimated.cs#L11)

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
| RunNotImported | 0.7169 ns | 0.0467 ns | 0.1147 ns | 0.6447 ns |
| RunFailed      | 0.6220 ns | 0.0015 ns | 0.0012 ns | 0.6222 ns |
| RunOk          | 0.6215 ns | 0.0012 ns | 0.0010 ns | 0.6213 ns |


// * Detailed results *

Elimated.RunNotImported: DefaultJob

Runtime = .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2; GC = Concurrent Workstation

Mean = 0.717 ns, StdErr = 0.014 ns (1.90%), N = 71, StdDev = 0.115 ns

Min = 0.620 ns, Q1 = 0.622 ns, Median = 0.645 ns, Q3 = 0.824 ns, Max = 0.937 ns

IQR = 0.202 ns, LowerFence = 0.319 ns, UpperFence = 1.126 ns

ConfidenceInterval = [0.670 ns; 0.764 ns] (CI 99.9%), Margin = 0.047 ns (6.52% of Mean)

Skewness = 0.74, Kurtosis = 1.9, MValue = 2.24

-------------------- Histogram --------------------

[0.617 ns ; 0.689 ns) | @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

[0.689 ns ; 0.771 ns) | @@@@@@@

[0.771 ns ; 0.866 ns) | @@@@@@@@@@

[0.866 ns ; 0.939 ns) | @@@@@@@@@@@@

---------------------------------------------------



Elimated.RunFailed: DefaultJob

Runtime = .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2; GC = Concurrent Workstation

Mean = 0.622 ns, StdErr = 0.000 ns (0.05%), N = 13, StdDev = 0.001 ns

Min = 0.620 ns, Q1 = 0.621 ns, Median = 0.622 ns, Q3 = 0.623 ns, Max = 0.624 ns

IQR = 0.001 ns, LowerFence = 0.619 ns, UpperFence = 0.625 ns

ConfidenceInterval = [0.621 ns; 0.623 ns] (CI 99.9%), Margin = 0.001 ns (0.24% of Mean)

Skewness = 0.07, Kurtosis = 2.4, MValue = 2

-------------------- Histogram --------------------

[0.619 ns ; 0.625 ns) | @@@@@@@@@@@@@

---------------------------------------------------



Elimated.RunOk: DefaultJob

Runtime = .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2; GC = Concurrent Workstation

Mean = 0.621 ns, StdErr = 0.000 ns (0.04%), N = 13, StdDev = 0.001 ns

Min = 0.620 ns, Q1 = 0.621 ns, Median = 0.621 ns, Q3 = 0.622 ns, Max = 0.624 ns

IQR = 0.001 ns, LowerFence = 0.620 ns, UpperFence = 0.623 ns

ConfidenceInterval = [0.620 ns; 0.623 ns] (CI 99.9%), Margin = 0.001 ns (0.19% of Mean)

Skewness = 1.17, Kurtosis = 3.2, MValue = 2

-------------------- Histogram --------------------

[0.620 ns ; 0.625 ns) | @@@@@@@@@@@@@

---------------------------------------------------



// * Summary *



BenchmarkDotNet v0.14.0, Ubuntu 24.04.3 LTS (Noble Numbat)

AMD EPYC 7763, 1 CPU, 4 logical and 2 physical cores

.NET SDK 9.0.305

  [Host]     : .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2

  DefaultJob : .NET 9.0.9 (9.0.925.41916), X64 RyuJIT AVX2





| Method         | Mean      | Error     | StdDev    | Median    |

|--------------- |----------:|----------:|----------:|----------:|

| RunNotImported | 0.7169 ns | 0.0467 ns | 0.1147 ns | 0.6447 ns |

| RunFailed      | 0.6220 ns | 0.0015 ns | 0.0012 ns | 0.6222 ns |

| RunOk          | 0.6215 ns | 0.0012 ns | 0.0010 ns | 0.6213 ns |



// * Hints *

Outliers

  Elimated.RunFailed: Default -> 2 outliers were removed (2.26 ns, 2.27 ns)

  Elimated.RunOk: Default     -> 2 outliers were removed (2.26 ns, 2.26 ns)



// * Legends *

  Mean   : Arithmetic mean of all measurements

  Error  : Half of 99.9% confidence interval

  StdDev : Standard deviation of all measurements

  Median : Value separating the higher half of all measurements (50th percentile)

  1 ns   : 1 Nanosecond (0.000000001 sec)



// ***** BenchmarkRunner: End *****

Run time: 00:01:58 (118.08 sec), executed benchmarks: 3



Global total time: 00:02:04 (124.5 sec), executed benchmarks: 3

// * Artifacts cleanup *

Artifacts cleanup is finished
