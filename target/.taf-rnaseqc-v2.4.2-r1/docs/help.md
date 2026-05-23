taf-rnaseqc 2.4.2-r1

TAFFISH wrapper for RNA-SeQC 2.4.2, a command-line RNA-seq quality-control
and read-count metric tool for SAM/BAM/CRAM alignments and collapsed GTF files.

Usage:
  taf-rnaseqc [TAF-APP-OPTION]
  taf-rnaseqc -- [RNASEQC-OPTION...] GTF ALIGNMENT OUTDIR
  taf-rnaseqc rnaseqc [RNASEQC-OPTION...] GTF ALIGNMENT OUTDIR

Wrapper options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Default upstream command:
  rnaseqc

Upstream help and version:
  taf-rnaseqc -- --help
  taf-rnaseqc -- --version
  taf-rnaseqc rnaseqc --help

Command mode:
  Most RNA-SeQC options begin with "-" or "--", so use "--" when passing
  options directly to the default command:

    taf-rnaseqc -- -u -s sample genes.collapsed.gtf sample.bam out
    taf-rnaseqc -- --coverage genes.collapsed.gtf sample.bam out

  Command mode can run the upstream executable explicitly:

    taf-rnaseqc rnaseqc --version

Common workflows:
  taf-rnaseqc -- -u -s sample genes.collapsed.gtf sample.bam sample_qc
  taf-rnaseqc -- -s sample --coverage genes.collapsed.gtf sample.bam sample_qc
  taf-rnaseqc -- -u -s sample --rpkm genes.collapsed.gtf sample.bam sample_qc
  taf-rnaseqc -- -s sample --fasta reference.fa genes.collapsed.gtf sample.cram sample_qc
  taf-rnaseqc -- -s sample --bed exons.bed genes.collapsed.gtf sample.bam sample_qc

Key upstream options:
  -s, --sample              Sample name; default is based on the alignment file
  -u, --unpaired            Allow unpaired reads; required for single-end data
  --coverage                Write per-transcript coverage statistics
  --rpkm                    Write RPKM output instead of TPM output
  --bed FILE                Non-overlapping exon BED for fragment-size sampling
  --fasta FILE              Local reference FASTA/FASTQ for CRAM parsing
  --stranded RF|FR          Enable strand-specific metrics
  --mapping-quality N       Minimum mapping quality for coverage counts
  --legacy                  Use RNA-SeQC 1.1.9-compatible counting rules

Output:
  Upstream creates the output directory and writes files such as:
    sample.metrics.tsv
    sample.gene_reads.gct
    sample.gene_tpm.gct or sample.gene_rpkm.gct
    sample.exon_reads.gct
    sample.gene_fragments.gct
    sample.coverage.tsv, when --coverage is supplied
    sample.fragmentSizes.txt, when fragment-size sampling is used

Platform:
  This image packages the official upstream Linux static binary, which is
  x86-64. Native platform is linux/amd64 only. The wrapper embeds Docker and
  Podman --platform linux/amd64 so arm64 hosts may use amd64 emulation.

Boundaries:
  - The GTF must be collapsed according to RNA-SeQC requirements.
  - Reference FASTA files, collapsed annotations, exon BED files, and cohort
    resources are not bundled.
  - The upstream Python visualization utilities are not bundled in this lean
    command image.
  - The packaged rnaseqc command does not require samtools, Python, R, or Java.

Container:
  image: ghcr.io/taffish/rnaseqc:2.4.2-r1

Upstream:
  project: RNA-SeQC
  source: https://github.com/getzlab/rnaseqc
  release: v2.4.2
  license: BSD-3-Clause
  citation: Graubert et al. 2021, DOI 10.1093/bioinformatics/btab135
