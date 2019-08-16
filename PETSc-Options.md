To solve the ADR equations Xolotl uses [PETSc](http://www.mcs.anl.gov/petsc/) (the Portable, Extensible Toolkit for Scientific Computation), and PETSc can be told what to do through PETSc options. The list of these options can be very long but here are gathered the ones that we consider important for Xolotl use. The [Preprocessor] generates default ones, but you can easily modify them by running the preprocessor with the --petscArg option followed by the PETSc options you want to use, or simply modifying the text parameter file.

Native PETSc Options
--------------------

**-ts_max_time:** sets the final time in second of the simulation. PETSc will stop the simulation once it reaches this value, this means that most of the time the real final time will be bigger than this value.

**-ts_dt:** sets the value of the initial time step in second. The PETSc time-stepper method used in Xolotl is an adaptive one, which means that the length of the time step will change from a time step to another. This length is computed by PETSc and depends on the stiffness of the problem at a given time.

**-ts_adapt_dt_max:** sets the maximum value for the time step in second. The default value is 10 s.

**-ts_adapt_wnormtype INFINITY:** switches the type of norm used to determine the size of the adaptive time step to infinite instead of the default norm two.

**-ts_max_steps:** sets the maximum number of time step that PETSc can use. The solving of the ADR equations is stopped when PETSc reaches first either the final time or the maximum number of time steps.

**-ts_monitor:** will make PETSc print information about the time-stepper, that is the absolute time and the length of the following step for each time step.

**-snes_monitor** and **-ksp_monitor:** will make PETSc print information about the non-linear equation solver and the Krylov subspace method. It can help monitor the convergence of the solver.

**-snes_test_display -snes_test_jacobian_view -snes_test_jacobian 1.0e-10:** will make PETSc print the Jacobians used to solve. These options have to be used carefully and are more for developper purpose.

**Preconditioner options:** in the 1D case it is recommended to use **-pc_type fieldsplit -fieldsplit_0_pc_type sor -fieldsplit_1_pc_type redundant**, whereas **-pc_type fieldsplit -fieldsplit_0_pc_type sor -fieldsplit_1_pc_type gamg -fieldsplit_1_ksp_type gmres -ksp_type fgmres** is recommended in 2D/3D. The difference resides in the structure of the matrix to solve: in 1D it is banded but it is not the case anymore in 2D/3D.
**Note:** If you are running a problem on a large 1D grid and on many cores it could be beneficial to use the 2D preconditioner options: even if the solver will take more time to run it scales well in memory, which is not the case at all for the 1D options.

**Preconditioner options (bis):** if the gamg preconditioner is used and the "Have un-symmetric graph (apparently)." PETSc error appears, add **-fieldsplit_1_pc_gamg_threshold -1** to the list of PETSc option like what the PETSc comment suggest. It should solve your problem.


Xolotl Specific Options
-----------------------

Additionally to the previous options, some are specific to Xolotl use. They will make PETSc set monitors that are defined in xolotlSolver/monitor/. To use these options you simply have to add them to the list of PETSc options. For the plotting ones, VTK-m need to be installed and the visualization handler needs to be set to std (see [Preprocessor]). Different options are available for 0D, 1D, 2D, and 3D. Some of the options are only meaningful for specific physics cases (PSI, NE, Iron, Alloy) reflecting the material that is modeled. Here are their descriptions.

1D case
-------

**-start_stop:** will create a HDF5 file storing the network and the cluster concentrations at each time step. If a number b is following the option, the concentrations will be written only every b seconds.

**-helium_retention:** will compute and print the helium, deuterium, and tritium integrated content in the material at each time step. It will also create a file named "retentionOut.txt" containing a new line per time step, where the first column is the fluence in #/nm2, the second the helium content in #/nm2, then the deuterium and tritium content, the three last columns correspond to the helium, deuterium, tritium amount that diffused to the bulk from the deepest grid point when the bulk boundary condition is a free surface. (PSI)

**-xenon_retention:** will compute and print the xenon content in the material at each time step. A "retentionOut.txt" file is also created and contains one line per time step, where the first column is the time in s, the second column is the integrated xenon content in #/nm2, the third is the average radius, and the last one the average radius taking into account only the clusters of size larger than the parameter file option "radiusSize". (NE)

**-alloy:** will compute and write in a file at each time step: the time step number, the current time, the interstitial average density and average diameter, the vacancy average density and diameter, same with void, faulted and perfect loops, frank, followed by partial densities and diameter for void, faulted, perfect, frank, partial meaning that the average is computed starting with a minimum size defined by the parameter file option "radiusSize". (Alloy)

**-plot_1d:** will represent at each timestep the size distribution of xenon clusters on the middle of the grid. (NE)
    
**-plot_series:** will represent at each time step the concentration of the first 18 clusters in the network, with a different color for each of them.

**-plot_2d:** will represent the concentration of all the He and HeV cluster in the network, at each depth and each timestep. One has to be careful when using this option because it can quickly create a huge number of files. (PSI)

**-plot_perf:** will represent the time given by the solver timer for each core. For this to work, one needs to run in parallel and have the performance handler set to std (see [Preprocessor]).

**-max_cluster_conc:** will monitor when the biggest HeV cluster present in the network reaches a concentration of 1.0e-16 and prints the information when it happens. (PSI)

**-helium_cumul:** will compute the cumulative fraction of helium at each time step as a function of depth. (PSI)

**-helium_conc:** will compute the concentration of helium at each time step as a function of depth. (PSI)

**-mean_size:** will compute average size of helium clusters at each time step as a function of depth. (PSI)

**-check_negative:** will check if there is a concentration which absolute value is smaller than a threshold (by default 1.0e-30) and will set it to the threshold if it is. If a number b is following the option, the threshold will be b.

**-check_collapse:** will check if the time step decreases to a value smaller than 1.0e-16, or the given value, and stops the simulation if it does. It will also create a solverStatus.txt file at the end of the simulation describing why it stopped ("collapsed", "diverged", "good", "overgrid").

**-tridyn:** will create an HDF5 file containing the total concentration of He, D, T, V, I, and temperature at each depth, at each time step.  (PSI)

2D case
-------

**-start_stop:** same as in 1D.

**-helium_retention:** same as in 1D.

**-xenon_retention:** same as in 1D.

**-tridyn:** same as in 1D.

**-plot_perf:** same as in 1D.

**-check_collapse:** same as in 1D.

**-plot_2d:** will represent the concentration of a specific cluster at each time step as a function of the depth and y direction.

3D case
-------

**-start_stop:** same as in 1D.

**-helium_retention:** same as in 1D.

**-xenon_retention:** same as in 1D.

**-tridyn:** same as in 1D.

**-plot_perf:** same as in 1D.

**-check_collapse:** same as in 1D.

**-plot_2d_xy:** will represent the concentration of a specific cluster at each time step as a function of the depth and y direction, integrated over the z direction.

**-plot_2d_xz:** will represent the concentration of a specific cluster at each time step as a function of the depth and z direction, integrated over the y direction.

0D case
-------

**-start_stop:** same as in 1D.

**-plot_perf:** same as in 1D.

**-check_collapse:** same as in 1D.

**-xenon_retention:** same as in 1D.

**-alloy:** same as in 1D.

**-plot_1d:** will represent at each timestep the size distribution of xenon clusters. (NE)
 
**-bubble:** will create a file at each time step containing the size or boundaries of each bubble followed by its concentration. (Iron)