The taxonomy IDs for the species of interest specified in the config file need to correspond to the IDs in your Kraken 2 database and to the names of the refseq files if you are performing validation. 

### Using NCBI

If you use a standard Kraken 2 database, or a slimmed down version as can be found for example on https://benlangmead.github.io/aws-indexes/k2, it will contain the NCBI IDs. You can then simply use the NCBI webpage or API to find the IDs for the species you wish to specify. You can also find the corresponding refseqs at NCBI and simply rename them as "tax_id.fasta" (for example the ID 321 will need a refseq file called "321.fasta") and put them in a specific folder for the *nanometa-blastdb* command. 

### Using GTDB

If you are using a GTDB database, such as the example database in the tutorial files, you need to find your species at GTDB and then search for the name in the inspect.txt file in your database to find the ID. The IDs are randomly assigned and will not correspond to anything in either GTDB or NCBI. You can find the accession for the refseq for your species at GTDB, and rename the genome file using the ID from in your GTDB database for the validation refseqs (for example the ID 321 will need a refseq file called "321.fasta").