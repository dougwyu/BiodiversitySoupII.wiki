Welcome to the BiodiversitySoupII wiki!

The shell script assumes that the experiment been carried out following the DAMe protocol in Zepeda-Mendoza et al. (2016, BMC Research Notes) and that the files are organised into three subfolders (analysis/, data/, & scripts/) with the fastq.gz sequence files kept in a subsubfolder (data/seqs/).

Home  
Home/analysis/  
Home/data/seqs/  
Home/scripts/  

or in detail:  

| Home   # ${HOMEFOLDER} in the script  
    |-analysis   # OTU tables and representative seqs are eventually moved to here  
    |-data  
      Primers.txt # Begum primers list  
      PSinfo.txt  # Begum PCR Sets information  
      Tags.txt    # Tags per PCR  
      |-seqs   # Most of the work will occur in this folder  
           *.R1.fastq.gz  
           *.R2.fastq.gz  
           ....  
     |-scripts   # location of the scripts  