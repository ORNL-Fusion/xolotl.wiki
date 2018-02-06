This page contains a brief summary of the status of the Xolotl development team each morning during the month of February 2015.


20150202
--------

Sophie - Looking the memory usage as a function of the grid size and network size. Testing the 2D and 3D codes.


20150203
--------

Sophie - Looking the memory usage as a function of the grid size. Continuing on the moving surface in 2D.


20150204
--------

Sophie - Investigating the memory usage in 1D. Continuing on the moving surface in 2D. Looking at the last changes in the petscsolver_branch.


20150206
--------

Sophie - Testing the latest PETSc version for memory usage. Working on the moving surface in 3D. 


20150209
--------

Sophie - Trying to remove the storage of the off-diagonal part of the Jacobian to see the effect on memory and time.


20150210
--------

Sophie - Looking at implementing uneven grid spacing. Profiling the heap memory in 2D and 3D.


20150211
--------

Sophie - Finishing implementing uneven grid spacing in the depth direction. Testing new solver options in 2D and 3D.


20150213
--------

Sophie - Testing new solver options in 2D. Looking at modified trap-mutations depending on the surface orientation of the material.


20150216
--------

Sophie - Profiling the time taken for Xolotl to run with different preconditioner options in multidimension. Continuing on the modified trap-mutations.


20150217
--------

Sophie - Continuing on testing different preconditioner options in multidimension. Switching to DMDAVecGetArrayDOFRead in the PETSc monitors. Updating the PETSc library on different machines.


20150218
--------

Sophie - Testing Xolotl limits in term of network size. Continuing on the modified trap-mutations.


20150220
--------

Sophie - Looking at the DMDAVecRestoreArrayDOFRead PETSc function and its use in the monitors methods. Merging the petscsolver branch back to the trunk. Updating the Wiki accordingly.


20150223
--------

Sophie - Fixing the nightly build. Working on the modified trap mutation.


20150224
--------

Sophie - Testing the modified trap mutation. Pushing Xolotl 3D to bigger networks.


20150225
--------

Sophie - Finishing the modified trap-mutation handler. Moving the java cmake part from the main cmake file.


20150227
--------

Sophie - Fixing the nightly build. Updating the irregular grid branch with the latest changes from the petscsolver branch. Running some specific cases and looking at the helium cumulative depth distribution.