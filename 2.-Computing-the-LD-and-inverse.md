To estimate heritability with GRE, we need to get the inverse of LD. For a genotype matrix of small size, this task is trivial:
```python
from pysnptools.snpreader import Bed
import numpy as np
from scipy import linalg

genotype = Bed('/path/to/bfile', count_A1=False).read().val
ld = np.corrcoef(genotype)
inv_ld = linalg.pinv(ld)
```
However, since genotype matrix is usually large (e.g. 300K indivudals x 60K SNPs), in order to compute in memory, we divide the above into the several steps.

Below we show computing the inverse of LD for a genotype matrix (in plink format) using the code we provided. We assume the results will be at `ld_dir=./ld`. You can change this to your preferred one. 

## 1. Computing the mean and standard deviation
The mean and standard deviation for each SNP in the population is needed for normalizing the genotype matrix.

```bash
bfile=/path/to/bfile
# change this according to memery
# chunk_size specifies how many SNPs we compute at a time
# when number of individuals = ~350K, setting chunk_size=500 takes up about 8G memory
chunk_size=500 
python gre.py mean-std --bfile=${bfile} --chunk-size=${chunk_size} --ld-dir=./ld
```

## Cutting computing LD matrix into several tasks
Next, we compute the number-of-SNPs x number-of-SNPs LD matrix.
For example, we can cut the big task, computing the 60k x 60k SNP covariance matrix into 3600 small task, each computes the 1k x 1k SNP covariance matrix.

```bash
bfile=/path/to/bfile
chunk_size=800
python gre.py cut-ld --bfile=${bfile} --chunk-size=${chunk_size} --ld-dir=./ld
```

## 2. Computing the part of covariance matrix
Now we compute covariance matrix for each part. You can compute the covariance matrix sequentially as follows:

```bash
bfile=/path/to/bfile
chunk_size=800
part_num=$(wc -l < ./out/part.info)
for part_i in $(seq 1 ${part_num})
do
    python gre.py calc-ld --bfile=${bfile} --part-i=${part_i} --ld-dir=./ld
done
```

If you have a computing clustering, you can compute these in parallel which is way faster. We show how to do this in SGE-based(Sun Grid Engine)  clusters.  you can create a shell script `calc_ld.sh` first like the following:
```bash
#$ -cwd
#$ -j y
#$ -o ./job_out

bfile=/path/to/bfile
chunk_size=800
python gre.py calc-ld --bfile=${bfile} --part-i=${SGE_TASK_ID} --ld-dir=./ld
```

And submit it
```bash
part_num=$(wc -l < ./out/part.info)
qsub -t 1-${part_num} -l h_data=16G,h_rt=0:06:00 calc_ld.sh
```

## 3. Merging parts of the covariance matrix
We merge the covariance matrix from each part into the complete one. First, check if each task is completed. If some task is not complete, check `./out/part.missing` and re-submit these.

For a 60k x 60k covariance, this step takes about 60G memory and 4 hours time. For a 10k x 10k covariance matrix, this step needs 6G memory and 1 hour time. Note that the memory and time complexity is independent of the number of individuals.
```bash
part_num=$(wc -l < ./out/part.info)
if [ -e ./out/part.missing ]; then
    rm ./out/part.missing
fi
for part_i in $(seq 1 $part_num)
do
    if [ ! -e ./out/part_${part_i}.npy ]; then
        echo ${part_i} >> ./out/part.missing
    fi
done

if [ -e ./out/part.missing ]
then
    echo "the following parts are missing, please rerun calc_ld.sh`
else
    bfile=/path/to/bfile
    python gre.py merge-ld --bfile=${bfile} --ld-dir=./ld
fi
```