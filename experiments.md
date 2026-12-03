# Threaded Merge Sort Experiments


## Host 1: Windows desktop (WSL2)

- CPU: 12th Gen Intel(R) Core(TM) i5-12600KF (hybrid: 6 performance cores with hyperthreading + 4 efficiency cores)
- Cores: 10 physical cores, 16 logical CPUs (`nproc` reports 16)
- Cache size (if known): 20 MiB L3
- RAM: 16 GB total (2 x 8 GB sticks; 7.7 GiB available to WSL2)
- Storage (if known): 1007 GB WSL virtual disk (953 GB free)
- OS: Ubuntu 26.04.1 LTS running in WSL2 on Windows

### Input data

100,000,000 random integers between 1 and 100,000,000, generated with
`./numbers 1 100000000 > input-100000000.txt`. The same file was used for
every run. Single-threaded `msort` took about 13.0 seconds to sort it:

1. 13.117916 seconds
2. 13.310029 seconds
3. 12.948215 seconds
4. 12.644188 seconds

Processes running before the experiments (`ps aux | wc -l`): 28

### Experiments

#### 1 Thread

Command used to run experiment: `MSORT_THREADS=1 ./tmsort input-100000000.txt > /dev/null`

Sorting portion timings:

1. 12.464455 seconds
2. 12.745134 seconds
3. 12.445851 seconds
4. 12.576844 seconds

#### 2 Threads

Command used to run experiment: `MSORT_THREADS=2 ./tmsort input-100000000.txt > /dev/null`

Sorting portion timings:

1. 8.189062 seconds
2. 8.249442 seconds
3. 8.269732 seconds
4. 8.160269 seconds

#### 4 Threads

Command used to run experiment: `MSORT_THREADS=4 ./tmsort input-100000000.txt > /dev/null`

Sorting portion timings:

1. 4.660446 seconds
2. 4.852587 seconds
3. 4.693587 seconds
4. 4.704544 seconds

#### 8 Threads

Command used to run experiment: `MSORT_THREADS=8 ./tmsort input-100000000.txt > /dev/null`

Sorting portion timings:

1. 3.429495 seconds
2. 3.358069 seconds
3. 3.220016 seconds
4. 3.230300 seconds

#### 16 Threads (number of logical CPUs)

Command used to run experiment: `MSORT_THREADS=16 ./tmsort input-100000000.txt > /dev/null`

Sorting portion timings:

1. 2.566316 seconds
2. 2.538242 seconds
3. 2.587639 seconds
4. 2.495422 seconds

#### 32 Threads (double the logical CPUs)

Command used to run experiment: `MSORT_THREADS=32 ./tmsort input-100000000.txt > /dev/null`

Sorting portion timings:

1. 2.578143 seconds
2. 2.428799 seconds
3. 3.070567 seconds
4. 2.631316 seconds

#### 64 Threads (four times the logical CPUs)

Command used to run experiment: `MSORT_THREADS=64 ./tmsort input-100000000.txt > /dev/null`

Sorting portion timings:

1. 2.578078 seconds
2. 2.507311 seconds
3. 2.454155 seconds
4. 2.632381 seconds

#### Summary (averages of 4 runs)

| Threads | Avg sort time | Speedup vs 1 thread |
|---------|---------------|---------------------|
| 1       | 12.56 s       | 1.0x                |
| 2       | 8.22 s        | 1.5x                |
| 4       | 4.73 s        | 2.7x                |
| 8       | 3.31 s        | 3.8x                |
| 16      | 2.55 s        | 4.9x                |
| 32      | 2.68 s        | 4.7x                |
| 64      | 2.54 s        | 4.9x                |

## Host 2: Khoury Login (login-students.khoury.northeastern.edu)

- CPU: Intel(R) Xeon(R) Silver 4214R @ 2.40GHz (12 cores with hyperthreading)
- Cores: 12 physical cores, 24 logical CPUs (`nproc` reports 24)
- Cache size (if known): 16.5 MiB L3 (16896K)
- RAM: 156 GiB
- Storage (if known): 3.0 TB shared NFS home directory volume (663 GB free)
- OS: Rocky Linux 8.10 (Green Obsidian)

### Input data

100,000,000 random integers between 1 and 100,000,000, generated on the
server with `./numbers 1 100000000 > input-100000000.txt`. The same file was
used for every run. Single-threaded `msort` took about 24.8 seconds to sort it:

1. 25.003754 seconds
2. 24.782065 seconds
3. 24.465155 seconds
4. 24.777556 seconds

Processes running before the experiments (`ps aux | wc -l`): 1061. This is a
shared server with many other users logged in, so timings include some
interference from their work.

### Experiments

#### 1 Thread

