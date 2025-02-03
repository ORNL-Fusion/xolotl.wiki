This page provides instructions on how to build Xolotl and its dependencies. All
the commands were written for a bash shell, if you are using another type of
shell you will have to modify the commands accordingly. 

* [Prerequisites](#prerequisites)
* [Building Xolotl](#building-xolotl)
* [Quick-Start](#quick-start)
* [Building Dependencies](#building-dependencies)
  * [PETSc](#petsc)
  * [plsm](#plsm)
  * [Performance Libraries](#performance-libraries)
    * [PAPI](#papi)
  * [Visualization Library](#visualization-library)
    * [VTK-m](#vtk-m)
* [Running Xolotl](#running-xolotl)
* [PETSc Build Script](#petsc-build-script)

You should replace any reference to `$HOME` to the appropriate prefix for your
system. All of the packages are also installed to /opt by preference, but you
may adjust that prefix as you see fit too.

# Prerequisites
CMake is required to build Xolotl, although instructions for it are not included
below. We recommend that you download CMake using the package manager on your
system. On Red Hat-based systems, this is as simple as running `yum install
cmake` or `dnf install cmake` as root.  CMake version higher than 3.13 is
required.

Xolotl also requires C++17 support, which is available since GCC 9.0
(if you prefer to use other compilers, Xolotl has been tested with Clang, and
Intel compilers, check also
[Kokkos](https://github.com/kokkos/kokkos/wiki/Compiling#41-general-information)
page), as well as a MPI compiler ([MPICH](https://www.mpich.org/),
[Open MPI](https://www.open-mpi.org/), etc.).

# Building Xolotl

First things first, let's clone the git repository with:

```
git clone https://github.com/ORNL-Fusion/xolotl $HOME/xolotl-source
```

Now, assuming you have all of the dependencies for Xolotl built and a good C++17
compiler, Xolotl itself is quite easy to build. If you do not have all of the
dependencies, check out the next section.

Create a directory in which you want to build Xolotl (for instance
`$HOME/xolotl-build`) and change into it. It can be any directory except for the
source directory (which is `$HOME/xolotl-source/`). From inside the build
directory run the following commands:

```
cmake \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_PREFIX_PATH=/opt/petsc-install \
    $HOME/xolotl-source/
make
```

**NOTE:** If you get an error while linking some of the tests referring to
`vtable` (which can happen with a macOS) try using the
`-DXolotl_INCLUDE_RN_TPP_FILES=ON` CMake option.

# Quick Start
Basic dependencies can be obtained from [Conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html):
```
conda create -n xolotl
conda activate xolotl
conda install cmake bzip2 openmpi openmpi-mpicc openmpi-mpicxx python
```
Then PETSc can take care of the remainder. As of Xolotl v3.1, it is recommended to let the 
Xolotl CMake configure step drive the dependency builds.
```
cd $HOME
git clone https://github.com/ORNL-Fusion/xolotl $HOME/xolotl-source
mkdir $HOME/xolotl-build
cd $HOME/xolotl-build
cmake \
    -DXolotl_BUILD_PETSC=ON \
    [-DXolotl_ENABLE_CUDA=ON | -DXolotl_ENABLE_OPENMP=ON] \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$HOME/xolotl-build/install \
    $HOME/xolotl-source/
make
make test
make install
```
Of course, you can still install all of the dependencies separately. Just note that Xolotl
requires PETSc to be configured with Kokkos and KokkosKernels. Either use or reference our
[PETSc Build Script](#petsc-build-script) as shown in this example:

```
cd /opt
git clone https://gitlab.com/petsc/petsc.git
cd $HOME
git clone https://github.com/ORNL-Fusion/xolotl xolotl-source
cd xolotl-source/scripts
chmod u+x build_petsc.sh
./build_petsc.sh --prefix=/opt/petsc-install --petsc-dir=/opt/petsc --get-boost --get-hdf5
```
And install Xolotl:
```
cd $HOME
mkdir xolotl-build
cd xolotl-build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=/opt/petsc-install ../xolotl-source/
make
```

# Building Dependencies

The following dependencies must be available in order for Xolotl to compile.

- PETSc (>3.22; built with Kokkos and KokkosKernels)
  - see [below](#petsc-build-script)
- Kokkos (>4.4)
- Boost
  - Program Options
  - Log
  - Test (if building tests)
- HDF5 (parallel)
- plsm (>2.0)
  - see [below](#plsm)

## PETSc

All of the dependencies above may be built together by PETSc's build system.
This is made even more convenient by the build script included with Xolotl.
You may of course build each of these dependencies separately. This may be
useful for developers, but for most use cases of Xolotl, the managed build
provided is appropriate (and easier).

[PETSc](http://www.mcs.anl.gov/petsc/) is used to solve the ADR equations in
Xolotl. PETSc's repository is located at https://gitlab.com/petsc/petsc.git.

**NOTE:** If PETSc complains because it is not finding Blas/Lapack, you have
different options: you can install Blas/Lapack yourself (with yum, dnf, or
apt-get for instance; you can also download them from
[netlib/blas](http://www.netlib.org/blas/) and
[netlib/lapack](http://www.netlib.org/lapack/)) and configure PETSc again, or
you can tell PETSc to download it with `--download-fblaslapack` (if Fortran
compilers are availalble) or `--download-f2cblaslapack` (without Fortran
compilers).

**Built in place for developers**

When PETSc versions are changing often, it is faster to build PETSc in place
instead of installing it. To do so, simply remove the `--prefix` option from the
`./configure` command (or specify `--no-install` with the
[build script](#petsc-build-script)). Then, after updating your PETSc
repository, build as usual with:

```
make PETSC_DIR=<petsc_src_dir> PETSC_ARCH=<label> all
```

**NOTE:** If the `PETSC_DIR` provided to the Xolotl configuration is the PETSc
source directory (rather than the installation prefix), then you must specify
the `PETSC_ARCH` variable as well (`--petsc-arch=...` in build script).

## plsm

[plsm](https://github.com/ORNL-Fusion/plsm) is a generic library for spatial
subdivision within an N-dimensional lattice. The reaction network in Xolotl is
built on top of this library. By default (nothing to be done) Xolotl builds this
dependency automatically, using a known working release. For developpers wanting
to use the latest develop version, `-DXolotl_USE_PLSM_DEVELOP=ON` can be added
to the Xolotl CMake command. You may also install plsm separately and provide
the install prefix with either `CMAKE_PREFIX_PATH` or `plsm_DIR`.

# Performance Libraries

The following are the libraries required IF AND ONLY IF you wish to monitor
Xolotl's performance through them. Else Xolotl uses in situ tools.

## PAPI

[PAPI](http://icl.cs.utk.edu/papi/index.html), Performance Application
Programming Interface, provides access to hardware counter information. In
Xolotl, this library is used via GPTL to access hardware performance counters.

**FIRST:**  Please refer to the INSTALL.txt file in the root directory to find
the installation instructions for your specific operating system. 

The general installation instructions are as follows (configure and make files
are in the src directory): ``` ./configure make make test make fulltest
(optional step to run all tests) make install-all ```

You can set the `PAPI_PREFIX` variable to point to the root installation of the
PAPI library and include files.

# Visualization Library

VTK-m is needed in order to plot Xolotl's output.
 
## VTK-m

VTK-m is a toolkit of scientific visualization algorithms for emerging processor
architectures. VTK-m supports the fine-grained concurrency for data analysis and
visualization algorithms required to drive extreme scale computing by providing
abstract models for data and execution that can be applied to a variety of
algorithms across many different processor architectures. Here is how to get and
install it:

```
mkdir vtkm
cd vtkm
git clone https://gitlab.kitware.com/vtk/vtk-m.git
mkdir build
cd build
cmake \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=/opt/VTKM \
    -DCMAKE_CXX_FLAGS="-fPIC" \
    -DBUILD_SHARED_LIBS=OFF \
    ../vtk-m
make -j 4 install
```
 
Once installed, all that is needed to enable the compilation of the
visualization routines in Xolotl is to add the following flag to your cmake
(using the absolute path): `-DVTKM_DIR=/opt/VTKM`

# Running Xolotl

You should now be able to run Xolotl. Check out our page on [Running
Xolotl](https://github.com/ORNL-Fusion/xolotl/wiki/Running-Xolotl).

# PETSc Build Script

The bash script `scripts/build_petsc.sh` is intended as a convenience for
building dependencies in the most common configurations used by Xolotl
developers. It is not designed to be exhaustive or robust or with a broad range
of users in mind.

Use the `--dry-run` flag to print the commands that would be executed.

It assumes you have already cloned the PETSc repository.

## Script Steps

There are five steps in this process:

### 1. Clean

By default, this step will execute the commands
```
git clean -xdf
git reset --hard
```
To skip these actions, provide the flag `--skip-cleanup`.

### 2. Pull

Perform a `git pull` unless the flag `--skip-pull` is used.

### 3. Configure

This is the most variable step. It runs the `configure` script provided in the
PETSc repository. By default it will clone, build, and install Kokkos and Kokkos
Kernels under the prefix. You can also have this step download and build
f2cblaslapack, boost, and hdf5 using command-line options.

By default, the `PETSC_DIR=...` and `PETSC_ARCH=...` options to the petsc
`configure` command are not used. If you expect to build multiple configurations
of petsc, use the command-line options `--petsc-dir=...` and `--petsc-arch=...`.

Xolotl requires the Kokkos-based implementations of petsc's Vec and Mat. By
default this script will build the serial-only version of Kokkos (and Kokkos
Kernels) for this. Options are available to specify the CUDA backend
(`--cuda`) or OpenMP (`--openmp`, CPU multi-threading, not "target").

### 4. Build

Run `make` to build PETSc library.

### 5. Install

Install PETSc artifacts under prefix (defaults to `$HOME/.local`).

## Command-line Options

* `--dry-run` \
    Print commands that would be run without executing them.

* `--skip-cleanup` \
    Do NOT run `clean` and `reset` on the local petsc repository.

* `--skip-pull` \
    Do NOT run `pull` on the local petsc repository.

* `--prefix=<...>` \
    Specify the installation prefix for petsc and all dependencies built by the
    petsc configure script. Default is `$HOME/.local`.

* `--no-install` \
    Do NOT install petsc. Only build.

* `--petsc-dir=<...>` \
    The location of the petsc repository. Default is `$PWD`. If used, 
    the argument `PETSC_DIR=...` will used in the `configure` command.

* `--petsc-arch=<...>` \
    Label for petsc build configuration subdirectory. Not used by default.If
    used, the argument `PETSC_ARCH=...` will be used in the `configure` command.
    This is useful if wanting to build multiple configurations of petsc
    side-by-side.

* `--make-np=<#>` \
    Specify number of jobs to be used in Build step. By default, petsc will
    generally use one less than the number of threads available on the machine.
    So this is useful mostly to limit the resources consumed here.

* `--debug|--dbg` \
    Build with debug symbols. This also disables optimization flags being passed
    to the compiler.

* `--cuda` \
    Use CUDA backend for Kokkos and Kokkos Kernels and build CUDA components of
    petsc.

* `--openmp` \
    Use the OpenMP (CPU multi-threading) backend for Kokkos and Kokkos Kernels.

* `--get-lapack` \
    Enable the flag `--download-f2cblaslapack` for petsc configure command.
    Installs under prefix.

* `--get-boost` \
    Enable the flag `--download-boost` for petsc configure command.
    Installs under prefix.

* `--get-hdf5` \
    Enable the flag `--download-hdf5` for petsc configure command.
    Installs under prefix.
