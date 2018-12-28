# Computing the LD and its inverse
To estimate heritability with GRE, we need to get the inverse of LD. 
## computing the mean and standard deviation
```bash
bfile=/u/flashscratch/k/kangchen/typed_ukbb_data/chr22.unrelatedbritishqced.mafhwe
chunk_size=500
python gre.py mean-std --bfile=${bfile} --chunk-size=${chunk_size} --ld-dir=./ld
```

## cutting the covariance matrix into several tasks
```bash
bfile=/u/flashscratch/k/kangchen/typed_ukbb_data/chr22.unrelatedbritishqced.mafhwe
chunk_size=800
python gre.py cut-ld --bfile=${bfile} --chunk-size=${chunk_size} --ld-dir=./ld
```

## computing the part of covariance matrix
```bash
bfile=/u/flashscratch/k/kangchen/typed_ukbb_data/chr22.unrelatedbritishqced.mafhwe
chunk_size=800
part_num=$(wc -l < ./out/part.info)

python gre.py calc-ld --bfile=${bfile} --part-i=1 --ld-dir=./ld
```
If you have a computing clustering like Hoffman2, you can create a shell script `calc_ld.sh` first like the following:
```bash
#$ -cwd
#$ -m a
#$ -l h_data=16G,h_rt=0:06:00
#$ -j y
#$ -o ./job_out

export PYTHONNOUSERSITE=True
export PATH=~/anaconda2/bin:$PATH
bfile=/u/flashscratch/k/kangchen/typed_ukbb_data/chr22.unrelatedbritishqced.mafhwe
chunk_size=800
python gre.py calc-ld --bfile=${bfile} --part-i=${SGE_TASK_ID} --ld-dir=./ld
```
And submit it as follows:
```bash
part_num=$(wc -l < ./out/part.info)

qsub -t 1-${part_num} calc_ld.sh
```


## merging parts of the covariance matrix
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
    echo "the following parts are missing, please rerun calc_cov.sh`
else
    bfile=/u/flashscratch/k/kangchen/typed_ukbb_data/chr22.unrelatedbritishqced.mafhwe
    python gre.py merge-ld --bfile=${bfile} --out-dir=./out
fi
```