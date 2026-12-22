# FEEMS

```sh
"$CONDA_PREFIX/bin/python" run_feems.py
```

---
### Set-up
```sh
conda create -n feems
source activate feems
conda install -c bioconda feems -c conda-forge
```

### Trouble-shooting

I am on a cluster, so below are errors I encountered while resolving the set-up of feems. 

**ModuleNotFoundError: No module named 'pandas_plink'**

I was unable to run feems while the conda environment. I realized that the HPC has an alias associated with python. The script was not using the correct executable:
```sh
# echo "$CONDA_PREFIX"
/home/tecorn/.conda/envs/feems

# which python
alias python='python3'
	/project/cugbf/software/python/3.12.12/bin/python3
```

To fix this I use:

```sh
"$CONDA_PREFIX/bin/python" run_feems.py
# instead of python run_feems.py
```

**ImportError: numpy._core.multiarray failed to import**

The installed version of NumPy is conflicting with other packages. Conda can attempt to resolve the conflicting packages:
```sh
conda install -n feems -c conda-forge -c bioconda \
  "numpy>=2" tskit msprime
```
