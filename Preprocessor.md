This page provides instructions on how to run the Preprocessor as well as a general description of the Preprocessor.


Run the Preprocessor
--------------------

The Preprocessor generates the parameter file (params.txt) and the HDF5 network file (networkInit.h5) that are needed to run Xolotl.  Thus to generate these files, the Preprocessor can be ran from your build directory with the command (supposing the source files are in /home/user/xolotl-psi-code/xolotl/ and the build directory is /home/user/xolotl-psi-code/build/):

>java -Djava.library.path=../xolotl/gov.ornl.xolotl.preprocessor/deps -cp .:../xolotl/gov.ornl.xolotl.preprocessor/deps/*:gov.ornl.xolotl.preprocessor/preprocessor/CMakeFiles/xolotlPreprocessor.dir/ gov.ornl.xolotl.preprocessor.Main

The params.txt and networkInit.h5 files should now appear in your build directory.

**Note on CMake:** If your CMake version is older (2.8.7 for instance), the class files will be written in a different directory. It is advised to either update your CMake or update the previous command line with the correct path (like "gov.ornl.xolotl.preprocessor/CMakeFiles/xolotlPreprocessor.dir/").


Arguments
---------

The Arguments class defines the parameters that will be written to the params.txt file.  For a complete descriptive list please pass the '-h' or '--help' flag when running the Preprocessor (NOTE: The parameters that are surrounded by brackets denote that they are optional parameters, those of which Xolotl does not need to run).

All of the parameters that are needed to run Xolotl have default values that are set in the Arguments class so that when running the Preprocessor no parameter specification is necessary.  Running the Preprocessor as is will produced a params.txt file with the following content,

>dimensions=1 \
process=reaction diff advec \
networkFile=networkInit.h5 \
boundary=1 0 \
vizHandler=dummy \
perfHandler=std \
material=W100 \
startTemp=1000 \
flux=4.0e7 \
petscArgs=-fieldsplit_0_pc_type sor -ts_max_snes_failures 200 -pc_fieldsplit_detect_coupling -ts_dt 1.0e-12 -ts_adapt_dt_max 1.0e-6 -ts_exact_final_time stepover -ts_monitor -pc_type fieldsplit -fieldsplit_1_pc_type redundant -ts_final_time 1.0 -ts_max_steps 100 

Note that if the GPTL and PAPI libraries aren't present Xolotl must be run with 'perfHandler=dummy' set in the params.txt file.  This can easily be changed by adding the option '--perfHandler dummy' when running the Preprocessor, i.e.

>java -Djava.library.path=../xolotl/gov.ornl.xolotl.preprocessor/deps -cp .:../xolotl/gov.ornl.xolotl.preprocessor/deps/*:preprocessor/CMakeFiles/xolotlPreprocessor.dir/ gov.ornl.xolotl.preprocessor.Main --perfHandler dummy

Please refer to [Performance] for more information regarding the performance infrastructure in Xolotl.


List of all the options
-----------------------

**--help, -h:** Prints the help message describing all the options. **NOTE:** An exception will be thrown when using this option.\
**--maxHeSize:** The maximum size of a helium cluster in the network that will be generated satisfying the condition 0 <= maxHeSize < 9, its default value is 8.\
**--maxVSize:** The maximum size of a vacancy cluster in the network that will be generated satisfying 0 <= maxVSize. It also rules the maximum number of V in a HeV cluster. Its default value is 29.\
**--maxISize:** The maximum size of an interstitial cluster in the network that will be generated satisfying the condition 0 <= maxISize . Its default value is 6.\
**--maxXeSize:** The maximum size of a xenon cluster in the network satisfying the condition 0 <= maxXeSize. Its default value is 0.\
**--phaseCut:** Flag to know if the [phase-cut method](http://scitation.aip.org/content/aip/journal/apl/102/1/10.1063/1.4773876) should be applied to the network, it consists in not writing the clusters that are not actually necessary for the physics in the network.\
**--dimensions:** The number of dimensions for the simulation. The default value is 1.\
**--nxGrid:** The number of grid points in the x direction. The default value is 20.\
**--nyGrid:** The number of grid points in the y direction. The default value is 0.\
**--nzGrid:** The number of grid points in the z direction. The default value is 0.\
**--xStepSize:** The value of the step size in the x direction in nm. Its default value is 1.0.\
**--yStepSize:** The value of the step size in the y direction in nm. Its default value is 0.0.\
**--zStepSize:** The value of the step size in the z direction in nm. Its default value is 0.0.\
**--startTemp:** The temperature (in Kelvin) will be the constant. Its default value is 1000. If a second value is given this value will be used for a temperature gradient.\
**--tempFile:** The temperature will follow a profile. This option must be followed by the name of the file in which the profile is described. This should not by used if --startTemp is used.\
**--perfHandler:** Which set of performance handlers to use {std, dummy, os, papi}. The default is std.\
**--vizHandler:** Which set of visualization handlers to use {std, dummy}. The default is dummy.\
**--petscArg:** The string of options needed by PETSc. The default value can be read above.\
**--networkFile:** The name of the HDF5 network file. Its default value is networkInit.h5.\
**--material:** The material for which the helium flux profile is defined. The available options are {W100, W110, W111,  W211, Fuel, TRIDYN}, where W is for tungsten and the numbers correspond to the surface orientation.\
**--flux:** The value of the incoming flux in #/nm2/s.\
**--fluxFile:** A time profile is given for the flux. This option must be followed by the name of the file in which the profile is described. This should not by used if --flux is used.\
**--initialV:** The initial concentration of vacancies in the material (in #/nm3).\
**--checkpoint:** Described in the following paragraph.\
**--process:** List of physical processes for the simulation (reaction, diff, advec, modifiedTM, movingSurface, bursting, attenuation). The default is "reaction diff advec".\
**--voidPortion:** The portion of the grid (in %) that won't be material at the start of the simulation. It is room for the surface to grow.\
**--regularGrid:** If the user wants to use a regular grid in the x direction or not.\
**--grain:** List of arguments for the grain boundaries. For instance Y 3.0 means that there will a GB in the Y direction at 3.0 nm.\
**--netParam:** The network and grid parameters will be written in the parameter file instead of creating the HDF5 file.\
**--sputter:** The sputtering yield (in atoms/ion) that will be used.\
**--heat:** The two temperatures needed t the surface and in the bulk to then solve the heat equation.

**Important Note: 3D:** when running in 3D PETSc requires each the total number of grid points in the y or z direction to be a multiple of twice the stencil length plus one, which gives three is our case. It will break if it is not the case.

**Important Note: boundary conditions:** the parameter file now uses a new option for the boundary conditions on the left and right side of the grid in the X direction ("boundary"). These values are set by the preprocessor automatically depending on which physics case is ran (both mirror for the NE case, free surface on the left side and mirror on the right side for the PSI case). The option can be modifed by editing the parameter file but are not all compatible with all the processes. Xolotl will let you know if you are trying to run something that will not work.


Create the network file
-----------------------

The preprocessor is also in charge of generating the network file needed to run Xolotl. It will create a HDF5 file with the right format. By default its name will be networkInit.h5, as seen previously, and can be changed using --networkFile filename when running the preprocessor.

The size of the generated network can be changed by adjusting --maxHeSize, --maxVSize, and --maxISize. V and HeV clusters will be generated up to the given V number.

The grid characteristics are saved in the HDF5 file header. It is important to use the step size and number of grid points options with the preprocessor to specify the geometry of the problem. PETSc options cannot be used anymore to specify the number of grid points.

Using the --checkpoint option, followed by the name of an existing HDF5 file, will have the preprocessor copy the header and the concentrations of this HDF5 file to the new one, and generate the network in the same way as previously. The main use of this option is to be able to extend a network offline from Xolotl: the user can first start Xolotl with a small network with the PETSc option -start_stop, generate a bigger network with the preprocessor while keeping the concentration information, and start Xolotl again on this bigger network where it had just stopped, etc.

Run the Preprocessor JUnit tests
--------------------------------

In order to run the JUnit tests, the variables JUNIT_JAR and HAMCREST_JAR need to be set to point to the locations of the junit.jar and org.hamcrest.core_version.jar, respectively. This can be done by adding the following lines in either ~/.bashrc or ~/.bash_profile:

> JUNIT_JAR=/home/user/eclipse/plugins/org.junit_version/junit.jar \
  export JUNIT_JAR

> HAMCREST_JAR=/home/user/eclipse/plugins/org.hamcrest.core_version.jar \
  export HAMCREST_JAR

**Note** that if these variables are NOT set then the Preprocessor's JUnit tests will not be built, hence you will not be able to run the tests.

Once these variables have been set, no further steps are necessary and Xolotl can be built by following the instructions in the [Build Configuration] section.  Once Xolotl has been built, all of the tests can be run with

> make test

Additionally, the JUnit tests can be ran, individually, from your build directory with the command (for instance the PreprocessorTest):

>java -Djava.library.path=../xolotl/gov.ornl.xolotl.preprocessor/deps/ -cp preprocessor/CMakeFiles/xolotlPreprocessor.dir:$JUNIT_JAR:$HAMCREST_JAR:../xolotl/gov.ornl.xolotl.preprocessor/deps/*:gov.ornl.xolotl.preprocessor/preprocessor/test/CMakeFiles/PreprocessorTest.dir org.junit.runner.JUnitCore gov.ornl.xolotl.preprocessor.test.PreprocessorTest