Command used to run experiment: `MSORT_THREADS=1 ./tmsort input-100000000.txt > /dev/null`

Sorting portion timings:

1. 26.022682 seconds
2. 26.581898 seconds
3. 26.866987 seconds
4. 26.573465 seconds

#### 2 Threads

Command used to run experiment: `MSORT_THREADS=2 ./tmsort input-100000000.txt > /dev/null`

Sorting portion timings:

1. 13.951445 seconds
2. 14.057579 seconds
3. 13.764054 seconds
4. 13.623681 seconds

#### 4 Threads

Command used to run experiment: `MSORT_THREADS=4 ./tmsort input-100000000.txt > /dev/null`

Sorting portion timings:

1. 7.905008 seconds
2. 8.042002 seconds
3. 7.869171 seconds
4. 7.884431 seconds

#### 24 Threads (number of logical CPUs)

Command used to run experiment: `MSORT_THREADS=24 ./tmsort input-100000000.txt > /dev/null`

Sorting portion timings:

1. 3.745077 seconds
2. 3.614722 seconds
3. 3.829819 seconds
4. 3.842938 seconds

#### 48 Threads (double the logical CPUs)

Command used to run experiment: `MSORT_THREADS=48 ./tmsort input-100000000.txt > /dev/null`

Sorting portion timings:

1. 3.389157 seconds
2. 3.356877 seconds
3. 3.425168 seconds
4. 3.548005 seconds

#### 96 Threads (four times the logical CPUs)

Command used to run experiment: `MSORT_THREADS=96 ./tmsort input-100000000.txt > /dev/null`

Sorting portion timings:

1. 3.346982 seconds
2. 3.280250 seconds
3. 3.248962 seconds
4. 3.282452 seconds

#### Summary (averages of 4 runs)

| Threads | Avg sort time | Speedup vs 1 thread |
|---------|---------------|---------------------|
| 1       | 26.51 s       | 1.0x                |
| 2       | 13.85 s       | 1.9x                |
| 4       | 7.93 s        | 3.3x                |
| 24      | 3.76 s        | 7.1x                |
| 48      | 3.43 s        | 7.7x                |
| 96      | 3.29 s        | 8.1x                |


## Observations and Conclusions

On both hosts, sorting time drops quickly as threads are added and then levels
off once the thread count reaches the number of logical CPUs.

- **Host 1 (16 logical CPUs):** the time falls from 12.56 s to 2.55 s at 16
  threads (4.9x). At 32 and 64 threads it stays the same, within run-to-run
  noise, so adding threads past 16 gives no improvement.
- **Host 2 (24 logical CPUs):** the time falls from 26.51 s to 3.76 s at 24
  threads (7.1x). Going to 48 and 96 threads still helps a little (8.1x at 96),
  but only about 12% more for four times the threads, compared to the large
  gains below 24.

So the point where adding threads stops paying off matches the number of
logical CPUs on each machine. Past that point, extra threads have no free core
to run on, so they just take turns, and creating and scheduling them adds
overhead. The small extra gain on Host 2 is most likely because it is a shared
server with over 1,000 processes: the scheduler shares CPU time roughly per
thread, so a program with more threads gets a bigger share of the machine
while other users' work is competing with it.

Neither host gets close to a speedup equal to its core count, for several
reasons:

- **Hyperthreading.** Both machines report twice as many logical CPUs as they
  have physical cores on at least part of the chip. Two hyperthreads share one
  physical core, so they are worth much less than two real cores. Host 2's 7.1x
  on 12 physical cores, and Host 1's 4.9x on 10, are reasonable in that light.
- **Sequential merges.** The final merge combines all 100,000,000 elements on
  a single thread, and the merges near the top of the recursion use only a few
  threads. This part of the work cannot be split up, which limits the overall
  speedup (Amdahl's law).
- **Memory bandwidth.** Merge sort does little computation per element and
  mostly copies data, so many threads copying 800 MB arrays compete for the
  same memory bus. This is the likely reason Host 1 got only 1.5x with 2
  threads while Host 2 got 1.9x: a desktop typically has two memory channels,
  while a Xeon server CPU like Host 2's has six, so it can feed more threads at
  once.
- **Unequal cores on Host 1.** The i5-12600KF mixes 6 fast performance cores
  with 4 slower efficiency cores. Threads that land on efficiency cores finish
  their halves later, and the merge above them has to wait.

Host 1 is faster in absolute terms (2.55 s best vs 3.29 s) despite having fewer
cores, because its cores are much faster individually: its single-threaded sort
took 12.56 s, about half of Host 2's 26.51 s. Host 2 scales further thanks to
its extra cores and memory bandwidth, but starts from a slower per-core speed
and shares the machine with many other users.
