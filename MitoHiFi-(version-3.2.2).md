# MitoHiFi
* Documentation: [https://github.com/marcelauliano/MitoHiFi](https://github.com/marcelauliano/MitoHiFi)
* MitoHiFi was developed to assemble the mitogenomes for a wide range of species in the Darwin Tree of Life Project (DToL). This documentation below is for the mitogenome assembly of the ascomycete fungal pathogen of dogwoods, _Discula destructiva_.
* A super helpful YouTube tutorial is avaialble [here](https://youtube.com/watch?v=1NWHC2zkRmg). I highly recommend watching (warning: it's ~2hrs total).

<details><summary> Install MitoHiFi </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/software/mitohifi`
1. Build the singularity image for mitohifi
```
singularity build mitohifi.sif docker://ghcr.io/marcelauliano/mitohifi:master
```
2. Execute the python script within the container to verify installation. 
```
singularity exec mitohifi.sif mitohifi.py
```
* The following should output:
```
usage: MitoHiFi [-h] (-r <reads>.fasta | -c <contigs>.fasta) -f
                <relatedMito>.fasta -g <relatedMito>.gbk -t <THREADS> [-d]
                [-a {animal,plant,fungi}] [-p <PERC>] [-m <BLOOM FILTER>]
                [--max-read-len MAX_READ_LEN] [--mitos]
                [--circular-size CIRCULAR_SIZE]
                [--circular-offset CIRCULAR_OFFSET] [-winSize WINSIZE]
                [-covMap COVMAP] [-v] [-o <GENETIC CODE>]
MitoHiFi: error: the following arguments are required: -f, -g, -t
```
</details>
</p>

<details><summary> Find Mitochondrial Reference </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome/mitoHiFi`

In order to run the main mitohifi script, it requires a mitogenome reference in both FASTA and GenBank format. The following script will automatically search through NCBI to find your organism's mitogenome (if available and in the proper formats) or the most closely related one.
1. Run `findMitoReference.py`
```
nano 01_find_mito_reference.qsh
```

```
#!/bin/bash
#SBATCH --job-name=mitohifi_reference
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=2:30:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

outfolder=FindMitoReference_output

singularity exec /lustre/isaac/proj/UTK0032/sniece/software/mitohifi/mitohifi.sif \
        findMitoReference.py \
                --species "Discula destructiva" \
                --outfolder "$outfolder"
                --min_length 50000
```

```
sbatch 01_find_mito_reference.qsh
```
* `--species`: the species for which you are needing to find a reference mitogenome
* `--min_length`: minimum length of reference genomes to search (I search Diaporthales in NCBI Organelle and the range of mitogenome sizes was ~70kb-200kb, so I chose 50kb to be safe.)

A mitogenome for [Diaporthe sojae (NC_073105.1)](https://www.ncbi.nlm.nih.gov/nuccore/NC_073105.1) was identified with a length of 108,865 bp. 

Output Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome/mitoHiFi/FindMitoReference_output`

</details>
</p>

<details><summary> Run MitoHiFi </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome/mitoHiFi`

In order to run the main mitohifi script, it requires a mitogenome in both FASTA and GenBank format. The following script will automatically search through NCBI to find your organism's mitogenome (if available and in the proper formats) or the most closely related one.
1. Make directories to hold each of the 3 downsampled input fastas.
```
mkdir dd_as111_30X
mkdir dd_as111_50X
mkdir dd_as111_100X
```

2. Copy the downsampled fastas into their respective mitohifi directories.
```
cp /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/03_hifiasm/dd_as111_30X.fastq.gz /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome/mitoHiFi/dd_as111_30X
cp /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/03_hifiasm/dd_as111_50X.fastq.gz /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome/mitoHiFi/dd_as111_50X
cp /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_GenomeAssembly/analysis/03_hifiasm/dd_as111_100X.fastq.gz /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome/mitoHiFi/dd_as111_100X
```

3. Run `mitohifi.py`

Directory: `/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome/mitoHiFi`
```
nano 02_run_mitohifi.qsh
```

```
#!/bin/bash
#SBATCH --job-name=run_mitohifi
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=24:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

#hifi_reads=/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome/mitoHiFi/dd_as111_30X/dd_as111_30X.fastq.gz /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome/mitoHiFi/dd_as111_50X/dd_as111_50X.fastq.gz /lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome/mitoHiFi/dd_as111_100X/dd_as111_100X.fastq.gz
ref_mitogenome_fasta=/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome/mitoHiFi/FindMitoReference_output/NC_073105.1.fasta
ref_mitogenome_gb=/lustre/isaac/proj/UTK0032/sniece/DisculaDestructiva_mtgenome/mitoHiFi/FindMitoReference_output/NC_073105.1.gb

for dir in dd_as111*
do
    for file in *fastq.gz
    do
      	singularity exec /lustre/isaac/proj/UTK0032/sniece/software/mitohifi/mitohifi.sif \
            mitohifi.py \
                -r $dir/$file \
                -f $ref_mitogenome_fasta \
                -g $ref_mitogenome_gb \
                -t 30 \
                -o 1 \
                -a fungi
    done
done
```

```
sbatch 02_run_mitohifi.qsh
```
* `-r`: hifi reads (you can also run mitohifi from mitochondrial contigs (`-c`))
* `-f`: reference mitogenome in FASTA format
* `-g`: reference mitogenome in GenBank format
* `-t`: threads
* `-o`: organism genetic code (for mitogenome annotation)
> * you can find this code by going to [NCBI Taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy) and searching your organism
> * more info about the genetic codes can be found [here](https://www.ncbi.nlm.nih.gov/Taxonomy/Utils/wprintgc.cgi)
* `-a`: animal, plant, or fungi

**MitoHifi will produce a series of folders with the results. The main results will be in your working folder and they are:**

* `final_mitogenome.fasta`: the final mitochondria circularized and rotated to start at tRNA-Phe
* `final_mitogenome.gb`: the final mitochondria annotated in GenBank format
* `final_mitogenome.coverage.png`: the sequencing coverage throughout the final mitogenome
* `final_mitogenome.annotation.png`: the predicted genes throughout the final mitogenome
* `contigs_annotations.png`: annotation plots for all potential contigs
* `coverage_plot.png`: reads coverage plot of filtered reads mapped to all potential contigs
* `contigs_stats.tsv`: containing the statistics of your assembled mitos such as the number of genes, size, whether it was circularized or not, if the sequence has frameshifts and etc...
* `shared_genes.tsv`: show comparison of annotation between close-related mitogenome and all potential contigs assembled

</details>
</p>