# Dsuite

1. **Prepapre  .vcf file**

2. **Run Dsuite**
```sh
Dsuite Dtrios -n wgs89.prune05.maf05.10FMISS.minDP10.maxDP50.GQ20 \
  ../data/wgs89.prune05.maf05.10FMISS.minDP10.maxDP50.GQ20.biallelic.snps.tags.vcf.gz \
  ../data/SETS.txt

# fast program , ran interactively
# output files written to current dir
```

### Set-up
Following Installation instructions from GitHub documentation:
```sh
git clone https://github.com/millanek/Dsuite.git
cd Dsuite
make
```

Documentation: 
https://github.com/millanek/Dsuite
https://github.com/millanek/tutorials/tree/master/analysis_of_introgression_with_snp_data
