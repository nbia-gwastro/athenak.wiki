## Running on Tycho (NBIA) A100s

The top-level AthenaK directory is denoted $athenak, and the relative build directory is denoted $build.

**Configuration and compilation**

```
module load astro
module load cuda/12.8 # compatible with gcc-version <= 14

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

**Example SLURM script**

```
# Add details when we've written a basic one
```