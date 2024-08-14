Since the MitoHiFi mitogenome assembly didn't look great

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome`
* Assembler: [OATK](https://github.com/c-zhou/oatk)
* I ran OATK on all 3 downsampled versions of my nuclear genomes (30X, 50X, 100X) with lower and higher end syncmer coverages for each.
* OATK only supports HiFi and Nanopore duplex data. Nanopore simplex and Pacbio CLR are not supported. (as of 5/14/2024)
* I'm constructing my own mtgenome assembly because there isn't really any related fungi to Discula destructiva that have fungal mtgenomes, so I'd rather construct my own to use for extracting potential mtDNA in the next step.

***

## Run OATK
```
nano run_dd_mtgenome_oatk.qsh
```

```
#!/bin/bash
#SBATCH --job-name=oatk_dd_50x
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=150G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

echo "Starting Step 1-HiFi Read Assembly" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/syncasm \
        -k 1001 \
        -c 500 \
        -t 20 \
        -o dd_50X_oatk \
        /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/03_hifiasm/dd_as111_50X.fastq.gz \
&& \
echo "Starting Step 2-HMM Annotation" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/hmm_annotation \
        -t 20 \
        --nhmmscan /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/hmmer-3.4/src/nhmmscan \
        -o dd_50X_oatk.annot_mito.txt \
        /lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/OatkDB/v20230921/dikarya_mito.fam \
        dd_50X_oatk.utg.final.gfa \
&& \
echo "Starting Step 3-Mitochondrial Genome Extraction" \
&& \
/lustre/isaac/proj/UTK0032/sniece/2023_SFRA_cornales_mtgenomes/reference_mtgenomes/analysis/CherBrave_mtgenome/oatk/pathfinder \
        -m dd_50X_oatk.annot_mito.txt \
        -o dd_50X_oatk \
        dd_50X_oatk.utg.final.gfa
```

```
sbatch run_dd_mtgenome_oatk.qsh
```

* `-k`: syncmer size (default: 1001. Around 1000 is good in most cases for HiFi data (default of 1001 to avoid palindromes)
* `-c`: syncmer coverage (Syncmers with coverages below the threshold will be excluded from the assembly graph. This is a important parameter for organelle genome assembly. A proper choice of this threshold will help filter out the nuclear genome and numts. As an empirical instruction, this parameter can be set as 5-10 times the value of nuclear sequence coverage)
* `-t`: threads
* `-m`: mitochondrion (MT) gene profile database
* Output files:
```
.utg.final.gfa           the gfa file for the final genome assembly
.mito.gfa                the subgraph for the MT genome (structure-solved gfa you will actually use if needed)
.annot_mito.txt          the MT gene annotation file for assembled sequences
.mito.bed                the gene annotation for the MT sequences
.mito.ctg.bed            the genome annotation for MT contigs
.mito.ctg.fasta          the structure-solved MT contigs (final fasta to be used in subsequent analyses)
```
* `.bed` files that come with OATK are coarse annotations. In principle, they should only be used to indicate the presence or absence of genes. Author suggests redoing the annotation whenever possible. For fungi, [mitoHiFi](https://github.com/marcelauliano/MitoHiFi) is another good option. For plant mitochondria, there isn't a great annotation tool to my knowledge, so that would probably take some testing/comparing.

I made a script to get some preliminary assembly stats based on the final fastas that were generated for each iteration of each downsamples input file.
```
nano mtgenome_stats.qsh
```

```
# Define the output file
output_file="dd_as111_mtgenome_stats.txt"

