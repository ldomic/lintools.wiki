### Cutoff (-c; --cutoff)

Description: Cutoff distance in angstroms.
Default: 3.5

This option allows user to specify the distance that will be used as cutoff for defining interacting residues. The default distance is 3.5 angstroms, so all atoms within 3.5 angstroms of the ligand will be considered as interacting with it. 

### Residue offset (-ro; --residueoffset)

Description: Number by which to change protein residue numbers
Default: 0

In order to create a plot with residue numbers that correspond to literature, it is possible to offset the residue numbers to adhere to literature. So, if your topology has an ALA1, that should be ALA31, residue offset of 30 will shift the protein atoms along. It is also possible to use a negative number to detract values. Works with proteins that have several chains - all residues will be shifted.

**Warning**: This option will not work if you need to offset only a part of the protein or a single chain - residue numbers of all residues associated with the protein will be shifted according to residue offset option.

### Analysis cutoff (-ac; --analysis_cutoff)

Description: Fraction of total simulation time.
Default: 0.3

Since plotting all interactions that occur during a simulation would often be meaningless and create noisy and ugly plots, a cutoff for interaction frequency has been implemented. Frequency is calculated for all interactions that are analysed by LINTools (e.g. residence time and hydrogen bonding). So if a hydrogen bond has been observed in half of the frames of a simulation, it will be given a frequency of 0.5. 

Since LINTools is capable of analysing more than one trajectory, frequencies are summed and the analysis cutoff is multiplied. So for 2 trajectories with 100 frames with analysis cutoff of 0.2, a feature has to appear for 60 frames of total simulation time - does not matter whether all frequency comes from one simulation or it is present in both. 

### Start, end, skip (-b, -e, -skip)

It is possible to choose how many frames will be analysed by setting up start, end and skip options. These are **frame numbers** not time so take care when submitting. For multiple trajectories, just submit numbers as you would with trajectories. e.g. 

    lintools -t top -x traj1 traj2 traj3 -b 0 100 1000 -e 10000 1000 10000

The order of the frame numbers have to correspond to the order that the trajectories are submitted, so in our example traj2 will be analysed from 100th frame to 1000th frame. 

### Not analysing hydrogen bond interactions (--no_hbonds)

If for some reason you do not want to analyse hydrogen bonds (or it is known that they are very unlikely to occur e.g. with a hydrophobic ligand in hydrophobic pocket) it is possible to exclude this analysis. It will decrease the time required for analysis. 

## Additional options

New options will be added with time and the developers would welcome suggestions for new features and feasibility. These can be submitted to the [issues](https://github.com/ldomic/lintools/issues).