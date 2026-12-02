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
| mattcl | input-mattcl | 424.6 ± 175.9 | 0.0 | 1128.1 | 1.00 |
| mattcl | input-lanjian | 431.0 ± 190.0 | 0.0 | 1034.7 | 1.02 ± 0.61 |
| lanjian | input-lanjian | 509.9 ± 190.2 | 0.0 | 984.1 | 1.20 ± 0.67 |
| lanjian | input-mattcl | 518.9 ± 193.0 | 0.0 | 1048.6 | 1.22 ± 0.68 |


## Inputs -> Solutions

| Input | Part One | Part Two |
|:---|:---|:---|
|input-lanjian|<pre>57062816</pre>|<pre>163021374</pre>|
|input-mattcl|<pre>392977760</pre>|<pre>93999312</pre>|