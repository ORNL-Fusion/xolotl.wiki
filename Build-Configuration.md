This page provides instructions on how to build Xolotl and its dependencies. All the commands were written for a bash shell, if you are using another type of shell you will have to modify the commands accordingly. 

CMake is required to build Xolotl, although instructions for it are not included below. We recommend that you download CMake using the package manager on your system. On Red Hat-based systems, this is as simple as running `yum install cmake` or `dnf install cmake` as root. 
CMake version higher than 3.13 is required.

Xolotl also requires (partial) C++17 support, which is available since GCC 9.0 (if you prefer to use other compilers, Xolotl has been tested with Clang, and Intel compilers, check also [Kokkos](https://github.com/kokkos/kokkos/wiki/Compiling#41-general-information) page), as well as a MPI compiler ([MPICH](https://www.mpich.org/), [Open MPI](https://www.open-mpi.org/), etc.).

* [Building Xolotl](#building-xolotl)
* [Building Xolotl's Dependencies](#building-xolotls-dependencies)
    * [Boost](#boost)
    * [Kokkos](#Kokkos)
    * [plsm](#plsm)
    * [PETSc](#petsc)
    * [HDF5](#hdf5)
    * [Performance Libraries](#performance-libraries)
        * [PAPI](#papi)

    * [Visualization Libraries](#visualization-libraries)
        * [VTK-m](#vtk-m)

* [Running Xolotl](#running-xolotl)

You should replace any reference to `$HOME` to the appropriate prefix for your system. All of the packages are also installed to /opt by preference, but you may adjust that prefix as you see fit too.

Building Xolotl
=====

First things first, let's clone the git repository with:

```
git clone https://github.com/ORNL-Fusion/xolotl $HOME/xolotl-source
```

Now, assuming you have all of the dependencies for Xolotl built and a good C++17 compiler, Xolotl itself is quite easy to build. If you do not have all of the dependencies, check out the next section.

Create a directory in which you want to build Xolotl (for instance `$HOME/xolotl-build`) and change into it. It can be any directory except for the source directory (which is `$HOME/xolotl-source/`). From inside the build directory run the following commands:

```
cmake -DCMAKE_BUILD_TYPE=Release -DKokkos_DIR=/opt/kokkos-install -DPETSC_DIR=/opt/petsc-install -DCMAKE_INSTALL_PREFIX=$HOME/xolotl-build/install $HOME/xolotl-source/
make
```

You can also run make in parallel (make -jN, where N is the number of processes) to build Xolotl faster. This is recommended if you have a big machine.

**NOTE:** If CMake fails to find HDF5, either define the `HDF5_ROOT` environment variable or add the path to your HDF5 installation directory in the CMake command:

```
cmake -DCMAKE_BUILD_TYPE=Release -DKokkos_DIR=/opt/kokkos-install -DHDF5_ROOT=/opt/hdf5 -DPETSC_DIR=/opt/petsc-install  -DCMAKE_INSTALL_PREFIX=$HOME/xolotl-build/install $HOME/xolotl-source/
```

**NOTE (bis):** If CMake fails to find BOOST, either define the `BOOST_ROOT` environement variable or add the path to your Boost installation folder in the CMake command:

```
cmake -DCMAKE_BUILD_TYPE=Release -DKokkos_DIR=/opt/kokkos-install -DBOOST_ROOT=/opt/boost -DPETSC_DIR=/opt/petsc-install -DCMAKE_INSTALL_PREFIX=$HOME/xolotl-build/install $HOME/xolotl-source/
```

**NOTE (ter):** If you want to use the CUDA back-end from Kokkos the CXX compiler should point to the nvcc_wrapper:
```
cmake -DCMAKE_BUILD_TYPE=Release -DKokkos_DIR=/opt/kokkos-install -DCMAKE_CXX_COMPILER=/opt/kokkos-install/bin/nvcc_wrapper -DPETSC_DIR=/opt/petsc-install -DCMAKE_INSTALL_PREFIX=$HOME/xolotl-build/install $HOME/xolotl-source/
```

**NOTE (4):** If you get an error while linking some of the tests referring to `vtable` (which can happen with a macOS) try using the `-DXolotl_INCLUDE_RN_TPP_FILES=ON​` option:
```
cmake -DCMAKE_BUILD_TYPE=Release -DKokkos_DIR=/opt/kokkos-install -DPETSC_DIR=/opt/petsc-install -DXolotl_INCLUDE_RN_TPP_FILES=ON​-DCMAKE_INSTALL_PREFIX=$HOME/xolotl-build/install $HOME/xolotl-source/
```

Building Xolotl's Dependencies
=====

The following codes must be built and configured as described below in order for Xolotl to compile.

Boost
-----

Xolotl uses [Boost](http://www.boost.org). You can get Boost from your package manager or build it from scratch by downloading the latest. Use the following commands in the Boost directory:

```
./bootstrap.sh --show-libraries 
./b2 install --prefix=/opt/boost --with-test --with-filesystem --with-program_options --with-log
```

This will only install the parts of Boost required for Xolotl.

If Boost is installed to a non-standard prefix such as the above, you can point CMake to it by using the `-DBOOST_ROOT` option.

You can run Xolotl tests with:
```
make test
```

If you want to only run a specific one, run the corresponding executable that is created in your build folder. For instance (from your build directory):
```
./test/core/PSINetworkTester
```

Kokkos
-----

[Kokkos](https://github.com/kokkos/kokkos/wiki) is a C++ programming model for performance portability. Here is how to obtain it (use a version higher than 3.2):
```
git clone https://github.com/kokkos/kokkos kokkos
cd kokkos
mkdir build
```

For the serial back-end:
```
cmake -DCMAKE_INSTALL_PREFIX=/opt/kokkos-install -DKokkos_ENABLE_SERIAL=ON -DBUILD_TESTING=OFF -DBUILD_SHARED_LIBS=ON -DKokkos_ENABLE_TESTS=OFF -DCMAKE_CXX_STANDARD=17 ..
```

For openMP back-end:
```
cmake -DCMAKE_INSTALL_PREFIX=/opt/kokkos-install -DKokkos_ENABLE_OPENMP=ON -DBUILD_TESTING=OFF -DBUILD_SHARED_LIBS=ON -DKokkos_ENABLE_TESTS=OFF -DCMAKE_CXX_STANDARD=17 ..
```

If CUDA is available on your machine:
```
cmake -DCMAKE_CXX_COMPILER=/opt/kokkos/bin/nvcc_wrapper -DCMAKE_INSTALL_PREFIX=/opt/kokkos-install -DKokkos_ENABLE_CUDA=ON -DKokkos_ENABLE_CUDA_LAMBDA=ON -DBUILD_TESTING=OFF -DBUILD_SHARED_LIBS=ON -DKokkos_ENABLE_TESTS=OFF -DCMAKE_CXX_STANDARD=17 ..
```

For any back-end the next step is:
```
make install
```

plsm
-----

[plsm](https://github.com/ORNL-Fusion/plsm) is a generic library for spatial subdivision within an N-dimensional lattice. The reaction network in Xolotl is built on top of this library. By default (nothing to be done) Xolotl builds this dependency automatically, using a known working release. For developpers wanting to use the latest develop version, `-DXolotl_USE_PLSM_DEVELOP=ON` can be added to the Xolotl CMake line.

PETSc
-----

[PETSc](http://www.mcs.anl.gov/petsc/) is used to solve the ADR equations in Xolotl. We build PETSc without debugging enabled. You can download it (for instance in /opt/) using git with the following command (a version higher than 3.14 is needed):
```
git clone https://gitlab.com/petsc/petsc.git petsc
```

Enter the `petsc` directory and build it using the following commands (hint: after the configure step, PETSc will print you what to execute):
```
./configure PETSC_DIR=$PWD --prefix=/opt/petsc-install --with-cc=mpicc --with-cxx=mpicxx --with-fc=mpif77 --with-debugging=no  --with-shared-libraries 
make PETSC_DIR=/opt/petsc PETSC_ARCH=arch-linux2-c-opt all 
make PETSC_DIR=/opt/petsc PETSC_ARCH=arch-linux2-c-opt install 
make PETSC_DIR=/opt/petsc-install test 
make PETSC_DIR=/opt/petsc-install PETSC_ARCH=arch-linux2-c-opt streams NPMAX=<number of MPI processes you intend to use\>
```

If you don't have Fortran compilers, you can use --with-fc=0 during the configure.

**Note:** If PETSc complains because it is not finding Blas/Lapack, you have different options: you can install Blas/Lapack yourself (with yum, dnf, or apt-get for instance; you can also download them from [netlib/blas](http://www.netlib.org/blas/) and [netlib/lapack](http://www.netlib.org/lapack/)) and configure PETSc again, or you can tell PETSc to download it with `--download-fblaslapack` (if Fortran compilers are availalble) or `--download-f2cblaslapack` (without Fortran compilers).

**Built in place for developers**

When PETSc versions are changing often, it is faster to build PETSc in place instead of installing it. To do so, simply remove the `--prefix` option from the `./configure` command line, and follow PETSc instructions as before:
```
make PETSC_DIR=/opt/petsc PETSC_ARCH=arch-linux2-c-opt all
```

To update PETSc, go to your PETSc directory, do:
```
git pull
```

to get the latest version, and rebuild it with:
```
make PETSC_DIR=/opt/petsc PETSC_ARCH=arch-linux2-c-opt all
```

If the `PETSC_DIR` provided to the Xolotl configuration is the PETSc source directory (rather than the installation prefix), then you must specify the `PETSC_ARCH` variable as well.

HDF5
-----

[HDF5](https://portal.hdfgroup.org/display/support/Downloads) is required for I/O in Xolotl and its dependencies. Use the following commands:
```
./configure --prefix=/opt/hdf5 --enable-parallel
make install
```

Performance Libraries
---------------------
The following are the libraries required IF AND ONLY IF you wish to monitor Xolotl's performance through them. Else Xolotl uses in situ tools.

PAPI
----

[PAPI](http://icl.cs.utk.edu/papi/index.html), Performance Application Programming Interface, provides access to hardware counter information. In Xolotl, this library is used via GPTL to access hardware performance counters.

**FIRST:**  Please refer to the INSTALL.txt file in the root directory to find the installation instructions for your specific operating system. 

The general installation instructions are as follows (configure and make files are in the src directory):
```
./configure
make
make test 
make fulltest (optional step to run all tests)
make install-all
```

You can set the `PAPI_PREFIX` variable to point to the root installation of the PAPI library and include files.

Visualization Library
---------------------
VTK-m is needed in order to plot Xolotl's output.
 
VTK-m
-----

VTK-m is a toolkit of scientific visualization algorithms for emerging processor architectures. VTK-m supports the fine-grained concurrency for data analysis and visualization algorithms required to drive extreme scale computing by providing abstract models for data and execution that can be applied to a variety of algorithms across many different processor architectures. Here is how to get and install it:
```
mkdir vtkm
cd vtkm
git clone https://gitlab.kitware.com/vtk/vtk-m.git
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/VTKM -DCMAKE_CXX_FLAGS="-fPIC" -DBUILD_SHARED_LIBS=OFF ../vtk-m
make -j 4 install
```
 
Once installed, all that is needed to enable the compilation of the visualization routines in Xolotl is to add the following flag to your cmake (using the absolute path):
`-DVTKM_DIR=/opt/VTKM`

Running Xolotl
=====

You should now be able to run Xolotl. Check out our page on [Running Xolotl](https://github.com/ORNL-Fusion/xolotl/wiki/Running-Xolotl).
