The [benchmark](https://github.com/ORNL-Fusion/xolotl/wiki/Benchmark-Problems) cases are meant to be run on 1, 4, and 32 MPI tasks.

Here is the time they take to run on different systems and with different Kokkos backends.

Iguazu
------

CPU: Intel(R) Xeon(R) CPU E5-4640 v4 @ 2.10GHz, 4 sockets, 12 cores per sockets, 2 threads per core.\
**1 MPI task (Serial):**\
benchmark_NE_1: 4.95291s\
benchmark_NE_2: 1.63282s\
benchmark_NE_3: 62.3336s\
benchmark_NE_5: 3.1134s\
benchmark_PSI_1: 439.509s\
benchmark_PSI_2: 944.674s\
benchmark_PSI_8: 10.5877s\
benchmark_PSI_9: 16.2795s\
benchmark_PSI_10: 159.21s\
**4 MPI tasks (Serial):**\
benchmark_NE_3: 19.1416s\
benchmark_PSI_1: 283.659s\
benchmark_PSI_7: 233.093s\
benchmark_PSI_8: 3.4179s\
benchmark_PSI_9: 5.23894s\
benchmark_PSI_10: 48.3755s\
**32 MPI tasks (Serial):**\
benchmark_NE_3: 4.28244s\
benchmark_NE_4: 136.635s\
benchmark_PSI_1: 43.3344s\
benchmark_PSI_3: 176.356s\
benchmark_PSI_4: 14.5344s\
benchmark_PSI_5: 1460.94s\
benchmark_PSI_6: 922.155s