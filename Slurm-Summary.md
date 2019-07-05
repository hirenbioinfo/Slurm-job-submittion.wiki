# Welcome to the Slurm-job-submittion wiki!

|      | Are           | Cool  |
| ------------- |:-------------:| -----:|
| Submit a batch serial job    |sbatch  | sbatch runscript.sh |
| Run a script or application interactively     | srun      |  run --pty -p test -t 10 --mem 1000 /bin/bash [script or app] |
|Start interactive session  | srun  |srun --pty -p test -t 10 --mem 1000 /bin/bash|
|Kill a job|scancel|scancel 999999|
|View status of your jobs| squeue|squeue -l-u|
|Check current job by id number|sacct|sacct -j 999999|
|show state of nodes and partitions| sinfo|sinfo|
|show state of jobs|smap|smap|

For more information : https://www.rc.fas.harvard.edu/resources/running-jobs/
