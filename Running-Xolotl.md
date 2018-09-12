It is very easy to run Xolotl. After building Xolotl (see [Build Configuration](https://github.com/ORNL-Fusion/xolotl/wiki/Build-Configuration)) and running the Preprocessor (see [Preprocessor](https://github.com/ORNL-Fusion/xolotl/wiki/preprocessor)) to generate a parameter file or using one of the benchmark ones (see [Benchmark Problems](https://github.com/ORNL-Fusion/xolotl/wiki/Benchmark-Problems)), all you have to do to run it is something like the following from the build directory:

Running in serial:

>./xolotl <input_parameter_file> 

Running in parallel:

>mpiexec -n 4 ./xolotl <input_parameter_file> 

This will work from any other directory if Xolotl is on your path. 
