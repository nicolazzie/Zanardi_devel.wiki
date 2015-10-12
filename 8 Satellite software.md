Here we cite some self developed software that you might find useful.  We cite these not because we like being auto-referencing, but because both software are specifically linked to the PLINK format and can save you a LOT of time and problems solving issues using tools already developed.

 - *PEDDA_ROW* (availability: https://github.com/nicolazzie/SNPchimpRepo). This program is an open-source python program able to convert the Illumina FinalReport file in ROW format into a ped/map (PLINK) file format. Only 2 input files (the original FinalReport files and the SNP map file) and the setting of 8 simple parameters are required to run the program. 

 - *PEDDA_MATRIX* (availability: https://github.com/nicolazzie/SNPchimpRepo ). This program is an open-source python program able to convert the Illumina FinalReport file in MATRIX format into a ped/map (PLINK) file format. Only 2 input files (the original FinalReport files and the SNP map file) and the setting of 5 simple parameters are required to run the program.

 - *iConvert* (availability: https://github.com/nicolazzie/SNPchimpRepo). This program is an open-source python program able to convert FORWARD, TOP and A/B allele coding formats and, if required, update SNP map information.
Essentially, users are required to download a SNPchimp v.3 (Nicolazzi et al., 2015; http://bioinformatics.tecnoparco.org/SNPchimp) file with the allele coding required (e.g. input and output, for example: forward and top) and, after setting simple preferences in the parameter file, the program will convert the allele coding as desired. Input file is PLINK PED/MAP format, so it is fully compatible with Zanardi.

 - *AffyPipe* (availability: https://github.com/nicolazzie/AffyPipe.git ; Nicolazzi et al., 2014). This program is for Affymetrix users and, again, it is an open-source python program able to perform the extraction of genotypes from raw Affymetrix files, providing as output a PLINK PED/MAP file. Therefore, again, this is fully compatible with Zanardi.

Contributions from the community for these two softwares and for Zanardi itself are highly encouraged!
