# Background

The Resistance Gene Identifier (RGI) is used to predict antibiotic resistome(s) from protein or nucleotide data based on homology and SNP models. The application uses reference data from the Comprehensive Antibiotic Resistance Database (CARD). For more in-depth documentation, see link here: https://github.com/arpcard/rgi

# Running the RGI on SciNet

1. Installing RGI tool
    
    ```bash
    #go on download node
    ssh nia-datamover1
    
    #install through the download node onto my home directory
    singularity pull docker://finlaymaguire/rgi:latest
    
    #download reference database on download node
    wget https://card.mcmaster.ca/latest/data
    tar -xvf data ./card.json #extract
    
    #exit download node
    exit
    ```
2. Running the RGI tool (example commands)
    
    ```bash
    #set path to RGI tool
    RGI="/path_to_RGI_tool"
    #set path to reference database
    DB="/path/card.json"
    #set input path
    input="/scratch_path/GA_FINAL_MERGE/final_results/all_proteins.faa"
    #set output path
    output="/scratch_path/${SAMPLE}_rgiout"
    
    #print help msg to check if RGI is installed and works
    singularity run -B $PWD:/home -B $SCRATCH -B $RGI ${RGI}/rgi_latest.sif rgi -h
    
    #load database
    singularity run -B $PWD:/home -B $SCRATCH -B $RGI ${RGI}/rgi_latest.sif rgi load --card_json $DB --local
    
    #run rgi
    #-t protein flag: if protein FASTA sequences are submitted, RGI skips ORF prediction and uses the protein sequences directly
    #takes me 1+ hour to run 400k protein sequences
    #-n THREADS flag: number of CPU to use in BLAST search (default 16)
    singularity run -B $PWD:/home -B $SCRATCH -B $RGI ${RGI}/rgi_latest.sif rgi main --input_sequence $input --output_file $output --local --clean -t protein -n THREADS
    
    #clear previous database load if you wish, not necessary
    singularity run -B $PWD:/home -B $SCRATCH -B $RGI ${RGI}/rgi_latest.sif rgi clean --local
    ```

3. RGI will output 2 files (.JSON and .TXT). The text file will have the following columns:
    - ORF_ID → protein header from your original all_proteins.faa file
    - Contig → NA
    - Start → NA
    - Stop → NA
    - Orientation → NA
    - Cut_Off → Strict or Perfect
    - Pass_Bitscore
    - Best_Hit_Bitscore
    - Best_Hit_ARO
    - Best_Identities
    - ARO
    - Model_type
    - SNPs_in_Best_Hit_ARO → NA
    - Other_SNPs → NA
    - Drug Class → e.g. glycopeptide antibiotic
    - Resistance Mechanism → e.g. antibiotic target alteration
    - AMR Gene Family → e.g. glycopeptide resistance gene cluster; vanT
    - Predicted_DNA → NA
    - Predicted_Protein → protein sequence
    - CARD_Protein_Sequence → protein sequence
    - Percentage Length of Reference Sequence → percentage number
    - ID
    - Model_ID
    - Nudged → NA
    - Note → NA