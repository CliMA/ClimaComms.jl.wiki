Version `0.6` of `ClimaComms.jl` brings an exiciting feature: `CUDA` and `MPI` are now optional. 

There are two main benefits to this:
1. *Reduced dependency tree for all the downstream dependencies.* Downstream packages no longer have to depend on `CUDA` and `MPI` (and their tens of additional dependencies) to work. This is particularly useful for environments where `CUDA` and `MPI` do not make sense, e.g., on machines without NVidia graphic cards, or GitHub Action runners. This will speed up instantiation and in general prune the dependency tree.
2. *Established a more robust notion of backend.* `ClimaComms.jl` is intended to provide shared infrastructure to work across different computing environments (e.g. GPUs/CPUs, single-threaded vs multi-threaded) and downstream packages should not have to explicitely call MPI/CUDA/... (for as much as it is reasonable). Moving `CUDA` and `MPI` to extensions reinforces this idea. (For example, in the future, someone might want to add `ROCm` as additional backend.)

### Changes required

### Default device/context

In version `0.6`, we establish that device and context selection is primarily done through environment variables.
For the context, the variable `CLIMACOMMS_CONTEXT` determines whether to run with MPI. **Set `CLIMACOMMS_CONTEXT="MPI"`** to run with MPI. 
For the device, the variable `CLIMACOMMS_DEVICE` determines whether to use CPU (single or multiple threads) or CUDA. **Set `CLIMACOMMS_DEVICE="CUDA"`** to run with CUDA. `ClimaComms.jl` will no longer assume you want to run on GPU if a GPU is found. Instead, `ClimaComms.jl` will assume that you want to run on the CPU unless told otherwise. 

> :warning: **IMPORTANT**: Make sure to update your buildkite scripts to add explicitely the context and the device

For example
```diff
      - label: "Unit: distributed cuda spaces"
        key: "gpu_distributed_extruded_cuda_spaces"
        command:
          - "srun julia --color=yes --check-bounds=yes --project=test test/Spaces/distributed_cuda/space_construction.jl CUDA"
+       env:
+         CLIMACOMMS_DEVICE: CUDA
+         CLIMACOMMS_CONTEXT: MPI
        agents:
          slurm_gpus_per_task: 1
          slurm_ntasks: 3
```

### Dependency on CUDA and MPI

As mentioned, one of the main reasons to move CUDA and MPI to extensions is to remove them from the dependency tree. **It is now users' responsability to install `CUDA.jl` and `MPI.jl` and import them.

`ClimaComms` now offers a macro, `ClimaComms.@import_required_backends` to help with loading the required pacakges. `ClimaComms.@import_required_backends` reads the environment variables `CLIMACOMMS_CONTEXT` and `CLIMACOMMS_DEVICE` and determines if `CUDA.jl`/`MPI.jl` have to be loaded or not. If something has to be loaded, the macro will try to do so. `CUDA.jl` and `MPI.jl` have to be in the environment to be loaded.

A simple way to use this macro is

```julia
@static pkgversion(ClimaComms) >= v"0.6" && ClimaComms.@import_required_backends
```

> :warning: **IMPORTANT**: The macro `ClimaComms.@import_required_backends` should only be called in driver scripts (e.g. in `tests`). Make sure you know what you are doing if you are adding it to a file in `/src`.

Make sure you remove direct dependencies on `CUDA` and `MPI` from the checked `Manifest.toml` files and add instruction to warn your users that they should obtain `CUDA.jl` and `MPI.jl` independently. 

For buildkite, a good strategy might be to consolidate all the environments, as in this [ClimaCore PR](https://github.com/CliMA/ClimaCore.jl/pull/1696), but ask in the #software-team slack channel if you complex/diverse environments in your project.