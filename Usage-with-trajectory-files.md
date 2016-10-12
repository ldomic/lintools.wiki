The biggest advantage of LINTools over other, similar software programs is the ability to analyse trajectory data of protein-ligand interactions. This provides time resolved information about the interactions and gives better insight in the dynamic process. 

The usage with trajectory file or files is very similar to the usage with a [single topology file](https://github.com/ldomic/lintools/wiki/Usage-with-a-single-topology-file). Without any extra [options](https://github.com/ldomic/lintools/wiki/Description-of-available-options) taken into account, the analysis can be done with


    lintools -t topology_file -x traj_file -mol2 lig.mol2 -o my_output


It is possible to submit and analyse multiple trajectories, provided they all fit with the topology file. 

    lintools -t topology_file -x traj_file1 traj_file2 traj_file3 -mol2 lig.mol2 -o my_output

At the moment there is no limit on how many trajectory files can be submitted for analysis. Once the script is loaded you will be asked to choose ligand and diagram type. Detailed description of this process is described [here](https://github.com/ldomic/lintools/wiki/Usage-with-a-single-topology-file).