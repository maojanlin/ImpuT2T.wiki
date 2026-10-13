## Installation and demo

### Tested environment

ImpuT2T was tested on Rocky Linux 8.8 with Python 3.11.17,
Snakemake 8.30.0, Conda 26.9.2, RagTag 2.1.0, minimap2 2.31,
SAMtools 1.24 and AGC 3.2.4. Python dependencies were NumPy 2.4.6,
scikit-learn 1.9.1, pysam 0.24.1 and NetworkX 3.6.1. 

```bash
git clone https://github.com/maojanlin/ImpuT2T.git
cd ImpuT2T
mamba create -n imput2t -c conda-forge -c bioconda \
  python=3.11 snakemake=8.30.0 'conda>=24.7.1' ragtag=2.1.0 \
  minimap2=2.31 samtools=1.24 agc=3.2.4 \
  numpy scikit-learn pysam networkx
conda activate imput2t
```

On Rockfish, environment creation with cached packages took approximately
6 minutes, followed by a 20-second Conda update. Installation time varies
with package downloads and filesystem performance. Snakemake 8.30.0
requires Conda >=24.7.1 for this workflow.

### Run the demo

The repository includes small CN1 contig datasets for haplotype 1
chromosome 20 and haplotype 2 chromosome 22.

Prepare the reference data:

```bash
bash database/setup_database.sh --test
```

This command downloads the full reference archives, then extracts the
demo panel. The prepared reference FASTAs used by the demo occupy
approximately 31.7 GB; additional space is needed for downloaded archives.

In `snakemake/config.POP-10.yaml`, set `threads: 4`, then run:

```bash
cd snakemake
snakemake --cores 4 --rerun-incomplete --latency-wait 120 \
  --configfile config.POP-10.yaml
```

The demo completed in approximately 20 minutes on a Rockfish node with
an Intel Xeon Gold 6448Y processor, four allocated CPUs and 16 GB RAM.
Recorded maximum RSS was approximately 10 GiB. This runtime excludes
installation and reference download/extraction.
No GPU or other specialized hardware is required for this demo.

### Expected output

The demo generates these files in `snakemake/output_test/final_genome/`:

- `CN1-test.aggregate.patch.filtered.test-POP-10.fasta`
- `CN1-test.aggregate.patch.filtered.test-POP-10.agp`
- `CN1-test.aggregate.patch.filtered.test-POP-10.edge.log`

In the tested environment, the FASTA contained two patched sequences
totaling 7,861,245 bases. AGP object lengths matched the FASTA sequence
lengths. The complete demo output directory occupied approximately 95 MiB.

### Use your own data

Edit `queries`, `target_chromosomes` and `sample` in
`snakemake/config.yaml`, then run the workflow with that configuration.
See [Configuration](Configuration) for details.
