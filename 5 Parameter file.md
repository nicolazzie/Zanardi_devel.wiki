Zanardi parameter file (PARAMETER.txt) is key to obtain the desired results. Users are advised to set up this file carefully. The parameter file can be divided in 3 main sections: 
 - **Software paths** (e.g. path to where third-party software is installed. See the --download option if you don’t have the required software installed).
 - **Input files and general info** (e.g. input files for Zanardi: genotypes, phenotypes, pedigree files, plus general information).
 - **Program options** (e.g. specific for each option)

##1. SOFTWARE PAHTS
Like the section name suggests, this is where paths to third-party software should be specified. If you have one or more of the third-party software already installed in your computer, just provide the link to the executable. If not, please see the --download option in Chapter 3. Note that if you have already Beagle v.3 and/or Beagle v.4 installed on your computer, the .jar executable should be renamed as beagle3.jar and beagle4.jar for Zanardi to recognize them.
Currently, Zanardy handles the following third-party software (more to come): 
 - Plink v1.9 – soon to be Plink v.2 (variable PGM_PLINK),
 - FCgene (variable PGM_FCGENE), 
 - Beagle v.3 (variable PGM_BEAGLE3), 
 - Beagle v.4 (variable PGM_BEAGLE4),
 - Fimpute v2.2 (variable PGM_FIMPUTE),
 - Admixture v1.23 (variable PGM_ADMIXTURE).

Please note that Zanardi checks only the paths required for the analyses required by the user. E.g. if you choose an option that uses only plink (see Chapter 3 for further information on the software used by each option, and Chapter 4 for citing each software used), only the variable PGM_PLINK will be checked.

##2. INPUT FILES AND GENERAL INFO
Here users should provide the full path to the input files and a few – important – general specifications. Following, a list (and a brief explanation) of currently available variables. 

**Variable SPECIES**: This variable specifies the species to be analyzed. This is used to set the number of maximum chromosomes available, which are autosomal and which are not, etc.. Currently available options are: 
 - COW: 29 AU + X (or 30),Y (or 31), XY (or 32), MT (or 33)
 - GOAT: 29 AU + X (or 30),Y (or 31), XY (or 32), MT (or 33)
 - CHICKEN: 38 AU + Z (or 39), W (or 40), ZW (or 41), MT (or 42)
 - DOG: 38 AU + X (or 39),Y (or 40), XY (or 41), MT (or 42)
 - HORSE: 31 AU + X (or 32),Y (or 33), XY (or 34), MT (or 35)
 - MOUSE: 19 AU + X (or 20),Y (or 21), XY (or 22), MT (or 23)
 - SHEEP: 26 AU + X (or 27),Y (or 28), XY (or 29), MT (or 30)
 - HUMAN: 29 AU + X (or 30),Y (or 31), XY (or 32), MT (or 33)
 - PIG: 18 AU + X (or 24),Y (or 25), XY (or 26), MT (or 27)
 - ALL: 59 chromosomes (including X,Y,XY,MT that must be coded with letter code. This is the max number of chromosomes that can be provided)

**Variable INPUT_PED**:One or more PLINK PED format file(s) - with full path, if desired. See next paragraph 3.C.1 or http://pngu.mgh.harvard.edu/~purcell/plink/data.shtml#ped for file format and for more information. If multiple files are provided they should be comma separated (“,”). No blank spaces are admitted in the paths.

**Variable INPUT_MAP**: One or more PLINK MAP format file(s) - with full path, if desired. See next paragraph 3.C.1or http://pngu.mgh.harvard.edu/~purcell/plink/data.shtml#map for file format and for more information. If multiple files are provided they should be comma separated (“,”), and they have to follow the same order as the PLINK PED files provided (e.g. if 2 PED files are provided, the first with 50 SNP and the second with 10 SNP, then 2 MAP files are expected, containing 50 rows the first, and 10 rows the second). No blank spaces are admitted in the paths.

**Variable INPUT_705**: One or more 705 format file(s) - with full path, if desired. If you don’t know what a “705 file” is, see next paragraph 3.C.2 for file format info (in any case, we strongly advise you to use PLINK format, which is much more versatile!). 

**Variable INPUT_705_MAP**: The map for each chip contained in the 705 files provided. Note that, conversely to what expected for PLINK format files, the number of files in the genotype and map in here may differ. See next paragraph 3.C.2 for file format and for more information.

**Variable INPUT_PEDIG**: A single pedigree file. All individuals in the genotype file(s) (and their ancestors ) are expected to be in this file. The pedigree should be sorted from old to young. Note that all individuals not coded as missing (e.g. “0”) are expected to be present as individuals (e.g. 1st column) in this file. Zanardi will check the consistency of this file each time a pedigree-related option is called. See next paragraph 3.C.3 for file format and more information.

**Variable INPUT_PHENO**: A single phenotype (e.g. EBV) file. All individuals in the genotype file(s) are expected to be in this file. See next paragraph 3.C.4 for file format and more information.

**Variable OUTPUT_NAME**:The (user-defined) output name suffix. Each analysis produces an output file with a fixed prefix (see Chapter 3.E for further info) and a user-defined suffix (optional).

##3. PROGRAM OPTIONS
       These are thoroughly described in the program options page.
