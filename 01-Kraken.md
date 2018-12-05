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

# step1
kraken-build --download-taxonomy --db bacteria</pre>
