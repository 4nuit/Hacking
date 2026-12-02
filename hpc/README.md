# Prerequisites

- [Prog](../prog)
- [Prog - C](../prog/c_memo/undefined_behaviours/)
- [Linux](../linux)
- [Linux Reverse](../reverse/linux)
- [Network](../network)
- [Hardware](../hardware)

## Doc

### Conferences

- [SuperComputing 2024](https://mega.nz/folder/sbkBwZ4B#F2LgLshStZyBrLeOihhJQg)

### Courses

- https://en.algorithmica.org/hpc/
- https://github.com/heathermiller/dist-prog-book
- https://rayseyfarth.com/asm/pdf/ch16-high-performance.pdf
- https://web.eecs.umich.edu/~mosharaf/Readings/DC-Computer.pdf

### Tutorials

- https://docs.lxp.lu/
- https://hpc-wiki.info/hpc/HPC_Wiki
- https://hpc-tutorials.llnl.gov/
- https://ulhpc-tutorials.readthedocs.io/en/latest/
- https://carpentries-incubator.github.io/hpc-intro/aio/index.html
- https://www.deep-kondah.com/high-performance-gemm-for-deep-learning-from-data-locality-to-microkernels/

![](https://diveintosystems.org/book/C15-Parallel/_images/NewHPCHDAFigure.png)


## High Performance Data Analysis

[machine learning](../machine_learning)

## Distributed Training

- https://blog.eleuther.ai/transformer-math/
- https://kipp.ly/transformer-inference-arithmetic/

## Distributed Inference

- [Running LLMS on HPC: Transformers, Inference & Deployment](https://events.grnet.gr/event/158/timetable/)
- https://docs.lxp.lu/software/module_example/HFInference/
- https://huggingface.co/docs/accelerate/usage_guides/distributed_inference/

## Tools

- https://docs.vllm.ai/en/latest/
- https://stackoverflow.com/questions/20327621/calling-ipython-from-a-virtualenv/

### PyTorch

- https://github.com/Kaixhin/grokking-pytorch
- https://www.aime.info/blog/en/multi-gpu-pytorch-training/


## High Performance Computing

### Architecture of Open Source Applications & Parallel Programming

- https://aosabook.org/en/index.html
- [Data Parallel C++ free ebook](https://link.springer.com/book/10.1007/978-1-4842-9691-2)
- https://github.com/heathermiller/dist-prog-book

### Asynchronous functions

- https://lucumr.pocoo.org/2025/7/26/virtual-threads/
- https://journal.stuffwithstuff.com/2015/02/01/what-color-is-your-function/

#### Guidelines

- https://dubrayn.github.io
- https://dubrayn.github.io/#2
- https://en.algorithmica.org/hpc/
- https://rookiehpc.org/index.html/
- https://maxnilz.com/images/lang/moderncpp/

### Performance

- https://wordsandbuttons.online/challenge_your_performance_intuition_with_cpp_sine.html
- https://wordsandbuttons.online/check_if_your_performance_intuition_still_works_with_cuda.html
- https://github.com/NVIDIA/nccl-tests

#### Laws

- https://en.wikipedia.org/wiki/Roofline_model
- https://github.com/dwmkerr/hacker-laws
- https://www.intel.com/content/www/us/en/docs/advisor/user-guide/2025-1/overview.html

#### Benchmarks

**Compute**

- https://www.netlib.org/benchmark/hpl/ # top500
- https://www.hpcg-benchmark.org/ # memory & communication

**Communication**

- https://docs.nebius.com/slurm-soperator/jobs/examples/nccl-all-reduce # MPI
- https://www.intel.com/content/www/us/en/developer/articles/technical/intel-mpi-benchmarks.html

**Memory**

- https://www.cs.virginia.edu/stream/ref.html
- https://mvapich.cse.ohio-state.edu/benchmarks/ # OSU micro bench for MPI

**AI/ML**

- https://mlcommons.org/benchmarks/training/ # MLPerf Training, measures time to train, scaling, multi-node perf
- https://mlcommons.org/working-groups/benchmarks/inference/
- https://insujang.github.io/2024-01-07/llm-inference-continuous-batching-and-pagedattention/
- https://www.deepspeed.ai/
- https://github.com/NVIDIA/Megatron-LM # MFU / FLOP utilization

#### Hardware validation

```bash
# Check memory on nodes
sudo su
ssh node0159

## Consider only the allocated Locators (A1-AX,B1-BY,C1-CZ..)
dmidecode | grep -C "No Module" -C 10 | grep Locator
```

- https://developer.nvidia.com/system-management-interface
- https://developer.nvidia.com/dcgm
- https://github.com/akopytov/sysbench # CPU
- https://github.com/axboe/fio # DB
- https://github.com/esnet/iperf # Network

#### IMPI - Platform Management / Bios  

- https://redfish.dmtf.org/redfish/v1
- https://defaultcredentials.org/en/categories/kvm-ipmi
- https://www.intel.com/content/www/us/en/products/docs/servers/ipmi/ipmi-home.html
- http://www.dell.com/support/article/fr/fr/frbsdt1/sln306783/dell-poweredge---what-is-the-default-password-for-idrac-9-and-previous-?lang=en

```bash
curl --proxy socks5h://127.0.0.1:1080 https://10.23.0.170/redfish/v1/Systems/System.Embedded.1 -L -k -u <user>:<pass> | jq .Status
```

### Cluster

- https://slurm.schedmd.com/quickstart.html/
#### Admin

- Automation / Deployment:
	- https://docs.openvoxproject.com/
	- https://www.puppet.com/docs/puppet/7/cheatsheet_core_types.html
	- https://stephane-robert.info/docs/infra-as-code/gestion-de-configuration/puppet
	- https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ansible-on-rocky-linux-9
-  Directory:
	- https://www.python-ldap.org/en/python-ldap-3.4.8/
	- https://fusiondirectory-user-manual.readthedocs.io/en/latest/
	- https://www-sop.inria.fr/members/Laurent.Mirtain/ldap-livre.html
	- https://sssd.io/docs/quick-start.html#quick-start-ldap # allows to use LDAP accounts on cluster (OOD)
- Filesystems:
	- https://wiki.lustre.org/images/6/64/LustreArchitecture-v4.pdf
	- https://doc.beegfs.io/7.3.2/quick_start_guide/quick_start_guide.html
- Libraries (compiled in storage dedicated fs):
	- https://modules.sourceforge.net/
	- https://lmod.readthedocs.io/en/latest/
	- [How to write shared libraries - Ulrich Drepper](https://www.akkadia.org/drepper/dsohowto.pdf)
- Packages:
	- https://spack.io/about
	- https://docs.easybuild.io/
- Processes:
	- https://slurm.schedmd.com/sacctmgr.html#SECTION_EXAMPLES
	- https://slurm.schedmd.com/sinfo.html#SECTION_NODE-STATE-CODES
	- https://github.com/ubccr/hpc-toolset-tutorial


```bash
## View accounts
scontrol show partitions

## View quotas 
USER=$USER squota

## View down nodes
sinfo -M <cluster1,cluster2> -R
sinfo -R | awk "NR==1 {print $NF; next} {print $NF}" | sort -V
for e in $(seq 150 180); do ssh "node 00$e"; done

## Power Up nodes
scontrol show node node001
sudo scontrol update NodeName=node001 State=RESUME
sudo scontrol update NodeName=node[001-005] State=POWER_UP
```

```bash
# SLURM resources management
sacctmgr add account <user_test> parent=<support_account_qos>

sacctmgr show cluster format=Cluster,ControlHost,ControlPort,RPC
sacctmgr show account <support_acc> withassoc
sacctmgr show user <login> withassoc

## Users and Associations
sacctmgr <create|list|modify|delete> <cluster,account,user|associations,transactions|user|user,cluster>

sacctmgr list associations cluster=<cluster> format=Account,User,Fairshare tree withd
sacctmgr list transactions Action="Add Users" Start=03/11-09:30:00 format=Where,Time

## Hour allocations
sacctmgr -n -P show assoc where cluster=<cluster> account=<support_acc> user= format=Account,GrpCPUMins

sacctmgr modify account where name=<login> cluster=<cluster> set GrpCPUMins=<value>
### -1: remove the limit
### 120 000 000 min: 200 000 h

sreport -M <cluster> -t hours cluster AccountUtilizationByUser Accounts=<support_acc> Start=2026-11-04 End=now

## QOS: Duration & Resources limits
sacctmgr <add|modify|delete> qos
sacctmgr show qos format=Name%30,Priority,MaxWall,MaxTRESPerJob,MaxTRESPerUser,MaxJobsPerUser,Flags

## /etc/slurm/cluster.d/slurm.conf
#ClusterName=
#ControlMachine=
#SlurmUSer=
#SlurmctldPort=
# Timing, Jobs Priority, Accounting, Logging options
# Compute Nodes
# Nodename=node00XX,node00[50-55],..., Procs= Sockets= CoresPerSocket= ThreadsPerCore= RealMemory= State=UNKNOWN
# PartitionName=DEFAULT Nodes=ALL Default=NO MazTime=15-0 State=UP OverSubscribe=FORCE:1 PreemptMode=suspend
# PartitionName=hi PriorityTier=2 AllowQos=cluster_hi
# PartitionName=def PriorityTier=1 AllowQos=cluster_def
# PartitionName=low PriorityTier=0 AllowQos=cluster_low, MaxTime=Infinite

scontrol reconfigure
```

```bash
# BeegFS
beegfs-df
beegfs-net
beegfs-check-servers

beegfs-ctl --getquota --uid --all
beegfs-ctl --getquota --uid "$USER"
beegfs-ctl --getquota --gid "$(id --group)"
for group in $(id --groups); do beegfs-ctl --getquota --gid "$group"; done
```

```bash
# Spack

## Venv
spack env create my-hpc-env
spack env activate my-hpc-env
spack env deactivate my-hpc-env
spack env rm my-hpc-env

## Find installed and new packages
spack find -l # installed globally
spack find -e my-hpc-env find # installed in venv
spack list | grep mpi # available
spack versions openmpi
spack audit packages

## Dependancies
spack remove hdf5
spack add hdf5@1.14 %gcc@15 ^mpich %gcc@14
spack concretize
spack spec hdf5 +mpi
spack spec hdf5 -mpi
spack install

## Install packages
spack install hdf5@1.14 %gcc@15 ^mpich %gcc@14
spack info hdf5
spack location -i hdf5

## Configuration
spack config add modules:default:enable:[lmod]
spack config get # spack.yaml, spack.lock

## Clean
spack config add config:build_stage:$HOME/spack-stage
spack clean -s
spack clean -d
```

#### User

- https://github.com/fasrc/User_Codes
- https://github.com/NVIDIA/cuda-samples
- https://github.com/romain-jacotin/cuda
- https://thomaswiemann.com/Cluster-Computing-with-VS-Code
- https://en.wikipedia.org/wiki/Apache_Spark # Distributed Computing, Horizontal Scaling &Fault tolerant
- https://stanford.edu/~rezab/sparkclass/slides/itas_workshop.pdf
- https://curc.readthedocs.io/en/latest/running-jobs/slurm-commands.html#analyzing-past-jobs-with-sacct

```bash
ssh -J <login>@gateway login@cluster
echo -ne <pubkey> >> ~/.ssh/authorized_keys 

# Get a shell on a compute node (interactive ^ script) for 1 hour
## -M = --cluster: specify cluster if several available 
salloc -t 01:00:00 -J <job_name> -M <cluster> --partition=<name> --qos=<account_priority_on_cluster> --account=<support_acc> --nodes=<number of nodes> --ntasks-per-node=<tasks per processes> srun --pty /bin/bash

srun -n <tasks> <binary>
mpirun -np <tasks> <binary>

# Alternatively run a script from the login node
sbatch job.sh 
##!/bin/bash -l
## --time
## --account
## --clusters
## --partition
## --qos
## --nodes
#<module load>
#<compiler>
#<srun>

# stats on the node
ssh node0103
cat /proc/<batch_pid>/io
pstree -ap <batch_pid>
ps --forest -u "$USER" pid,ppid,%cpu,%mem,rss,stat,wchan:20,etime,cmd
watch -n 10 'ps -p <batch_pid,python_script_pid> pid,ppid,%cpu,%mem,rss,vsz,etime,cmd'

# get job information / status
sacct -M <cluster> -j <jobid>
squeue -M <cluster> -j <jobid>
scontrol -M <cluster> show job <jobid> 

# hold and release job
scontrol -M <cluster> hold <jobid>
scontrol -M <cluster> release <jobid>

# cancel job
scancel -M <cluster> <jobid>

# check completed jobs 
#nodelist to get the nodes
sacct -e # / sacct --helpformat
sacct -M <cluster> -a -S2025-01-01-7:00 -E2025-01-01-23:00 -X -o account,jobid,start,end,state,nodelist
```

### OS

- https://cpu.land/
- https://pages.cs.wisc.edu/~remzi/OSTEP/
- https://people.eecs.berkeley.edu/~matei/papers/2011/hotcloud_datacenter_os.pdf
- https://csc-knu.github.io/sys-prog/books/Andrew%20S.%20Tanenbaum%20-%20Modern%20Operating%20Systems.pdf
- [M.Perache - ARSE Mem Alloc + Ordonnancement](https://drive.google.com/drive/folders/16FnbMmbfreb2SJX0px-5ce5KFq0Pjd1M)
- https://blog.silentsignal.eu/2022/09/05/simple-ibm-i-as-400-hacking/

#### Memory (MMIO,DMA,TLP)

- [What every programmer should know about memory - lwn.net](https://lwn.net/Articles/250967/)
- https://ctf.re/kernel/pcie/tutorial/dma/mmio/tlp/2024/03/26/pcie-part-2/


### 1°) Symmetric Multi Processing - Shared memory

- https://docs.kernel.org/kernel-hacking/false-sharing.html#what-is-false-sharing
- https://developer.codeplay.com/products/oneapi/nvidia/2025.0.0/guides/performance/common-optimizations

| Aspect              | **OpenMP**                                    | **SYCL**                                    | **CUDA**                                   |
|---------------------|-----------------------------------------------|---------------------------------------------|--------------------------------------------|
| **Programming Style** | Directive-based (`#pragma omp`)             | C++ API with lambdas for kernels            | Explicit C/C++ APIs for kernel programming |
| **Primary Focus**     | Shared memory, multi-threading (SMP/CPU)    | Heterogeneous systems (GPU, CPU, FPGAs)     | GPU computing                              |
| **Data Parallelism**  | `#pragma omp parallel for`, `shared`         | `parallel_for` for distributed computation  | Grid-Block-Thread hierarchy with `__global__` kernels |
| **Task Parallelism**  | `#pragma omp task`, `#pragma omp single`     | `single_task`, task graphs with queues      | Streams and events for overlapping kernels |
| **Portability**       | SMP systems primarily                       | Multi-device, heterogeneous systems         | GPU-specific; some portability via CUDA-aware frameworks like HIP |
| **Memory Model**      | Shared memory                               | Explicit device memory management           | Explicit device, shared, and global memory management |


#### MapReduce

- https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf
- [The Kokkos Lectures - module1](https://youtube.com/playlist?list=PLqtSvL1MDrdFgDYpITs7aQAH9vkrs6TOF)

```c
double totalIntegral = 0;
#pragma omp parallel for reduction(+:totalIntegral)
for (int64_t i = 0; i < numberOfIntervals; ++i){
	totalIntegral += function(...);
}
```

![](./images/kokkos_openmp_reduction.png)

#### CPU (Pthread / OpenMP)

`1 CPU = sockets x cores` 

- Personal computer  ~ 1 x (2 or 4 cores) 
- HPC supercalulator ~ 2 x (32 or 64 cores) (per CPU/node)
- https://www.yanismansour.com/articles/20210723-Threads-VS-Forks-C++

ex with 200 nodes: 2CPU/node, with 2 sockets, 64 cores each => 400 CPU, 128 cores/node

![](https://diveintosystems.org/book/C5-Arch/_images/multicore.png)

- https://gitlab.com/perache.marc/pbt_mpp
- https://www.openmp.org/wp-content/uploads/SC19-Ruud-SpeedUp.pdf
- https://sites.cs.ucsb.edu/~tyang/class/240a16w/slides/lectureOpenMP.pdf
- [The Scalable Commutativity Rule: Designing Scalable Software for MultiCore Processors](https://dl.acm.org/doi/pdf/10.1145/2699681)
- https://web.archive.org/web/20120120160334/http://www.ibm.com/developerworks/library/l-linux-smp/
- https://doc.lagout.org/programmation/Programmation%20Parallele%20et%20Distribuee.pdf
- https://doc.lagout.org/programmation/unix/Programmation%20Parallele%20et%20Distribuee%20OpenMP.pdf

#### GPU (CUDA / OpenCL)

- https://tog.re/articles/gpuland/
- https://web.archive.org/web/20240520150228/https://own2pwn.fr/gpu-intro
- https://stackoverflow.com/questions/50560395/how-to-install-cuda-in-google-colab-gpus
- https://developer.nvidia.com/blog/cuda-refresher-cuda-programming-model/
- https://developer.nvidia.com/blog/easy-introduction-cuda-c-and-c/
- https://www.nvidia.com/docs/IO/116711/sc11-cuda-c-basics.pdf
- https://engineering.purdue.edu/~smidkiff/ece563/NVidiaGPUTeachingToolkit/Mod20OpenCL/3rd-Edition-AppendixA-intro-to-OpenCL.pdf
- https://github.com/gpu-mode/lectures/tree/main?tab=readme-ov-file#lecture-37-introduction-to-sass--gpu-microarchitecture
- https://github.com/tpn/pdfs/blob/master/General-Purpose%20Graphics%20Processor%20Architecture%20(2018).pd

**Nvidia cores**:

- **CUDA cores**
- **Ray tracing cores**
- **Tensor cores**

**Nvidia SMs**:

- https://developer.nvidia.com/dcgm
- https://github.com/NVIDIA/cuda-samples/tree/master/Samples/1_Utilities

```bash
nvidia-smi -q
nvcc --run deviceQuery
dcgmi
```

**Debugging & Profiling GPU apps**

- https://developer.download.nvidia.com/compute/cuda/2_1/cudagdb/CUDA_GDB_User_Manual.pdf
- https://www.linaro.org/blog/debugging-and-profiling-on-the-nvidia-gh200-grace-hopper-superchip/

See the DMA/Memory management, specific for each device (gpu,fpga)

![](https://insujang.github.io/assets/images/170427/gpu_management_model.png)

`1 GPU = sockets x SMs` 

- 1 GPC = 16 SMs (A100); 1 SM ~ 1 CPU core
- A kernel grid is split among a GPU:
	- 1 SM ~ 1 block. 4 TensorCore / SM
	- 1 CUDA Core = 1 thread = 1 register. 16 FP32 (+ 16INT32)/TensorCore => 64 FP32(+64INT32) CUDA CORE /SM; 32 FP64 CUDA Core/SM
	- 1 warp = smallest unit of scheduling/execution (SIMT lockstep) = 32 threads, a fixed hardware constant across NVIDIA GPU generations (independent of block count/size)

- See page 19: [A100 Official doc](https://images.nvidia.com/aem-dam/en-zz/Solutions/data-center/nvidia-ampere-architecture-whitepaper.pdf)

![](https://developer-blogs.nvidia.com/wp-content/uploads/2020/06/kernel-execution-on-gpu-1-625x438.png)

ex with 200 nodes: 4GPU /node, with 4 sockets, 128 SMs each => 800 GPU, 512 SMs/node

![](https://docs.lxp.lu/system/images/ga100-full-gpu-128-sms.png)
![](https://docs.lxp.lu/system/images/ga100-sm.png)

#### FPGA

- https://blog.csdn.net/nav/hardware/fpga
- https://github.com/m3y54m/FPGA-ASIC-Roadmap
- https://www.intel.com/content/www/us/en/docs/programmable/683846/22-4/overview.html
- https://luxprovide.github.io/QuantumFPGA/
- https://docs.lxp.lu/fpga/opencl/pyopencl_ifpgasdk/
- https://nand2mario.github.io/posts/2026/zsst-voodoo/

#### SYCL - Heterogeneous accelerators programming

- https://enccs.github.io/sycl-workshop/
- https://github.khronos.org/SYCL_Reference/
- https://www.intel.com/content/www/us/en/docs/sycl/introduction/latest/index-001.html
- https://cosmos-ctc-cambridge.github.io/sycl-hackathon/
- https://github.com/zjin-lcf/HeCBench/

**Modern C++ required**

- https://en.cppreference.com/w/cpp/language/templates
- https://en.cppreference.com/w/cpp/language/lambda
- https://maxnilz.com/docs/005-lang/moderncpp/001-moderncpp/
- https://openclassrooms.com/fr/courses/7137751-programmez-en-oriente-objet-avec-c/7533236-creez-des-templates

**1API Spec**

- https://oneapi-spec.uxlfoundation.org/specifications/oneapi/v1.3-rev-1/
- https://www.intel.com/content/www/us/en/developer/articles/technical/compiling-sycl-with-different-gpus.html
- https://www.intel.com/content/www/us/en/developer/articles/technical/learn-sycl-in-an-hour-maybe-less.html

### 2°) Distributed (and Hybrid) Programming

#### MPI

- https://docs.kernel.org/infiniband/index.html
- https://www.geeksforgeeks.org/operating-systems/mpi-distributed-computing-made-easy/
- https://researchcomputing.princeton.edu/sites/g/files/toruqf311/files/documents/MPI_tutorial_Fall_Break_2022.pdf
- https://www.cac.cornell.edu/education/training/ParallelMay2012/HybridProgMay2012.pdf

![](https://diveintosystems.org/book/C15-Parallel/_images/SharedNothing.png)
