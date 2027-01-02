# RNA-SeQC

RNA-SeQC calculates gene counts, coverage and quality metrics from RNA-seq alignments and a collapsed GTF annotation.

RNA-SeQC is developed by the [RNA-SeQC project](https://github.com/getzlab/rnaseqc). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `rnaseqc` · `2.4.2-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/rnaseqc/2.4.2-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/rnaseqc) and [GHCR](https://github.com/taffish/rnaseqc/pkgs/container/rnaseqc).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

RNA-SeQC 2.4.2 provides `rnaseqc` for read counts, coverage and quality metrics from alignments and a collapsed GTF annotation. Reference files and the companion Python visualization module are separate.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`.

```sh
taf update
taf install rnaseqc 2.4.2-r1
```

## Quick Start

Use single-end alignments in `sample.bam`, a matching collapsed annotation in `genes.collapsed.gtf` and a new `rnaseqc_out/` path.

```sh
taf-rnaseqc-v2.4.2-r1 -- -u -s sample genes.collapsed.gtf sample.bam rnaseqc_out
```

Review `rnaseqc_out/sample.metrics.tsv` and the gene counts in `rnaseqc_out/sample.gene_reads.gct`.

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

### Common workflows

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

### TAFFISH help

```sh
taf-rnaseqc-v2.4.2-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/rnaseqc/2.4.2-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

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

## Technical Details

Release: [v2.4.2-r1](https://github.com/taffish/rnaseqc/tree/v2.4.2-r1) · [Package manifest](https://github.com/taffish/rnaseqc/blob/f7cb96bb1203907d503416bb50fee4123575c03b/taffish.toml) · Image: `ghcr.io/taffish/rnaseqc:2.4.2-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for RNA-SeQC 2, a command-line tool for RNA-seq read-count,
coverage, expression, and quality-control metrics from SAM/BAM/CRAM alignments
and a collapsed GTF annotation.

</details>

<details>
<summary>Package identity</summary>

- name: `rnaseqc`
- command: `taf-rnaseqc`
- TAFFISH version: `2.4.2-r1`
- kind: `tool`
- container image: `ghcr.io/taffish/rnaseqc:2.4.2-r1`
- upstream: RNA-SeQC `v2.4.2`
- runtime version: `RNASeQC 2.4.2`
- upstream license: BSD-3-Clause
- native platform: `linux/amd64`

</details>

<details>
<summary>What is packaged</summary>

This app packages the official upstream `rnaseqc.v2.4.2.linux.gz` release
binary from `getzlab/rnaseqc`. The binary is an x86-64 statically linked Linux
executable. The image also includes the upstream README, metrics documentation,
BSD license, and third-party license notice under `/opt/rnaseqc/share`.

The TAFFISH wrapper embeds `--platform linux/amd64` for Docker and Podman. On
arm64 hosts, Docker or Podman may run this app through amd64 emulation; that is
not native arm64 support. Apptainer use depends on the host being able to run an
amd64 Linux image.

</details>

<details>
<summary>Notes and boundaries</summary>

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

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: BSD-3-Clause.

### Upstream

- source: <https://github.com/getzlab/rnaseqc>
- release: <https://github.com/getzlab/rnaseqc/releases/tag/v2.4.2>
- packaged binary: <https://github.com/getzlab/rnaseqc/releases/download/v2.4.2/rnaseqc.v2.4.2.linux.gz>
- citation: Graubert et al. 2021, RNA-SeQC 2: efficient RNA-seq quality control and quantification for large cohorts
- DOI: `10.1093/bioinformatics/btab135`
- PMID: `33677499`

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
