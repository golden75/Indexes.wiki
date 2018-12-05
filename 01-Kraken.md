Using [kraken 1.0](https://ccb.jhu.edu/software/kraken/) version
manual : [link](http://ccb.jhu.edu/software/kraken/MANUAL.html)

<pre>
#!/bin/bash
#SBATCH --job-name=kraken
#SBATCH -n 1
#SBATCH -N 1
#SBATCH -c 8
#SBATCH --mem=50G
#SBATCH --partition=general
#SBATCH --qos=general
#SBATCH --mail-type=ALL
#SBATCH --mail-user=USER-Email
#SBATCH -o %x_%A.out
#SBATCH -e %x_%A.err

module load kraken/1.0
module load jellyfish/1.1.11
module load perl/5.24.0

DBNAME=bacteria
# step1
kraken-build --download-taxonomy --db $DBNAME</pre>

This will create:
<pre>
├── bacteria
│   └── taxonomy
│       ├── accmap.dlflag
│       ├── citations.dmp
│       ├── delnodes.dmp
│       ├── division.dmp
│       ├── gc.prt
│       ├── gencode.dmp
│       ├── merged.dmp
│       ├── names.dmp
│       ├── nodes.dmp
│       ├── nucl_est.accession2taxid
│       ├── nucl_gb.accession2taxid
│       ├── nucl_gss.accession2taxid
│       ├── nucl_wgs.accession2taxid
│       ├── readme.txt
│       ├── taxdump.dlflag
│       ├── taxdump.tar.gz
│       └── taxdump.untarflag
</pre>

#### step 2
Install a genomic library

<pre>
kraken-build --download-library bacteria --db $DBNAME
</pre>

This will create:
<pre>
bacteria/
├── library
│   └── bacteria
│       ├── assembly_summary.txt
│       ├── library.fna
│       ├── manifest.txt
│       ├── prelim_map.txt
│       └── rsync.err
└── taxonomy
    ├── accmap.dlflag
    ├── citations.dmp
    ├── delnodes.dmp
    ├── division.dmp
    ├── gc.prt
    ├── gencode.dmp
    ├── merged.dmp
    ├── names.dmp
    ├── nodes.dmp
    ├── nucl_est.accession2taxid
    ├── nucl_gb.accession2taxid
    ├── nucl_gss.accession2taxid
    ├── nucl_wgs.accession2taxid
    ├── readme.txt
    ├── taxdump.dlflag
    ├── taxdump.tar.gz
    └── taxdump.untarflag
</pre>


Invertibrate:
<pre>
kraken-build --download-taxonomy --db invertebrate

/DB/Kraken/Kraken_1.0/Invertibrate/
├── download_invertibrate.sh
└── invertebrate
    └── taxonomy
        ├── accmap.dlflag
        ├── citations.dmp
        ├── delnodes.dmp
        ├── division.dmp
        ├── gc.prt
        ├── gencode.dmp
        ├── merged.dmp
        ├── names.dmp
        ├── nodes.dmp
        ├── nucl_est.accession2taxid
        ├── nucl_gb.accession2taxid
        ├── nucl_gss.accession2taxid
        ├── nucl_wgs.accession2taxid
        ├── readme.txt
        ├── taxdump.dlflag
        ├── taxdump.tar.gz
        └── taxdump.untarflag

 `perl download_invertibrate.sh `
NC_003279.8
NC_003280.10
NC_003281.10
NC_003282.8
NC_003283.11
NC_003284.9
NC_001328.1

invertebrate/
├── library
│   ├── download_invertibrate.sh
│   └── invertebrate
│       ├── assembly_summary.txt
│       └── GCF_000002985.6_WBcel235_genomic.tax.fna
</pre>

Then ran
<pre>
module load kraken/1.0
module load jellyfish/1.1.11
module load perl/5.24.0

kraken-build -db invertebrate --build --threads 8 \
       --minimizer-len 13 --jellyfish-hash-size 1400M
</pre>

which creates:
<pre>
├── database.idx
├── database.jdb
├── database.kdb
├── library
│   ├── download_invertibrate.sh
│   └── invertebrate
│       ├── assembly_summary.txt
│       └── GCF_000002985.6_WBcel235_genomic.tax.fna
└── taxonomy
    ├── accmap.dlflag
    ├── citations.dmp
    ├── delnodes.dmp
    ├── division.dmp
    ├── gc.prt
    ├── gencode.dmp
    ├── merged.dmp
    ├── names.dmp
    ├── nodes.dmp
    ├── nucl_est.accession2taxid
    ├── nucl_gb.accession2taxid
    ├── nucl_gss.accession2taxid
    ├── nucl_wgs.accession2taxid
    ├── prelim_map.txt
    ├── readme.txt
    ├── taxdump.dlflag
    ├── taxdump.tar.gz
    └── taxdump.untarflag
</pre>

Clean up the index using
<pre>
kraken-build -db invertebrate --clean
</pre>

which will give:
<pre>
invertebrate/
├── database.idx
├── database.kdb
└── taxonomy
    ├── names.dmp
    └── nodes.dmp
</pre>


Downloading genomes using `ncbi-genome-download`

<pre>
ncbi-genome-download -l complete -F fasta -v invertebrate
</pre>

unzip
<pre>
find ./ -name "*.fna.gz" -exec gunzip -v {} \;
</pre>
