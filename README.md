# rnaseqc

TAFFISH wrapper for RNA-SeQC 2, a command-line tool for RNA-seq read-count,
coverage, expression, and quality-control metrics from SAM/BAM/CRAM alignments
and a collapsed GTF annotation.

## Package identity

- name: `rnaseqc`
- command: `taf-rnaseqc`
- TAFFISH version: `2.4.2-r1`
- kind: `tool`
- container image: `ghcr.io/taffish/rnaseqc:2.4.2-r1`
- upstream: RNA-SeQC `v2.4.2`
- runtime version: `RNASeQC 2.4.2`
- upstream license: BSD-3-Clause
- native platform: `linux/amd64`

## What is packaged

This app packages the official upstream `rnaseqc.v2.4.2.linux.gz` release
binary from `getzlab/rnaseqc`. The binary is an x86-64 statically linked Linux
executable. The image also includes the upstream README, metrics documentation,
BSD license, and third-party license notice under `/opt/rnaseqc/share`.

The TAFFISH wrapper embeds `--platform linux/amd64` for Docker and Podman. On
arm64 hosts, Docker or Podman may run this app through amd64 emulation; that is
not native arm64 support. Apptainer use depends on the host being able to run an
amd64 Linux image.

## Usage

```sh
taf-rnaseqc -- --help
taf-rnaseqc -- --version
taf-rnaseqc -- -u -s sample genes.collapsed.gtf sample.bam rnaseqc_out
taf-rnaseqc rnaseqc -u -s sample --coverage genes.collapsed.gtf sample.sam rnaseqc_out
```

`taf-rnaseqc` uses `rnaseqc` as the default upstream command. Most upstream
options begin with `-` or `--`, so the safest direct form is `taf-rnaseqc -- ...`.
Command mode is still available:

```sh
taf-rnaseqc rnaseqc --version
taf-rnaseqc bash -lc 'rnaseqc --help | head'
```

## Common workflows

```sh
# Single-end or otherwise unpaired RNA-seq library
taf-rnaseqc -- -u -s sample genes.collapsed.gtf sample.bam sample_qc

# Paired-end library with per-transcript coverage output
taf-rnaseqc -- -s sample --coverage genes.collapsed.gtf sample.bam sample_qc

# Emit RPKM instead of TPM
taf-rnaseqc -- -u -s sample --rpkm genes.collapsed.gtf sample.bam sample_qc

# CRAM input with an explicit local reference FASTA
taf-rnaseqc -- -s sample --fasta reference.fa genes.collapsed.gtf sample.cram sample_qc

# Fragment-size sampling with a non-overlapping exon BED
taf-rnaseqc -- -s sample --bed exons.bed genes.collapsed.gtf sample.bam sample_qc
```

## Inputs and outputs

RNA-SeQC expects a collapsed GTF in which transcripts do not overlap on the same
strand, and each gene has a single transcript whose transcript id matches the
parent gene id. It is not a transcript quantifier; counts and coverage are
reported for genes and exons according to RNA-SeQC's read assignment rules.

The output directory is created by upstream and normally contains files such as:

- `<sample>.metrics.tsv`
- `<sample>.gene_reads.gct`
- `<sample>.gene_tpm.gct` or `<sample>.gene_rpkm.gct`
- `<sample>.exon_reads.gct`
- `<sample>.gene_fragments.gct`
- `<sample>.coverage.tsv` when `--coverage` is supplied
- `<sample>.fragmentSizes.txt` when fragment-size sampling is used

## Notes and boundaries

- This app packages the official RNA-SeQC command-line binary, not the upstream
  Python visualization utilities. The Python companion module is a separate
  upstream component invoked as `python3 -m rnaseqc`; it is not bundled in this
  lean command image.
- Reference genomes, collapsed annotations, exon BED files, mappability tracks,
  and cohort-level reporting notebooks are not bundled.
- CRAM input should use a local reference FASTA through `--fasta` for
  reproducible runs.
- The upstream binary is statically linked and self-contained; no samtools,
  Python, R, or Java runtime is required for the packaged command.
- `--unpaired` is required for single-end libraries.
- Existing output directories may be overwritten or reused according to upstream
  behavior; choose a fresh output directory for reproducible runs.

## Upstream

- source: <https://github.com/getzlab/rnaseqc>
- release: <https://github.com/getzlab/rnaseqc/releases/tag/v2.4.2>
- packaged binary: <https://github.com/getzlab/rnaseqc/releases/download/v2.4.2/rnaseqc.v2.4.2.linux.gz>
- citation: Graubert et al. 2021, RNA-SeQC 2: efficient RNA-seq quality control and quantification for large cohorts
- DOI: `10.1093/bioinformatics/btab135`
- PMID: `33677499`
