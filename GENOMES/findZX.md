```
snakemake -s workflow/findZX --configfile config.yml --cores 2 -R all -k --use-conda
snakemake -s workflow/findZX -j 15 -R all --use-conda --configfile config.yml --cluster-config cluster.yml --cluster " sbatch -A nodeviper -p nodeviper -t 160:00:00 -n 2"

```
