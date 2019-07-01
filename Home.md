Welcome to the BSgenome.Athaliana10.TAIR.TAIR10 wiki!

The package "**BSgenome.Athaliana10.TAIR.TAIR10**" was constructed follow the guides of "[deshpan4/RNA-seq-analysis-pipeline](https://github.com/deshpan4/RNA-seq-analysis-pipeline)".

To build the package, two files were required, one is the sequence file in 2bit format and another is seed file including the meta information. 

The sequence file in 2bit format could be generated from FASTA format file by the command `faToTwoBit`:

    faToTwoBit genome.fa athalianaTAIR10.2bit

The following is an example of seed file (See also: <https://github.com/deshpan4/RNA-seq-analysis-pipeline/blob/master/Genome/BSgenome.Athaliana.TAIR.TAIR10-seed>):

    Package: BSgenome.Athaliana10.TAIR.TAIR10
    Title: Full genome sequences for Arabidopsis thaliana (TAIR10)
    Description: Full genome sequences for Arabidopsis thaliana as provided by TAIR (TAIR10 Genome Release).
    Version: 1.4.2
    organism: Arabidopsis thaliana
    common_name: Arabidopsis
    provider: TAIR
    provider_version: TAIR10
    release_date: November 17, 2010
    release_name: TAIR10 Genome Release
    source_url: ftp://ftp.arabidopsis.org/home/tair/Genes/TAIR10_genome_release/
    organism_biocview: Arabidopsis thaliana
    BSgenomeObjname: Athaliana10
    seqs_srcdir: C:/Users/Documents/R/win-library/3.3/BSgenome/extdata
    seqfile_name: athalianaTAIR10.2bit

In R, run the following commands:

    setwd("/path/to/seed/file")
    library(BSgenome)
    forgeBSgenomeDataPkg(BSgenome.Athaliana.TAIR.TAIR10-seed)

Then build the package like using the command `R CMD build`:

    R CMD build BSgenome.Athaliana10.TAIR.TAIR10

This will generate a R package file named `BSgenome.Athaliana10.TAIR.TAIR10_1.4.2.tar.gz`. The created package can be installed using the command `R CMD INSTALL`:

    R CMD INSTALL BSgenome.Athaliana10.TAIR.TAIR10_1.4.2.tar.gz

As the package has been uploaded to GitHub, it can also be installed using `devtools`:

    > devtools::install_github("lileiting/BSgenome.Athaliana10.TAIR.TAIR10")
