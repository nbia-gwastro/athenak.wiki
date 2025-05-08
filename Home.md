## Running on Tycho (NBIA)

The top-level AthenaK directory is denoted $athenak, and the relative build directory is denoted $build.

**Configuration and compilation** (for A100 nodes)

```
module load astro
module load cuda/12.8 # compatible with gcc-version <= 14
module load inteloneapi/mpi/2021.15 # a CUDA-aware MPI

cmake \
-D Kokkos_ENABLE_CUDA=On \
-D Kokkos_ARCH_AMPERE80=On \
-D CMAKE_CXX_COMPILER=$athenak/kokkos/bin/nvcc_wrapper \
-D Athena_ENABLE_MPI=On \
[-D PROBLEM=<problem>] \
-B $build

cd $build
make -j
```

To run on the H100s change `-D Kokkos_ARCH_AMPERE80=On` to `-D Kokkos_ARCH_HOPPER90=On`.

**Example SLURM script**

```
#!/bin/bash

#SBATCH --job-name test
#SBATCH --partition astro_gpu
#SBATCH --nodes 1
#SBATCH --ntasks-per-node 2
#SBATCH --cpus-per-task 1
#SBATCH --gres=gpu:2
#SBATCH --time 12:00:00

srun -n $SLURM_NTASKS $athenak/$build/src/athena <athena_options>
```