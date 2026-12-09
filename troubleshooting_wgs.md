## Help! I think a sample was mislabelled.

If you have plotted your samples and find discrepancies, this could be due to sample mislabelling or similar mistakes. 

Here is what the sample has (likely) gone through already:
1. DNA extraction, library preparation and sequencing
3. Demutiplexing
4. Trimming, concatenating, and aligning reads

So, let's start at the beginning.

---

### Review lab notes
Are there multiple misidentified samples from the same batch/day?

### Review sequencing sample sheet
Are barcodes switched?
Are there many Undetermined reads?

### Rerun bioinformatic steps a-fresh
If all previous checks have been verified, use the raw .fastq files and redo your pipeline. Check intermediary steps in your pipeline(s) for mixups.

### Testing for duplicates, replicates, or kinship

#### Compare sequence content of 2 sequence files
In this situation, I believe a sample was mislabelled. But, I cannot use the header information because the sequences were produced using different methods and libraries. 
To compare the sequence content, I can reduce the DNA sequences into 'sketches' and look at pairwise distances.

```
module load mash

# concatenate R1 and R2 and pipe that output into mash sketch
cat ../../01_trim_galore/CLPT1259/CLPT1259_R1.trim.fq.gz \
  ../../01_trim_galore/CLPT1259/CLPT1259_R2.trim.fq.gz | \
  mash sketch -m 2 -I CLPT1259 -o CLPT1259 -

# mash sketch hifi reads
mash sketch ../../../genome/00_raw/Pegre-CLP3001/WGS/Muscle/2026_03_27_UDel_PacBio_HiFi/Pegre-CLP3001_WGS_muscle_hifi.fastq \
  -I CLP3001 -o CLP3001 -

# compare distances of the sketches
mash dist CLP3001.msh CLPT1259.msh
```



