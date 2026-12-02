# Day 1 benchmarks

[link to problem](https://adventofcode.com/2026/day/1)

The following benchmarks are auto-generated via
[hyperfine](https://github.com/sharkdp/hyperfine) by a CI system running on
dedicated hardware. As per the hyperfine documentation, results may be
inaccurate for times < 5 ms. These benchmarks represent the total time to read,
parse, and solve the given inputs, and, as such, some variation is expected due
to IO and other factors.

[CI pipeline](http://ci.papercode.net:8080/teams/main/pipelines/aoc2026)

[Benchmark web UI](https://aoc.ancalagon.black)


## Participants (with solutions for day 1)

- [lanjian](https://github.com/lanjian/aoc-2026) (rust)
- [mattcl](https://github.com/mattcl/aoc2026) (rust)


## Benchmarks with officially generated inputs

| Participant | Input | Mean [µs] | Min [µs] | Max [µs] | Relative |
|:---|:---|---:|---:|---:|---:|
| mattcl | input-mattcl | 402.8 ± 159.7 | 0.0 | 981.5 | 1.00 |
| mattcl | input-lanjian | 407.8 ± 156.3 | 0.0 | 976.4 | 1.01 ± 0.56 |
| lanjian | input-mattcl | 489.9 ± 188.1 | 0.0 | 1118.9 | 1.22 ± 0.67 |
| lanjian | input-lanjian | 508.3 ± 155.6 | 0.0 | 936.9 | 1.26 ± 0.63 |


## Inputs -> Solutions

| Input | Part One | Part Two |
|:---|:---|:---|
|input-lanjian|<pre>57062816</pre>|<pre>163021374</pre>|
|input-mattcl|<pre>392977760</pre>|<pre>93999312</pre>|