The compilation is currently split in 4 major stages

1. 'Code reading': Each file is parsed quickly and two lists - a list with global variables and a list with global functions - is populated with entries. This is done to allow parallel compilation in the future.
2. 'Code branching': During this stage global variables are compiled as expression objects and simplified until they are constants* and the functions are parsed into a tree-like structure.
3. 'Code optimization': Branches in the tree of each function are eliminated to simplify the structure. Currently, it only performs very basic operations (like removing parents with only one child) to facilitate the assembly generation stage.
4. 'Assembly generation': During this phase global variables are inserted into the data section (or similar) and the function trees are processed into assembly.

*Not yet implemented