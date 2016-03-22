
==Troubleshooting==

A lot of debugging had to be done in order to work with some more perky ligands and users that had problems with Openbabel.

Initially, Openbabel was used to gain chemical information about the ligand, so that the user would not have to provide it through the command line. However, since it sometimes failed to produce exact information required to draw the ligand, an option to add user-defined (made) mol2 and pdb files was once again added on top of the built-in Openbabel functionality. 

''What does that mean for me?''

Basically, if you have a well behaved openbabel python library, you can just submit the topology file with/without trajectory and the script will take care of the rest - find the ligand and make the required modifications for drawing. 

''The LIG.pdb / LIG.mol2 files created by LINTools do not look like they are supposed to...''

If that is the case, the best thing to do would be to make a pdb/mol2 files yourself. Since loading of mol2 files can be problematic at times, a pdb fallback can be required for LINTools to get through. It is advisable to include CONECT information in the pdb file, as it can fall back on Openbabel made pdb if it is not present and is required.

''OK, what is the best way to make the mol2 and pdb?''

To extract the ligand information you can use MDAnalysis - it is contained in LINTools installation package if pip installed. It is also present in the Dockerfile. 

In python: 
   import MDAnalysis
   u = MDAnalysis.Universe("topology.file")
   ligand = u.select_atoms("resname LIG and resid 862 and segid A") 
   # resname - three letter residue name, resid - residue id, segid - normally the chain id. You only need all of these in case of large proteins or repeated chains. Use your discretion.

   ligand.write("my_lig.pdb")
   #produces a simple ligand file without the bond information

For conversion you can use the babel command line tool

   babel -ipdb my_lig.pdb -omol2 my_lig.mol2

To make pdb with CONECT (bond) information, convert the mol2 file, which has the bond information:

   babel -imol2 my_lig.mol2 -ipdb my_lig_conect.pdb

'''my_lig.mol2''' and '''my_lig_conect.pdb''' should be the files parsed to LINTools through -mol2 and -pdb flags respectively.  
