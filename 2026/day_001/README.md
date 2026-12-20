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

- [kcen](https://github.com/kcen/aoc2026) (odin)
- [lanjian](https://github.com/lanjian/aoc-2026) (rust)
- [mattcl](https://github.com/mattcl/aoc2026) (rust)


## Benchmarks with officially generated inputs

| Participant | Input | Mean [µs] | Min [µs] | Max [µs] | Relative |
|:---|:---|---:|---:|---:|---:|
| kcen | input-lanjian | 433.4 ± 186.8 | 0.0 | 984.5 | 1.00 |
| kcen | input-mattcl | 433.8 ± 191.5 | 0.0 | 1017.1 | 1.00 ± 0.62 |
| kcen | input-kcen | 451.1 ± 160.7 | 0.0 | 1078.0 | 1.04 ± 0.58 |
| mattcl | input-kcen | 494.1 ± 197.2 | 0.0 | 1053.9 | 1.14 ± 0.67 |
| mattcl | input-lanjian | 497.6 ± 160.9 | 0.0 | 999.7 | 1.15 ± 0.62 |
| mattcl | input-mattcl | 508.1 ± 152.0 | 0.0 | 1006.8 | 1.17 ± 0.61 |
| lanjian | input-lanjian | 552.1 ± 179.9 | 0.0 | 984.1 | 1.27 ± 0.69 |
| lanjian | input-kcen | 552.5 ± 151.5 | 85.1 | 1199.2 | 1.27 ± 0.65 |
| lanjian | input-mattcl | 571.9 ± 151.4 | 14.5 | 1408.6 | 1.32 ± 0.67 |


## Inputs -> Solutions

| Input | Part One | Part Two |
|:---|:---|:---|
|input-kcen|<pre>43206436</pre>|<pre>69086280</pre>|
|input-lanjian|<pre>57062816</pre>|<pre>163021374</pre>|
|input-mattcl|<pre>392977760</pre>|<pre>93999312</pre>|