# Define the directories containing the files
directories=("dd_as111_100X_1000Xsyncmer" "dd_as111_50X_500Xsyncmer" "dd_as111_30X_300Xsyncmer" "dd_as111_100X_500Xsyncmer" "dd_as111_50X_250Xsyncmer" "dd_as111_30X_150Xsyncm$

# Loop through each directory
for dir in "${directories[@]}"; do
    echo "Processing directory: $dir" >> "$output_file"

    # Enter the directory
    cd "$dir" || { echo "Failed to enter directory $dir"; exit 1; }

    # Loop through each file in the directory
    for file in *.mito.ctg.fasta; do
        echo "Processing file: $file" >> "../$output_file"

        # Run grep command and redirect output to the output file
        grep ">" "$file" >> "../$output_file"

        # Add a line between each file
        echo "-----------------------------------------" >> "../$output_file"

    done

    # Return to the original directory
    cd ..
done
```

```
bash mtgenome_stats.qsh
```

```
Upper end syncmer threshold (nu cvg * 10)
-----------------------------------------
-----------------------------------------
Processing directory: dd_as111_100X_1000Xsyncmer
Processing file: dd_100X_oatk.mito.ctg.fasta
>ctg000001l     length=37486 wlength=42771526.0 nv=1 circular=false path=u2-
>ctg000002l     length=35038 wlength=37841040.0 nv=1 circular=false path=u1-
>ctg000003l     length=21713 wlength=23471753.0 nv=1 circular=false path=u4-
Total genome length: 94237
-----------------------------------------
Processing directory: dd_as111_50X_500Xsyncmer
Processing file: dd_50X_oatk.mito.ctg.fasta
>ctg000001l     length=31219 wlength=18825057.0 nv=1 circular=false path=u1-
>ctg000002l     length=20122 wlength=11187832.0 nv=1 circular=false path=u3-
Total genome length: 51341
-----------------------------------------
Processing directory: dd_as111_30X_300Xsyncmer
Processing file: dd_30X_oatk.mito.ctg.fasta
>ctg000001l     length=36030 wlength=13078890.0 nv=1 circular=false path=u0-
>ctg000002l     length=23603 wlength=7907005.0 nv=1 circular=false path=u3-
Total genome length: 59633
-----------------------------------------

Lower end syncmer threshold (nu cvg * 5)
-----------------------------------------
-----------------------------------------
Processing directory: dd_as111_100X_500Xsyncmer
Processing file: dd_100X_oatk.mito.ctg.fasta
>ctg000001c     length=232813 wlength=259120869.0 nv=1 circular=true path=u3-
Total genome length: 232813
-----------------------------------------
Processing directory: dd_as111_50X_250Xsyncmer
Processing file: dd_50X_oatk.mito.ctg.fasta
>ctg000001c     length=232813 wlength=128978402.0 nv=1 circular=true path=u3-
Total genome length: 232813
-----------------------------------------
Processing directory: dd_as111_30X_150Xsyncmer
Processing file: dd_30X_oatk.mito.ctg.fasta
>ctg000001c     length=232813 wlength=77759542.0 nv=1 circular=true path=u3-
Total genome length: 232813
-----------------------------------------
```

I did `diff` on all three assemblies that were the same size in order to see if there were any differences in the actual sequences, but there were no differences. I will move forward with using the assembly for 100X since that's the assembly I'm using for the nuclear genome-just for consistency.
```
# 100X vs 50X
diff dd_as111_100X_500Xsyncmer/*.mito.ctg.fasta dd_as111_50X_250Xsyncmer/*.mito.ctg.fasta
# 100X vs 30X
diff dd_as111_100X_500Xsyncmer/*.mito.ctg.fasta dd_as111_30X_150Xsyncmer/*.mito.ctg.fasta
# 50X vs 30X
diff dd_as111_50X_250Xsyncmer/*.mito.ctg.fasta dd_as111_30X_150Xsyncmer/*.mito.ctg.fasta
```
* This is an example of the output I got for all three. The only difference is the naming convention of the headers-not the actual sequences.
```
< >ctg000001c	length=232813 wlength=128978402.0 nv=1 circular=true path=u3-
---
> >ctg000001c	length=232813 wlength=77759542.0 nv=1 circular=true path=u3-
```

## Mitogenome Annotations using GESeq2 via Chlorobox

* website: `https://chlorobox.mpimp-golm.mpg.de/geseq.html`
This website allows you to upload an assembly and perform annotations based on specified parameters, which are listed below.
* Input assembly: `dd_100X_oatk.mito.ctg.fasta` with "circular box checked"
* Sequence source: mitochondrial
* Annotation revision: keep best annotations only
* Protein search identity: 25
* rRNA, tRNA, DNA search identity: 85
* Annotate: check boxes for CDS, tRNA, rRNA
* Both options checked for "ignore genes annotated as locus tag" & "ignore genes annotated as ORFs"
* tRNAscan-SE v2.0.7: sequence source = organelle tRNAs, genetic code = universal, cut-off score for reporting tRNAs = 15
* BLAT reference sequences: 3rd party references = Chrysoporthe austroafricana, Chrysoporthe cubensis, Chrysoporthe deuterocubensis

<img width="629" alt="image" src="https://github.com/user-attachments/assets/62314728-6ee7-4097-812f-7126804eeb1e">

