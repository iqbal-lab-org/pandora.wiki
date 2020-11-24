# Usage
## Population Reference Graphs
Pandora assumes you have already constructed a fasta-like file of graphs, one entry for each gene/ genome region of interest.
If you haven't, you will need a multiple sequence alignment for each graph. Precompiled collections of MSA representing othologous gene clusters for a number of species can be downloaded from [here](http://pangenome.de/) and converted to graphs using the pipeline from [here](https://github.com/rmcolq/make_prg).

## Build index
Takes a fasta-like file of PanRG sequences and constructs an index, and a directory of gfa files to be used by `pandora map` or `pandora compare`. These are output in the same directory as the PanRG file.

      Usage: pandora index [options] <PanRG>
      Options:
        -h,--help                       Show this help message
        -w W                            Window size for (w,k)-minimizers, default 14
        -k K                            K-mer size for (w,k)-minimizers, default 15
        -t T                            Number of concurrent threads, default 1

The index stores (w,k)-minimizers for each PanRG path found. These parameters can be specified, but default to w=14, k=15.

## Map reads to index
This takes a fasta/q of Nanopore or Illumina reads and compares to the index. It infers which of the PanRG genes/elements is present, and for those that are present it outputs the inferred sequence and a genotyped VCF.

      Usage: pandora map -p PanRG_FILE -r READ_FILE -o OUTDIR <option(s)>
      Options:
       -h,--help                        Show this help message
       -p,--prg_file PanRG_FILE         Specify a fasta-style PanRG file
       -r,--read_file READ_FILE         Specify a file of reads in fasta/q format
       -o,--outdir OUTDIR               Specify directory of output
       -w W                             Window size for (w,k)-minimizers, must be <=k, default 14
       -k K                             K-mer size for (w,k)-minimizers, default 15
       -m,--max_diff INT                Maximum distance between consecutive hits within a cluster, default 250 bps
       -e,--error_rate FLOAT            Estimated error rate for reads, default 0.11/0.001 for Nanopore/Illumina
       -c,--min_cluster_size INT        Minimum number of hits in a cluster to consider a locus present, default 10
       --genome_size NUM_BP             Estimated length of genome, used for coverage estimation, default 5000000
       --vcf_refs REF_FASTA             A fasta file with an entry for each loci in the PanRG in order, giving 
                                        reference sequence to be used as VCF ref. Must have a perfect match to a 
                                        path in the graph and the same name as the locus in the graph.
       --illumina                       Data is from Illumina, not Nanopore, so is shorter with low error rate
       --bin                            Use binomial model for kmer coverages, default is negative binomial
       --max_covg INT                   Maximum average coverage from reads to accept, default first 300
       --genotype                       Output a genotyped VCF
       --discover                       Add denovo discovery
       --denovo_kmer_size INT           Kmer size to use for denovo discovery, default 11
       --log_level LEVEL                Verbosity for logging, use "debug" for more output

## Compare reads from several samples
This takes Nanopore or Illumina read fasta/q for a number of samples, mapping each to the index. It infers which of the PanRG genes/elements is present in each sample, and outputs a presence/absence pangenome matrix, the inferred sequences for each sample and a genotyped multisample pangenome VCF.

      Usage: pandora compare -p PanRG_FILE -r READ_INDEX -o OUTDIR <option(s)>
      Options:
       -h,--help                        Show this help message
       -p,--prg_file PanRG_FILE         Specify a fasta-style PanRG file
       -r,--read_index READ_INDEX       Specify a tab delimited file with a line per sample, detailing sample id 
                                        and read fasta/q
       -o,--outdir OUTDIR               Specify directory of output
       -w W                             Window size for (w,k)-minimizers, must be <=k, default 14
       -k K                             K-mer size for (w,k)-minimizers, default 15
       -m,--max_diff INT                Maximum distance between consecutive hits within a cluster, default 250 bps
       -e,--error_rate FLOAT            Estimated error rate for reads, default 0.11/0.001 for Nanopore/Illumina
       -c,--min_cluster_size INT        Minimum number of hits in a cluster to consider a locus present, default 10
       --genome_size NUM_BP             Estimated length of genome, used for coverage estimation, default 5000000
       --vcf_refs REF_FASTA             A fasta file with an entry for each loci in the PanRG in order, giving 
                                        reference sequence to be used as VCF ref. Must have a perfect match to a 
                                        path in the graph and the same name as the locus in the graph.
       --illumina                       Data is from Illumina, not Nanopore, so is shorter with low error rate
       --bin                            Use binomial model for kmer coverages, default is negative binomial
       --max_covg INT                   Maximum average coverage from reads to accept, default first 300
       --genotype                       Output a genotyped VCF
       --log_level LEVEL                Verbosity for logging, use "debug" for more output

