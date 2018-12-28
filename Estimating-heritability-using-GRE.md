After we get the inverse of the LD, we are ready to apply GRE to the OLS sumstats data. The GRE method requires that the sumstats and LD share the same genotype.

The sumstats should be in similar format as LDSC sumstats and should match the genotype used to compute the LD.

Assume you already have such sumstats, you can apply GRE to your sumstats as follows:
```bash
legend=/u/flashscratch/k/kangchen/typed_ukbb_data/chr22.unrelatedbritishqced.mafhwe.bim
ld_dir=./ld
sumstats=./sumstats/cau_ratio_0.01_hsq_0.1_maf_0.0_ld_0.0_range_0.0_1.0_sim_1.txt
python gre.py estimate --legend=${legend} --ld-dir=${ld_dir} --sumstats=${sumstats}
```

In the above we demonstrate how to apply GRE to the sumstats on one chromosome. This can be easily extended to the genome-wide heritability estimation.