This page contains a brief summary of the status of the Xolotl development team each morning during the month of April 2014.

20140401
--------

Sophie - Finishing monitoring refactor. Testing plotting with EAVL.\
Crystal - Refactoring main.cpp, still looking at weird GPTL bug.

20140402
--------

Crystal - Working on FitFluxHandler. Looking at noise in the formation energies.\
Sophie - Trying to meet with Jeremy today about the viz infrastructure. Reviewing connectivity matrices, fluxes, etc.

20140404
--------

Crystal - Implementing FitFluxHandler in PetscSolver and calling in the PSI-SciDAC team telecon. Investigating Bayesian Inference issues.\
Sophie - Adding bug reports on xolotlCore and trying to fix them. Calling in the PSI-SciDAC team telecon.

20140407
--------

Crystal - Working on GPTL hardware counters, and adding FitFluxHandler as an argument for the solve operation.\
Sophie - Checking new Xolotl results and commiting the fixes. Thinking about what we need to ask Jeremy to implement.

20140408
--------

Crystal - Updating the performance branch with xolotlCore fixes. Finishing the FitFluxHandler. Working on updating how performance data is output.\
Sophie - Meeting with Jeremy about new implementation in EAVL. Trying to plot performance stuff.

20140409
--------

Crystal - Decomposing RHSFunction into multiple functions to obtain performance statistics.\
Sophie - Working on plotting as a function of MPI rank.  

20140411
--------

Sophie - Working on the Bayesian inference for the formation energies.\
Crystal - Working on the Bayesian inference for the formation energies. 

20140414
--------

Crystal - Designing ITemperatureHandler, creating new problem definitions for Tungsten.\
Sophie - Checking out the flux calculation.

20140415
--------

Sophie - Updating UML model for the visualization infrastructure. Committing some related examples. Starting on He retention calculation.\
Crystal - Working on the ITemperatureHandler, trying to figure out the diffusion function bug.

20140416
--------

Crystal - Breaking up RHSJacobian. Looking into a table lookup for generic, user-specified temperature functions.\ 
Sophie - Looking into multiple monitors to handle viz and helium retention calculations. Looking into checkpoint-restart.

20140421
--------

Sophie - Add log scale option to the viz stuff and reorganizing the existing examples.  Looking into checkpoint-restart.\
Crystal - Looking into a table lookup for generic, user-specified temperature functions. 

20140422
--------

Crystal - Working on the table lookup for user-specified temperature functions.\
Sophie - Testing HDF5 for checkpoint-restart. Fixing some plotting problems when running parallel.

20140423
--------

Sophie - Putting up the good fight with HDF5.\
Crystal - Putting in the command line arguments for reading a temperature profile from a file.

20140425
--------

Jay - Looking into performance bugs in the PSIClusterNetworkLoader.\
Sophie - Starting to look at a factory for the viz components. Testing out HDF5 some more.\
Crystal - Parsing command line arguments for flux and temperature. Hopefully finishing it up.

20140428
--------

Crystal - Addressing UQ edits. Writing a test for the flux and temperature management handled by the command line arguments.\
Sophie - Addressing UQ edits. Working on the HDF5 checkpoint-restart. Working on VisualizationHandlerRegistry, etc.

20140429
--------

Crystal - Modifying the way the temperature option is handled via the command line.\
Sophie - Finishing the writing of the HDF5 checkpoint-restart.  Working on VisualizationHandlerRegistry, etc.

20140430
--------

Crystal - Working on the helium flux for iron benchmark. \
Sophie - Working on VisualizationHandlerRegistry.