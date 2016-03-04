### MacOS 

If you get this error:

    Boost.Python.ArgumentError: Python argument types in
        rdkit.Chem.rdDepictor.Compute2DCoords(Mol)
    did not match C++ signature:

It could be solved by downgrading RDKit:

    conda install rdkit=2015.03.1