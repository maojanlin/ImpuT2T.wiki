# Wiki home
Welcome to the Wiki of ImpuT2T pangenome-based patching


## Quick path (testing example with 10 haplotype pangenome)

```bash
git clone https://github.com/maojanlin/ImpuT2T.git
cd ImpuT2T
database/setup_database.sh --test
cd snakemake
snakemake --cores 48 --keep-going --rerun-incomplete --latency-wait 120 \
  --configfile config.POP-10.yaml
```
