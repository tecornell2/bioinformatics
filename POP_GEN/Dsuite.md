# Dsuite

The D statistic estimates coalescence between three populations, lineages or species. We can infer gene flow (or incomplete lineage sorting) between these lineages using this calculation, where: D = (ABBA-BABA)/(ABBA+BABA). A positive D-statistics is associated with gene flow between P2 and P3. In contrast, a negative D statistic is due to an excess 'BABA' pattern, which is indicative of gene flow between P1 and P3. 
<p align="center">
<img width="700" alt="image" src="https://github.com/user-attachments/assets/58402731-4e1c-4a2e-88e3-72de05c88c87" />
</p>

The f4 ratio test estimates the proportion of the genome affected by introgression. 

1. **Prepapre  .vcf file**

2. **Run Dsuite**
```sh
Dsuite Dtrios -n wgs89.prune05.maf05.10FMISS.minDP10.maxDP50.GQ20 \
  ../data/wgs89.prune05.maf05.10FMISS.minDP10.maxDP50.GQ20.biallelic.snps.tags.vcf.gz \
  ../data/SETS.txt

# fast program , ran interactively
# output files written to current dir
```

3. **Plot Statistics**

```sh
# download plotting script
# https://github.com/millanek/tutorials/blob/master/analysis_of_introgression_with_snp_data/src/plot_d.rb
chmod +x plot_d.rb

# generate trio order list
cut -f 2 SETS.txt | uniq | head -n 20 > plot_order.txt

# rudy plot_d.rb <sets list> <plot_order> <max Dstat value> <output file name>
ruby ../plot_d.rb SETS_BBAA.txt plot_order.txt 0.2 heatmap_Dstat.svg
```

---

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
