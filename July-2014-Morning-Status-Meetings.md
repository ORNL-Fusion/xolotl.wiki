This page contains a brief summary of the status of the Xolotl development team each morning during the month of July 2014.

20140701
--------

Jay - Looking over the connectivity and dissociation stuff with Sophie.\
Crystal - Fixing conflicts with the trunk and the new version from the preprocessor branch. Working on Bayesian inference and fit. \
Sophie - Implementing dissociation fixes for single-species clusters. Looking into updates for the mixed clusters.

20140702
--------

Crystal - Fixing bug in the 2D bayesian inference and continuing tests to improve it.\
Sophie - Fixing the dissociation in xolotl and making sure the dissociation rates are computed correctly.

20140707
--------

Sophie - Figuring out how to cache dissociation rates. Fixing bug in Helium flux from old cubic fit.\
Brian - Planning for SciDAC PI Meeting.

20140708
--------

Crystal - Doing a code review and addressing comments. Fixing performance handler thing. Compiling GPTL on Titan and trying to build Xolotl with the performance infrastructure turned on.\
Sophie - Adding rate caching. Looking at Jacobian norm differences.

20140709
--------

Sophie - Adding rate caching for realz.\
Crystal - Updating the Preprocessor based on feedback from the code review.

20140711
--------

Crystal - Digging into possible load balancing issues. \
Sophie - Fixing HDF5 stuff in the preprocessor. Working on the UQ poster.

20140714
--------

Jay - Test out a couple of small optimizations.\
Sophie - Working on posters. Trying optimization on the flux.\
Crystal - Running some tests to determine if there are load balancing issues. Installing GPTL on Titan.

20140715
--------

Crystal - Compiling GPTL on Titan. Adding command line options in preprocessor.\
Sophie - Adding new reaction type. Working on posters.

20140716
--------

Sophie - Continuing to add the new reaction type. Updating the binding energies in the preprocessor.\
Crystal - Updating the binding energies in the preprocessor. Adding the command line options.

20140718
--------

Crystal - Submitting jobs on Titan to gather scaling information.  Merging the recent changes in the trunk to the performance_optimization branch.  Gathering performance data on the partial derivative and flux functions in the performance_optimization branch. 

20140721
--------

Crystal - Working on timers in partial derivative and flux functions in PSICluster. Working on helium fluence function. 

20140722
--------

Crystal - Working on implementing summary function for implementing timing statistics for partial derivative calculations. Working on helium fluence function.\
Sophie - Trying additional optimizations in the optimizations branch. Creating a new branch for adding new Helium reaction.
 
20140723
--------

Sophie - Looking into the OptionReader and the TokenizedLineReader. Looking at Jacobian after the new reaction addition. Merging updates into the trunk for the new reaction. Running an He retention problem.\
Crystal - Running on Titan with the performance infrastructure to do some tests. Working on the He fluence calculation.

20140725
--------

Crystal - Updating Xolotl's options processor to handle the fluence.\
Sophie - Figuring out how to compute the He retention. Thinking about refactoring the Xolotl options processor.

20140728
--------

Sophie - Fixing the TokenizedLineReader and updating its test. Simplifying the Xolotl Options processor.\
Crystal - Checking the He fluence option processing.

20140729
--------

Crystal - Adding an option to change the flux.\
Sophie - Refactoring the Options processing.

20140730
--------

Crystal - Trying to fix a bug with the He fluence option.  Doing some scaling studies on Titan with the new reaction that has been added to Xolotl.