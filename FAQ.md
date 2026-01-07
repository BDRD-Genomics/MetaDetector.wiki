# MetaDetector FAQ

## SETUP

### What type of systems can MetaDetector run on?
MetaDetector has been installed and tested on **Linux** systems only.

### What software must be installed prior to installation?
To run MetaDetector, you will need [SLURM](https://slurm.schedmd.com/quickstart_admin.html) and [Mamba](https://conda-forge.org/download/) pre-installed on your system. Additionally, [MEGAN](https://software-ab.cs.uni-tuebingen.de/download/megan7/welcome.html) is needed to visualize the .daa outputs.

## DATA TYPES

### What input formats does MetaDetector support?
MetaDetector allows users to input short reads, long reads, and hybrid datasets (short and long reads) in FASTQ format.

### Where can I find test data?
Test data were selected to exemplify use of both pipelines for two use cases as follows:
-	Case 1, detection of a recently discovered virus from a complex environmental sample: SRA SRR10179613, BioProject ID PRJNA561193, sequence reads generated from RNA extracted from a body swab collected from Eonycteris spelaea (bat 7633EDB/40, collected April 2016) using a NextSeq 500.
-	Case 2, characterization of a hard-to-assemble viral genome using both long and short reads: BioProject ID PRJNA587334, hybrid assembly of mpox virus, both MinION and MiSeq read sets from SRA generated from a patient isolate.

## ANALYSIS

### What outputs are provided?
Primary outputs from MetaDetector are `[SampleName]_contigs.daa` and `[SampleName]_reads.daa` files. These files can be opened with Megan7 and further analysis may be performed there. 

### What sorts of data has MetaDetector been used for?
MetaDetector is useful for varying complexities, ranging from pure viral or bacterial isolates through clinical samples such as nasal swab or serum, as well as complex environmental samples such as homogenized insect. Below are several published examples which utilized MetaDetector as part of the analysis pipeline.
-	Pure Isolates:  https://www.frontiersin.org/journals/microbiology/articles/10.3389/fmicb.2024.1401259/full
-	Clinical swabs: https://pmc.ncbi.nlm.nih.gov/articles/PMC11559571/
-	Environmental specimens: https://www.sciencedirect.com/science/article/pii/S0042682224000138

## MISC

### Who can I contact for assistance?
For technical support, please contact BDRD Reachback Support at usn.detrick.nmrc.mbx.genomics-reach-back@health.mil

