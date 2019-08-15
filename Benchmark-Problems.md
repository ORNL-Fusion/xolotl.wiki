A few benchmark problems were developed for Xolotl and are available in the [repository](https://github.com/ORNL-Fusion/xolotl/tree/master/benchmarks).

**params_PSI2.txt** is a typical parameter file to run a helium irradiated tungsten benchmark. The results can be compared to retention_PSI2.txt. If everything goes well you should get an error after TS 75. Depending on the machine it should say that the surface is trying to go outside of the grid.

**params_PSI2_HeDT.txt** is a typical parameter file to run a helium-hydrogen irradiated tungsten benchmark. It needs the tridyn.dat file to run and the results can be compared to retention_PSI2_HeDT.txt.

**params_Iron.txt** is a typical parameter file to run a helium irradiated iron benchmark. The last created bubble file can be compared to bubble_Iron.dat but might not give exactly the same values.

**params_NE.txt** will run a xenon irradiated nuclear fuel (UO2) benchmark. The results can be compared to retention_NE.txt.

For more details about the parameters, see [Parameter File](https://github.com/ORNL-Fusion/xolotl/wiki/Parameter-File).