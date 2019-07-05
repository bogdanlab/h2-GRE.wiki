h2-GRE requires the inverse LD matrix for each chromosome. For a small set of SNPs, computing the inverse LD matrix is straightforward; for example, given a genotype matrix in PLINK format,
```python
from pysnptools.snpreader import Bed
import numpy as np
from scipy import linalg

genotype = Bed('/path/to/bfile', count_A1=False).read().val
ld = np.corrcoef(genotype)
inv_ld = linalg.pinv(ld)
```
However, there are typically up to ~60K genotyped SNPs per chromosome and >100K individuals. In order to compute LD in memory, we divide the above into the several steps and parallelize over chunks of SNPs.

The following code computes the LD and inverse LD of a genotype matrix (in PLINK format). We assume the results will be at `ld_dir=./ld`. 

### 1. Computing the mean and standard deviation of each SNP genotype
The mean and standard deviation of each genotype column is needed to standardize the genotype matrix.

```bash
bfile=/path/to/bfile
# change this according to memery
# chunk_size specifies how many SNPs we compute at a time
# when number of individuals = ~350K, setting chunk_size=500 takes up about 8G memory
chunk_size=500 
python gre.py mean-std --bfile=${bfile} --chunk-size=${chunk_size} --ld-dir=./ld
```

### 2. Dividing the LD computations into multiple tasks
Next, we compute the LD matrix which has dimensions number-of-SNPs x number-of-SNPs. 
For example, we can cut the large task of computing a 60k x 60k SNP covariance matrix into 3600 small tasks, each of which computes a 1k x 1k SNP covariance matrix.

```bash
bfile=/path/to/bfile
chunk_size=800
python gre.py cut-ld --bfile=${bfile} --chunk-size=${chunk_size} --ld-dir=./ld
```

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

If you have a computing cluster, you can compute the covariance of each part in parallel. We show how to do this in an SGE-based (Sun Grid Engine) cluster. First, create a shell script `calc_ld.sh` like the following:
```bash
#$ -cwd
#$ -j y
#$ -o ./job_out

bfile=/path/to/bfile
chunk_size=800
python gre.py calc-ld --bfile=${bfile} --part-i=${SGE_TASK_ID} --ld-dir=./ld
```

Then submit.
```bash
part_num=$(wc -l < ./out/part.info)
qsub -t 1-${part_num} -l h_data=16G,h_rt=0:06:00 calc_ld.sh
```

### 3. Computing chromosome-wide inverse LD
We merge the covariance matrices from the previous step to obtain the chromosome-wide LD matrices. First, check if each task is complete. If a task is not complete, check `./out/part.missing` and re-submit these.

For a 60k x 60k covariance matrix, computing the inverse via singular value decomposition (SVD) takes about 60G memory and 4 hours. For a 10k x 10k covariance matrix, this step requires 6G memory and 1 hour. Note that the memory and time complexity are independent of the number of individuals.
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