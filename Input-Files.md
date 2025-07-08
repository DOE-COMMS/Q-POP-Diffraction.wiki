A minimal run of the program requires two input files, parameter.system.in and parameter.atom.in, that define the size of the input real-space system and atomic information respectively.

# Examples

A set of example input files can be found in Examples.tar.gz, which can be found in the base directory.

## parameter.system.in

Data in the file -|- Space-separated values -| - on each line | Description
---|---|---|---
L1 | L2 | L3 | System in size each direction (in nm)
n1 | n2 | n3 | Number of simulation cells in each direction
ns | nf | -  | Thickness of the substrate and film (in grid points). ns = nf = 0 for bulk systems.
N  | -  | -  | Total number of phases
H  | -  | -  | Total number of structural order parameters
e11| e22 | e33 | Average mechanical strain in the system
e23 | e13 | e12 | 