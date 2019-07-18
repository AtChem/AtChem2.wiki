Atchem2 can be used on a High Performance Computing (HPC) system. Check the local documentation or ask the HPC system administrator for information on the modules that need to be loaded to [[install|How-to-install-AtChem2]] and [[compile|How-to-compile-AtChem2]] AtChem2.

Typically, a job scheduler is used to allocate computing resources on HPC systems, which requires a **submission script** to submit the AtChem2 models for execution. The format and the syntax of the submission script depend on the specific software used on the HPC system (check the local documentation).

Some examples of submission scripts are shown below. 

## PBS

```
#PBS -o atchem2.log
#PBS -e atchem2_error.log
#PBS -N base_model_v1
#PBS -l walltime=15:00:00
#PBS -l vmem=10gb
#PBS -m bea
#PBS -l nodes=1:ppn=1

cd ~/AtChem2/

MODELDIR="base_model_v1"

./atchem2 --model=$MODELDIR --shared-lib=$MODELDIR/configuration/mechanism.so
```
