A few python scripts are available in [analysis](https://github.com/ORNL-Fusion/xolotl/tree/stable/analysis) to demonstrate typical operations or plots that can be performed on Xolotl outputs:

**alloyPlot.py:** works with the 800H material option; creates one figure composed of the average density and average diameter evolution for each type of cluster included in the network.

**changeLastTS.py:** lets the user modify the last TS parameter in a restart file; this new TS value is the one that will be used when Xolotl restarts from the given file.

**ironPhaseSpaceMap.py:** works with the Fe material option; creates a figure representing the phase space of concentrations (He VS V) where the color uses a logarithmic scale.

**keepLastTS.py:** when applied to a restart file, the copied file will only keep the concentration dataset associated with the last TS parameter.

**nePlot0D.py:** works with the Fuel material option; creates one figure representing the xenon size distribution for one or more datasets.

**psiDepthProfile.py:** works with the W100, W110, W111, W211 material options; creates a figure representing the integrated concentration of each type of cluster as a function of depth.

**psiHeliumAveraged.py:** works with the W100, W110, W111, W211 material options; creates a figure representing the helium content as a function of time, averaged over the given time limit (default 1 s).

**psiIntegratedSize.py:** works with the W100, W110, W111, W211 material options; creates a figure where for each type of clusters at a given time step, the size distribution is integrated over the total thickness of the material.

**psiRetention.py:** works with the W100, W110, W111, W211 material options; creates a figure representing the retention as a function of fluence.

**psiSizeVSDepth.py:** works with the W100, W110, W111, W211 material options; creates a figure per cluster type representing a concentration map as a function of cluster size and depth.