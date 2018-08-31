This page contains a brief summary of the status of the Xolotl development team each morning during the month of August 2018.

20180801
--------

Sophie - Adding the multi rates in the psi-grouping branch for each grid point. Working on a script for converting the HDF5 file to data for F-TRIDYN.

20180802
--------

Sophie - Continuing to add the multi rates in the psi-grouping branch for each grid point and testing it.

20180806
--------

Sophie - Merging master into the psi-grouping fork and testing it.

20180807
--------

Sophie - Finishing to test the merged fork and installing it on Edison. Looking at the SC poster submission.

20180808
--------

Sophie - Profiling what takes time during the PETSc initialization and fixing the tests in the psi-grouping branch.

20180810
--------

Sophie - Continuing to fix the tests in the psi-grouping branch and testing the implementation of multi-T for diffusion, advection, modified TM.

20180813
--------

Sophie - Generalizing the writing of the network reactions in HDF5 for the NE and iron networks.

20180814
--------

Sophie - Changing the applySectional() method in PSI to have He-only use first moment and He-D-T not use the moments. Looking at the run conditions for UQ.

20180815
--------

Sophie - Merge the fork back to master. Starting to look at re-solution.

20180817
--------

Sophie - Merge the fork back to master. Presenting the re-solution model for Xolotl.

20180820
--------

Sophie - Create a branch reading the migration energies for UQ. Starting to implement the re-solution model.

20180821
--------

Sophie - Creating tests for the re-solution model. Looking at emails about MARMOT coupling.

20180822
--------

Sophie - Fixing the grouping in NE for re-solution. Looking at the 800H branch for merging.

20180824
--------

Sophie - Continuing to merge the 800H branch. Trying the moose code for coupling with Xolotl.

20180827
--------

Sophie - Continuing to merge the 800H branch and to install the moose framework for code coupling with Xolotl.

20180828
--------

Sophie - Continuing to merge the 800H branch and use the moose framework to couple to a simple method in Xolotl.

20180829
--------

Sophie - Fixing the 800H network and using the moose framework to couple to a simple method in Xolotl. Running bursting simulations with different f factors.

20180831
--------

Sophie - Adding flux conditions from Andrew's thesis to the 800H case. Looking at coupling Xolotl with MOOSE framework without the wrappers.