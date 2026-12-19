# Oxford Nanopore Genomic and Epigenomic Variation Analysis Pipeline

## Overview

This Snakemake workflow analyzes Oxford Nanopore Technologies (ONT) whole genome sequencing data, covering genomic and epigenomic variation. It takes pre-basecalled BAM files as input (basecalling is handled by a separate pipeline, [basecalling_ont](https://github.com/villena-francis/basecalling_ont)) and performs alignment, methylation analysis, and structural variant detection.
> This pipeline is based on the workflow originally developed by [@tdido](https://github.com/tdido) in [cnio-bu/myeloma-epi-sv](https://github.com/cnio-bu/myeloma-epi-sv).

## Features

- **Quality control**:
  - Read filtering with Samtools
  - Quality assessment with NanoPlot
- **Alignment**: read mapping with Minimap2
- **Methylation**:
  - Pileup with ONT Modkit
  - Visualization with methylartist
- **Small variants**:
  - Germline SNV/indel calling with Clair3
  - Somatic calling in tumor-normal pairs with ClairS
- **Phasing**: variant phasing and read haplotagging with WhatsHap
- **Structural variants**:
  - Germline calling with Sniffles2
  - Germline and somatic calling with Severus
- **Copy number aberrations**: estimation with Wakhan

## Requirements

- Snakemake (≥8.0)
- Conda or Mamba (for environment management)
- Singularity or Apptainer (for container-based rules)

## Installation

1. Clone this repository:
```bash
git clone https://github.com/villena-francis/wgs-variation_ont.git
cd wgs-variation_ont
```
2. Create your config file:
```bash
cp config/config.yaml.example config/config.yaml
```
3. Edit the configuration file to match your environment, data locations, and analysis parameters.

## Configuration

The pipeline is configured through the `config/config.yaml` file, which includes:

- **Reference files**: Paths to genome reference, annotations, and other required files
- **Tool paths**: Locations of external tools like dorado and Clair3 models
- **Analysis parameters**: Quality thresholds and analysis options
- **Samples structure**: Hierarchical organization of samples with associated metadata
- **Resource specifications**: Resource allocation for different workflow steps

See `config/config.yaml.example` for a detailed example of the configuration structure.

## Usage

### Basic Execution

Run the pipeline with:
```bash
snakemake --use-conda --cores <N> -keep-going
```
> `--keep-going` (`-k`) lets Snakemake keep running independent jobs when one fails. This is recommended because the `methylartist_phased` rules can fail on genes with low coverage, which would otherwise stop the whole run.

### Execution with Slurm

For cluster environments using Slurm:
```bash
snakemake --executor slurm -j unlimited --sdm conda --keep-going
```

### Container-based rules (ClairS)

ClairS runs inside a Singularity container, so it needs both Conda and container support. The container also needs to see the directories that hold the input data and results, which you can mount with `--apptainer-args`:

```bash
snakemake --executor slurm -j unlimited --sdm conda apptainer --apptainer-args "-B /path/on/host" --keep-going
```

## Pipeline Steps

1. **Basecalling**: Convert raw POD5 files to BAM format with Dorado, including modified base detection
2. **Quality Filtering**: Filter reads based on quality score
3. **Alignment**: Map reads to reference genome with Minimap2
4. **Quality Control**: Generate QC metrics and reports with NanoPlot
5. **Coverage Analysis**: Generate coverage statistics with Mosdepth and samtools
6. **Methylation Analysis**:
   - Extract methylation information with Modkit
   - Visualize methylation patterns with methylartist
7. **Variant Calling**:
   - SNV/indel detection with Clair3
   - Somatic variant detection with ClairS (for tumor-normal pairs)
   - Germline structural variant detection with Sniffles2
   - Germline/somatic structural variation detection with Severus
8. **Copy Number Aberration Analysis**: Generate haplotype-specific coverage plots with Wakhan

## Output Structure

The pipeline generates results in a hierarchical directory structure:

```
results/
├── minimap2/              # Aligned reads
├── primary/               # Filtered primary alignments
├── nanoplot/              # Quality control reports
├── mosdepth/              # Coverage statistics
├── modkit/                # Methylation data
├── methylartist/          # Methylation visualizations
├── clair3/                # Small variant calls
├── sniffles/              # Structural variant calls
├── severus/               # Tandem repeat expansions
├── clairs/                # Somatic variants
└── wakhan/                # Copy number aberrations
```