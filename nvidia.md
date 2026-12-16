# NVIDIA 
- https://www.nvidia.com/en-us/technologies/

# NVIDIA Testing
- NVLink - https://github.com/ObrienlabsDev/blog/issues/234 via https://github.com/NVIDIA/nvbandwidth

# NVIDIA Cloud
- https://brev.nvidia.com/environment/new/public?gpu=H200

# NVIDIA NPN - NVIDIA Partner Network
- incognito browser - https://nvid.nvidia.com/dashboard
- https://github.com/ObrienlabsDev/private/blob/main/partner.md#nvidia
- https://ui.licensing.nvidia.com/software-downloads

# NVIDIA NVAIE
- NVAIE on DGX Spark
- https://docs.nvidia.com/dgx/dgx-spark/nvaie-quickstart.html
- https://enterpriseproductregistration.nvidia.com/?LicType=Eval&ProductFamily=NVAIE_DGX_SPARK
- https://catalog.ngc.nvidia.com/
- 
# NVIDIA NGC
- application hub - https://nvid.nvidia.com/login
- https://org.ngc.nvidia.com/subscriptions
- https://catalog.ngc.nvidia.com/
- https://catalog.ngc.nvidia.com/orgs/nvidia/-/collections/nvidia-ai-enterprise-infra-7/-
- https://catalog.ngc.nvidia.com/orgs/nvidia/runai/collections/run-ai-self-hosted/-?_lr=1

# Nvidia Equipment and Frameworks

## BMC - Baseboard Management Controller
- https://docs.nvidia.com/dgx/dgxh100-user-guide/bmc.html


## BCM - Base Command Manager
(Bright Cluster Manager) - https://developer.nvidia.com/bright-cluster-manager

## CUDA
- Cuda on Ubuntu - https://github.com/ObrienlabsDev/blog/blob/main/ubuntu.md#cuda

## NVIDIA Training
use incognito if you get a session error logging in

two sites

https://www.nvidia.com/en-us/training/academy/my-learning/
and older
https://learn.nvidia.com/my-learning

### 202611
- https://learn.nvidia.com/courses/course-detail?course_id=course-v1:DLI+S-AC-10+V1
- https://www.nvidia.com/en-us/training/academy/course-detail/?id=course%3A15139820
- 


## NVIDIA Brev Cloud
- https://brev.nvidia.com/environment/new/public

## NVIDIA HPC Multi-GPU Multi-Node Clustering
- NVIDIA Collective Communications Library - https://developer.nvidia.com/nccl

## NVIDIA GB200 Arm64 on Google Cloud 
- https://cloud.google.com/blog/products/compute/new-a4x-vms-powered-by-nvidia-gb200-gpus

## NVIDIA GB10 Arm64 DGX Spark CUDA 13 - 10p10e

- https://blogs.nvidia.com/blog/dgx-spark-and-station-open-source-frontier-models/
- The spark is supported on the GPU operator as part of Kai and run:ai - https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/platform-support.html

### LLM Foundation Model Training
- andrej.karpathy Nanochat on NVIDIA DGX Spark GB10 - https://github.com/ObrienlabsDev/foundation-transformer-llm/issues/7

### Specs
- Grace Blackwell GB10 - slimmed down B100/B200
- 200gbps ConnectX-7 QSFP56 quad channel PAC - https://www.nvidia.com/en-us/networking/ethernet-adapters/
- https://docs.nvidia.com/networking/display/connectx7firmwarev28441036/Validated+and+Supported+Cables+and+Switches
-  https://marketplace.nvidia.com/en-us/enterprise/networking/200gbeqsfp56cables/
- https://network.nvidia.com/related-docs/prod_cables/PB_MCP1650-H0xxEyy_200Gbps_QSFP56_DAC.pdf
- https://docs.nvidia.com/mcp1650-h0xxeyy-200gb-s-qsfp56-dac-product-specifications.pdf
- https://www.naddod.com/products/13888.html - ethernet
- https://www.naddod.com/products/13842.html - infiniband
- https://medium.com/@dorangao/connecting-two-dgx-spark-systems-via-200gb-s-roce-network-for-multi-node-gpu-training-50d67d3630a5

- 
### Links
- https://resources.nvidia.com/en-us-dgx-h100/the-blueprint-for-ai-success-ebook/?ncid=pa-srch-goog-418226
- https://github.com/ObrienlabsDev/performance/issues/45
- https://github.com/ObrienlabsDev/machine-learning/issues/47
- https://github.com/ObrienlabsDev/machine-learning/issues/48
- https://github.com/ObrienlabsDev/machine-learning/issues/49
- https://github.com/ObrienlabsDev/blog/blob/main/nvidia.md
- https://github.com/ObrienlabsDev/blog/issues/144
- https://github.com/NVIDIA/dgx-spark-playbooks
- https://blog.exolabs.net/nvidia-dgx-spark
- 
- 20251108
- 202510 https://marketplace.nvidia.com/en-us/developer/dgx-spark
- https://www.canadacomputers.com/en/workstations/279129/nvidia-dgx-spark-ai-mini-pc-940-54242-0000-000-940-54242-0000-000.html?srsltid=AfmBOoqBukUC7jk2tNZSeKghJ-I4_1RjpcxHzvZKQrZ_y6Zv99z1FThQ
- https://www.youtube.com/watch?v=AvgZscNZzYw&t=105s

### nvidia-smi
```
michael@spark-7d19:~$ nvidia-smi
Sun Nov  9 09:26:12 2025       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 580.95.05              Driver Version: 580.95.05      CUDA Version: 13.0     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA GB10                    On  |   0000000F:01:00.0  On |                  N/A |
| N/A   45C    P0             11W /  N/A  | Not Supported          |     10%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A            4174      G   /usr/lib/xorg/Xorg                       84MiB |
|    0   N/A  N/A            4399      G   /usr/bin/gnome-shell                    125MiB |
|    0   N/A  N/A            4761      G   .../7182/usr/lib/firefox/firefox        273MiB |
+-----------------------------------------------------------------------------------------+

@spark-7d19:~$ free
               total        used        free      shared  buff/cache   available
Mem:       125513720     5088412   118621120       20596     2728844   120425308
Swap:       16777212           0    16777212
michael@spark-7d19:~$ lscpu
Architecture:             aarch64
  CPU op-mode(s):         64-bit
  Byte Order:             Little Endian
CPU(s):                   20
  On-line CPU(s) list:    0-19
Vendor ID:                ARM
  Model name:             Cortex-X925
    Model:                1
    Thread(s) per core:   1
    Core(s) per socket:   10
    Socket(s):            1
    Stepping:             r0p1
    CPU(s) scaling MHz:   93%
    CPU max MHz:          4004.0000
    CPU min MHz:          1378.0000
    BogoMIPS:             2000.00
    Flags:                fp asimd evtstrm aes pmull sha1 sha2 crc32 atomics fphp asimdhp cpuid asimdrdm jscvt fcma lrcpc dcpop sha3 sm3 sm4 asimddp sha512 sve asimdfhm dit uscat ilrcpc flagm sb paca pacg dcpodp sve2 sveaes svepmull sv
                          ebitperm svesha3 svesm4 flagm2 frint svei8mm svebf16 i8mm bf16 dgh bti ecv afp wfxt
  Model name:             Cortex-A725
    Model:                1
    Thread(s) per core:   1
    Core(s) per socket:   10
    Socket(s):            1
    Stepping:             r0p1
    CPU(s) scaling MHz:   112%
    CPU max MHz:          2860.0000
    CPU min MHz:          338.0000
    BogoMIPS:             2000.00
    Flags:                fp asimd evtstrm aes pmull sha1 sha2 crc32 atomics fphp asimdhp cpuid asimdrdm jscvt fcma lrcpc dcpop sha3 sm3 sm4 asimddp sha512 sve asimdfhm dit uscat ilrcpc flagm sb paca pacg dcpodp sve2 sveaes svepmull sv
                          ebitperm svesha3 svesm4 flagm2 frint svei8mm svebf16 i8mm bf16 dgh bti ecv afp wfxt
Caches (sum of all):      
  L1d:                    1.3 MiB (20 instances)
  L1i:                    1.3 MiB (20 instances)
  L2:                     25 MiB (20 instances)
  L3:                     24 MiB (2 instances)
NUMA:                     
  NUMA node(s):           1
  NUMA node0 CPU(s):      0-19
Vulnerabilities:          
  Gather data sampling:   Not affected
  Itlb multihit:          Not affected
  L1tf:                   Not affected
  Mds:                    Not affected
  Meltdown:               Not affected
  Mmio stale data:        Not affected
  Reg file data sampling: Not affected
  Retbleed:               Not affected
  Spec rstack overflow:   Not affected
  Spec store bypass:      Mitigation; Speculative Store Bypass disabled via prctl
  Spectre v1:             Mitigation; __user pointer sanitization
  Spectre v2:             Not affected
  Srbds:                  Not affected
  Tsx async abort:        Not affected
```
#### nvidia-smi topo - topology command
This command runs natively only on Linux - see p.270 of CUDA for LLMs by Ell Arledge

##### DGX Spark
```
spark-7d19:~$ nvidia-smi topo -m
        GPU0    CPU Affinity    NUMA Affinity   GPU NUMA ID
GPU0     X      0-19    0               N/A

Legend:
  X    = Self
  SYS  = Connection traversing PCIe as well as the SMP interconnect between NUMA nodes (e.g., QPI/UPI)
  NODE = Connection traversing PCIe as well as the interconnect between PCIe Host Bridges within a NUMA node
  PHB  = Connection traversing PCIe as well as a PCIe Host Bridge (typically the CPU)
  PXB  = Connection traversing multiple PCIe bridges (without traversing the PCIe Host Bridge)
  PIX  = Connection traversing at most a single PCIe bridge
  NV#  = Connection traversing a bonded set of # NVLinks
```

##### Dual RTX-A4500 NVL
- https://github.com/ObrienlabsDev/blog/issues/234
In this case the PCI bus is being used instead of the NVLink 3.0 topology - it used to be connected.  fixing (was not fully seated after a recent pcie cards case adjust)

Note: NVL4 means 4 NVLink channels - not NVLink 4.0 - which is the next generation (Hopper), although Ada is the same generation - all NVLink connectors were removed from professional cards and only occur on data center cards after Ampere.
working now
```
@13900ksd:~$ nvidia-smi topo -m
        GPU0    GPU1    CPU Affinity    NUMA Affinity   GPU NUMA ID
GPU0     X      NV4     0-31    0               N/A
GPU1    NV4      X      0-31    0               N/A

all 8 NVLink channels working
@13900ksd:~$ nvidia-smi nvlink --status
GPU 0: NVIDIA RTX A4500 (UUID: GPU-898f04be-4440-1d50-e748-afe4f4f8abd0)
         Link 0: 14.062 GB/s
         Link 1: 14.062 GB/s
         Link 2: 14.062 GB/s
         Link 3: 14.062 GB/s
GPU 1: NVIDIA RTX A4500 (UUID: GPU-b8cb79ee-a160-41d1-58e1-e6ff54fda49b)
         Link 0: 14.062 GB/s ...

@13900ksd:~$ nvidia-smi nvlink -c
GPU 0: NVIDIA RTX A4500 (UUID: GPU-898f04be-4440-1d50-e748-afe4f4f8abd0)
         Link 0, P2P is supported: true
         Link 0, Access to system memory supported: true
         Link 0, P2P atomics supported: true
         Link 0, System memory atomics supported: true
         Link 0, SLI is supported: true
         Link 0, Link is supported: true ...
         Link 3, Link is supported: true
GPU 1: NVIDIA RTX A4500 (UUID: GPU-b8cb79ee-a160-41d1-58e1-e6ff54fda49b)
         Link 0, P2P is supported: true
         Link 0, Access to system memory supported: true
         Link 0, P2P atomics supported: true
         Link 0, System memory atomics supported: true
         Link 0, SLI is supported: true
         Link 0, Link is supported: true ...
         Link 3, Link is supported: true
```

<img width="2284" height="1139" alt="image" src="https://github.com/user-attachments/assets/8bc3312e-90af-4251-88ef-df2ec5f13caa" />

```
13900ksd:~$ nvidia-smi topo -m
        GPU0    GPU1    CPU Affinity    NUMA Affinity   GPU NUMA ID
GPU0     X      PHB     0-31    0               N/A
GPU1    PHB      X      0-31    0               N/A

Legend:
  X    = Self
  SYS  = Connection traversing PCIe as well as the SMP interconnect between NUMA nodes (e.g., QPI/UPI)
  NODE = Connection traversing PCIe as well as the interconnect between PCIe Host Bridges within a NUMA node
  PHB  = Connection traversing PCIe as well as a PCIe Host Bridge (typically the CPU)
  PXB  = Connection traversing multiple PCIe bridges (without traversing the PCIe Host Bridge)
  PIX  = Connection traversing at most a single PCIe bridge
  NV#  = Connection traversing a bonded set of # NVLinks

check

900ksd:~$ nvidia-smi nvlink --status
GPU 0: NVIDIA RTX A4500 (UUID: GPU-898f04be-4440-1d50-e748-afe4f4f8abd0)
NVML: Unable to retrieve Nvlink information as all links are inActive
GPU 1: NVIDIA RTX A4500 (UUID: GPU-b8cb79ee-a160-41d1-58e1-e6ff54fda49b)
NVML: Unable to retrieve Nvlink information as all links are inActive

Peer to Peer link capability?
ubuntu@13900ksd:~$ nvidia-smi nvlink -c
GPU 0: NVIDIA RTX A4500 (UUID: GPU-898f04be-4440-1d50-e748-afe4f4f8abd0)
GPU 1: NVIDIA RTX A4500 (UUID: GPU-b8cb79ee-a160-41d1-58e1-e6ff54fda49b)

Peer to Peer matrix - NS vs OK
ubuntu@13900ksd:~$ nvidia-smi topo -p2p n
        GPU0    GPU1
 GPU0   X       NS
 GPU1   NS      X

Legend:
  X    = Self
  OK   = Status Ok
  CNS  = Chipset not supported
  GNS  = GPU not supported
  TNS  = Topology not supported
  NS   = Not supported
  U    = Unknown

A read over any path (pci or nvl)
ubuntu@13900ksd:~$ nvidia-smi topo -p2p r
        GPU0    GPU1
 GPU0   X       OK
 GPU1   OK      X

Legend:
  X    = Self
  OK   = Status Ok
  CNS  = Chipset not supported
  GNS  = GPU not supported
  TNS  = Topology not supported
  NS   = Not supported
  U    = Unknown

```

fixed 20261201:1900 - the bottom gpu had an incompletely seated NVLink bridge connection - pushed harder after shutting down the server
Getting full 4x4 8 channel NVlink 3.0 speed of 14 GB/s or 112 GB/s 


Note: NVL4 means 4 NVLink channels - not NVLink 4.0 - which is the next generation (Hopper), although Ada is the same generation - all NVLink connectors were removed from professional cards and only occur on data center cards after Ampere.

see https://github.com/ObrienlabsDev/blog/issues/234
```
ubuntu@13900ksd:~$ nvidia-smi
Wed Dec  2 19:16:53 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 595.99.02              Driver Version: 595.99.02      CUDA Version: 13.2     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA RTX A4500               Off |   00000000:01:00.0 Off |                  Off |
| 30%   34C    P8              8W /  200W |      15MiB /  20470MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+
|   1  NVIDIA RTX A4500               Off |   00000000:02:00.0 Off |                  Off |
| 30%   34C    P8              9W /  200W |      15MiB /  20470MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A            2126      G   /usr/lib/xorg/Xorg                        4MiB |
|    1   N/A  N/A            2126      G   /usr/lib/xorg/Xorg                        4MiB |
+-----------------------------------------------------------------------------------------+

ubuntu@13900ksd:~$ nvidia-smi nvlink --status
GPU 0: NVIDIA RTX A4500 (UUID: GPU-898f04be-4440-1d50-e748-afe4f4f8abd0)
         Link 0: 14.062 GB/s
         Link 1: 14.062 GB/s
         Link 2: 14.062 GB/s
         Link 3: 14.062 GB/s
GPU 1: NVIDIA RTX A4500 (UUID: GPU-b8cb79ee-a160-41d1-58e1-e6ff54fda49b)
         Link 0: 14.062 GB/s
         Link 1: 14.062 GB/s
         Link 2: 14.062 GB/s
         Link 3: 14.062 GB/s

ubuntu@13900ksd:~$ nvidia-smi nvlink -c
GPU 0: NVIDIA RTX A4500 (UUID: GPU-898f04be-4440-1d50-e748-afe4f4f8abd0)
         Link 0, P2P is supported: true
         Link 0, Access to system memory supported: true
         Link 0, P2P atomics supported: true
         Link 0, System memory atomics supported: true
         Link 0, SLI is supported: true
         Link 0, Link is supported: true
         Link 1, P2P is supported: true
         Link 1, Access to system memory supported: true
         Link 1, P2P atomics supported: true
         Link 1, System memory atomics supported: true
         Link 1, SLI is supported: true
         Link 1, Link is supported: true
         Link 2, P2P is supported: true
         Link 2, Access to system memory supported: true
         Link 2, P2P atomics supported: true
         Link 2, System memory atomics supported: true
         Link 2, SLI is supported: true
         Link 2, Link is supported: true
         Link 3, P2P is supported: true
         Link 3, Access to system memory supported: true
         Link 3, P2P atomics supported: true
         Link 3, System memory atomics supported: true
         Link 3, SLI is supported: true
         Link 3, Link is supported: true
GPU 1: NVIDIA RTX A4500 (UUID: GPU-b8cb79ee-a160-41d1-58e1-e6ff54fda49b)
         Link 0, P2P is supported: true
         Link 0, Access to system memory supported: true
         Link 0, P2P atomics supported: true
         Link 0, System memory atomics supported: true
         Link 0, SLI is supported: true
         Link 0, Link is supported: true
         Link 1, P2P is supported: true
         Link 1, Access to system memory supported: true
         Link 1, P2P atomics supported: true
         Link 1, System memory atomics supported: true
         Link 1, SLI is supported: true
         Link 1, Link is supported: true
         Link 2, P2P is supported: true
         Link 2, Access to system memory supported: true
         Link 2, P2P atomics supported: true
         Link 2, System memory atomics supported: true
         Link 2, SLI is supported: true
         Link 2, Link is supported: true
         Link 3, P2P is supported: true
         Link 3, Access to system memory supported: true
         Link 3, P2P atomics supported: true
         Link 3, System memory atomics supported: true
         Link 3, SLI is supported: true
         Link 3, Link is supported: true

ubuntu@13900ksd:~$ nvidia-smi topo -p2p n
        GPU0    GPU1
 GPU0   X       OK
 GPU1   OK      X

Legend:
  X    = Self
  OK   = Status Ok
  CNS  = Chipset not supported
  GNS  = GPU not supported
  TNS  = Topology not supported
  NS   = Not supported
  U    = Unknown
ubuntu@13900ksd:~$ nvidia-smi topo -p2p r
        GPU0    GPU1
 GPU0   X       OK
 GPU1   OK      X

Legend:
  X    = Self
  OK   = Status Ok
  CNS  = Chipset not supported
  GNS  = GPU not supported
  TNS  = Topology not supported
  NS   = Not supported
  U    = Unknown

ubuntu@13900ksd:~$ nvidia-smi topo -m
        GPU0    GPU1    CPU Affinity    NUMA Affinity   GPU NUMA ID
GPU0     X      NV4     0-31    0               N/A
GPU1    NV4      X      0-31    0               N/A

Legend:
  X    = Self
  SYS  = Connection traversing PCIe as well as the SMP interconnect between NUMA nodes (e.g., QPI/UPI)
  NODE = Connection traversing PCIe as well as the interconnect between PCIe Host Bridges within a NUMA node
  PHB  = Connection traversing PCIe as well as a PCIe Host Bridge (typically the CPU)
  PXB  = Connection traversing multiple PCIe bridges (without traversing the PCIe Host Bridge)
  PIX  = Connection traversing at most a single PCIe bridge
  NV#  = Connection traversing a bonded set of # NVLinks

```
### Upgrade Java on NVIDIA DGX Spark
- https://github.com/ObrienlabsDev/blog/issues/144
Install Java 25 with javac over the default 1.8 jre
```
git clone git@github.com:ObrienlabsDev/performance.git

sudo apt install maven

michael@spark-7d19:~$ java -version
openjdk version "1.8.0_462"
OpenJDK Runtime Environment (build 1.8.0_462-8u462-ga~us1-0ubuntu2~24.04.2-b08)
OpenJDK 64-Bit Server VM (build 25.462-b08, mixed mode)

michael@spark-7d19:~/wse_github/ObrienlabsDev/performance/cpu/virtual/multithreaded/128bit/java-benchmark-128-cli$ sudo apt install openjdk-25-jdk-headless
michael@spark-7d19:~/wse_github/ObrienlabsDev/performance/cpu/virtual/multithreaded/128bit/java-benchmark-128-cli$ javac -version
javac 25
michael@spark-7d19:~/wse_github/ObrienlabsDev/performance/cpu/virtual/multithreaded/128bit/java-benchmark-128-cli$ java -version
openjdk version "25" 2025-09-16
OpenJDK Runtime Environment (build 25+36-Ubuntu-124.04.2)
OpenJDK 64-Bit Server VM (build 25+36-Ubuntu-124.04.2, mixed mode, sharing)
```

### PyTorch on GB10 via docker
- https://github.com/ObrienlabsDev/machine-learning/issues/49
```
(venv-t214) michael@spark-7d19:~/wse_github/ObrienlabsDev/machine-learning$ sudo docker pull nvcr.io/nvidia/pytorch:25.09-py3
25.09-py3: Pulling from nvidia/pytorch
cc43ec4c1381: Pull complete 
...
216cdf20f351: Pull complete 
Digest: sha256:f3b4a33fd60d5e0358287bb44d57e91eda45e8f1681fef1bfd6c969371417130
Status: Downloaded newer image for nvcr.io/nvidia/pytorch:25.09-py3
nvcr.io/nvidia/pytorch:25.09-py3
(venv-t214) michael@spark-7d19:~/wse_github/ObrienlabsDev/machine-learning$ sudo docker run --gpus all -it --rm --ipc=host nvcr.io/nvidia/pytorch:25.09-py3
== PyTorch ==
NVIDIA Release 25.09 (build 210907838)
PyTorch Version 2.9.0a0+50eac81
Container image Copyright (c) 2025, NVIDIA CORPORATION & AFFILIATES. All rights reserved.
Copyright (c) 2014-2024 Facebook Inc.

root@c8522e0e1502:/workspace# vi pytorch.py

import torch
import os

print("cpus: ", os.cpu_count())

print("Torch:", torch.__version__)
print("CUDA:", torch.version.cuda)
print("GPU available:", torch.cuda.is_available())
print("GPU:", torch.cuda.get_device_name(0))

root@c8522e0e1502:/workspace# python pytorch.py 
/usr/local/lib/python3.12/dist-packages/torch/cuda/__init__.py:63: FutureWarning: The pynvml package is deprecated. Please install nvidia-ml-py instead. If you did not install pynvml directly, please report this to the maintainers of the package that installed pynvml for you.
  import pynvml  # type: ignore[import]
cpus:  20
Torch: 2.9.0a0+50eac811a6.nv25.09
CUDA: 13.0
GPU available: True
GPU: NVIDIA GB10
```


## CUDA Toolkit and Drivers
### Ubuntu 24
Ubuntu installs a version of CUDA - however nvcc will be 12.0

```
nvidia-smi
Sun Dec  6 23:24:23 2026       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 595.99.02              Driver Version: 595.99.02      CUDA Version: 13.2     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA RTX A4500               Off |   00000000:01:00.0 Off |                  Off |
| 30%   30C    P8              7W /  200W |      15MiB /  20470MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+
|   1  NVIDIA RTX A4500               Off |   00000000:02:00.0 Off |                  Off |
| 30%   32C    P8             17W /  200W |      15MiB /  20470MiB |      0%      Default |
|                                         |                        |                  N/A |

nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2023 NVIDIA Corporation
Built on Fri_Jan__6_16:45:21_PST_2023
Cuda compilation tools, release 12.0, V12.0.140
Build cuda_12.0.r12.0/compiler.32267302_0

lspci | grep -i nvidia
0000:01:00.0 VGA compatible controller: NVIDIA Corporation GA102GL [RTX A4500] (rev a1)
0000:01:00.1 Audio device: NVIDIA Corporation GA102 High Definition Audio Controller (rev a1)
0000:02:00.0 VGA compatible controller: NVIDIA Corporation GA102GL [RTX A4500] (rev a1)
0000:02:00.1 Audio device: NVIDIA Corporation GA102 High Definition Audio Controller (rev a1)

upgrade toolkit

ubuntu@13900ksd:~/wse_github/nvidia/nvbandwidth$ cd /tmp
ubuntu@13900ksd:/tmp$ wget -O cuda-keyring_1.1-1_all.deb \
  https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
--2026-12-06 23:36:28--  https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
Resolving developer.download.nvidia.com (developer.download.nvidia.com)... 23.222.17.231, 23.222.17.229
Connecting to developer.download.nvidia.com (developer.download.nvidia.com)|23.222.17.231|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 4328 (4.2K) [application/x-deb]
Saving to: ‘cuda-keyring_1.1-1_all.deb’

cuda-keyring_1.1-1_all.deb                              100%[============================================================================================================================>]   4.23K  --.-KB/s    in 0s      

2026-12-06 23:36:29 (706 MB/s) - ‘cuda-keyring_1.1-1_all.deb’ saved [4328/4328]

ubuntu@13900ksd:/tmp$ sudo dpkg -i cuda-keyring_1.1-1_all.deb
Selecting previously unselected package cuda-keyring.
(Reading database… 212086 files and directories currently installed.)
Preparing to unpack cuda-keyring_1.1-1_all.deb…
Unpacking cuda-keyring (1.1-1)…
Setting up cuda-keyring (1.1-1)…

ubuntu@13900ksd:/tmp$ sudo apt update
Get:1 http://security.ubuntu.com/ubuntu noble-security InRelease [126 kB]
Hit:2 http://ca.archive.ubuntu.com/ubuntu noble InRelease                                                                                                  
Get:3 https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64  InRelease [1,578 B]                                                      
Get:4 http://ca.archive.ubuntu.com/ubuntu noble-updates InRelease [126 kB]
Hit:5 http://ca.archive.ubuntu.com/ubuntu noble-backports InRelease
Get:6 http://security.ubuntu.com/ubuntu noble-security/universe amd64 Packages [1,258 kB]
Get:7 https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64  Packages [2,159 kB]
Get:8 http://ca.archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages [1,542 kB]    
Get:9 http://ca.archive.ubuntu.com/ubuntu noble-updates/main Translation-en [326 kB]                   
Get:10 http://ca.archive.ubuntu.com/ubuntu noble-updates/restricted amd64 Packages [2,073 kB]
Get:11 http://ca.archive.ubuntu.com/ubuntu noble-updates/restricted Translation-en [471 kB]
Get:12 http://ca.archive.ubuntu.com/ubuntu noble-updates/universe amd64 Packages [1,730 kB]
Fetched 9,813 kB in 1s (7,972 kB/s)                             
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
97 packages can be upgraded. Run 'apt list --upgradable' to see them.
ubuntu@13900ksd:/tmp$ sudo apt install cuda-toolkit-13-2
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  cuda-cccl-13-2 cuda-command-line-tools-13-2 cuda-compiler-13-2 cuda-crt-13-2 cuda-cudart-13-2 cuda-cudart-dev-13-2 cuda-culibos-dev-13-2 cuda-cuobjdump-13-2 cuda-cupti-13-2 cuda-cupti-dev-13-2 cuda-cuxxfilt-13-2
  cuda-documentation-13-2 cuda-driver-dev-13-2 cuda-gdb-13-2 cuda-libraries-13-2 cuda-libraries-dev-13-2 cuda-nsight-13-2 cuda-nsight-compute-13-2 cuda-nsight-systems-13-2 cuda-nvcc-13-2 cuda-nvdisasm-13-2
  cuda-nvml-dev-13-2 cuda-nvprune-13-2 cuda-nvrtc-13-2 cuda-nvrtc-dev-13-2 cuda-nvtx-13-2 cuda-opencl-13-2 cuda-profiler-api-13-2 cuda-sandbox-dev-13-2 cuda-sanitizer-13-2 cuda-tileiras-13-2
  cuda-toolkit-13-2-config-common cuda-toolkit-13-config-common cuda-toolkit-config-common cuda-tools-13-2 cuda-visual-tools-13-2 default-jre default-jre-headless gds-tools-13-2 libcublas-13-2 libcublas-dev-13-2
  libcufft-13-2 libcufft-dev-13-2 libcufile-13-2 libcufile-dev-13-2 libcuobjclient-13-2 libcuobjclient-dev-13-2 libcurand-13-2 libcurand-dev-13-2 libcusolver-13-2 libcusolver-dev-13-2 libcusparse-13-2
  libcusparse-dev-13-2 libnpp-13-2 libnpp-dev-13-2 libnvfatbin-13-2 libnvfatbin-dev-13-2 libnvjitlink-13-2 libnvjitlink-dev-13-2 libnvjpeg-13-2 libnvjpeg-dev-13-2 libnvptxcompiler-13-2 libnvvm-13-2 libxcb-cursor0
  libxcb-xinerama0 libxcb-xinput0 nsight-compute-2026.1.1 nsight-systems-2025.6.3 openjdk-21-jre openjdk-21-jre-headless
Suggested packages:
  fonts-ipafont-gothic fonts-ipafont-mincho fonts-wqy-microhei | fonts-wqy-zenhei fonts-indic
The following NEW packages will be installed:
  cuda-cccl-13-2 cuda-command-line-tools-13-2 cuda-compiler-13-2 cuda-crt-13-2 cuda-cudart-13-2 cuda-cudart-dev-13-2 cuda-culibos-dev-13-2 cuda-cuobjdump-13-2 cuda-cupti-13-2 cuda-cupti-dev-13-2 cuda-cuxxfilt-13-2
  cuda-documentation-13-2 cuda-driver-dev-13-2 cuda-gdb-13-2 cuda-libraries-13-2 cuda-libraries-dev-13-2 cuda-nsight-13-2 cuda-nsight-compute-13-2 cuda-nsight-systems-13-2 cuda-nvcc-13-2 cuda-nvdisasm-13-2
  cuda-nvml-dev-13-2 cuda-nvprune-13-2 cuda-nvrtc-13-2 cuda-nvrtc-dev-13-2 cuda-nvtx-13-2 cuda-opencl-13-2 cuda-profiler-api-13-2 cuda-sandbox-dev-13-2 cuda-sanitizer-13-2 cuda-tileiras-13-2 cuda-toolkit-13-2
  cuda-toolkit-13-2-config-common cuda-toolkit-13-config-common cuda-toolkit-config-common cuda-tools-13-2 cuda-visual-tools-13-2 default-jre default-jre-headless gds-tools-13-2 libcublas-13-2 libcublas-dev-13-2
  libcufft-13-2 libcufft-dev-13-2 libcufile-13-2 libcufile-dev-13-2 libcuobjclient-13-2 libcuobjclient-dev-13-2 libcurand-13-2 libcurand-dev-13-2 libcusolver-13-2 libcusolver-dev-13-2 libcusparse-13-2
  libcusparse-dev-13-2 libnpp-13-2 libnpp-dev-13-2 libnvfatbin-13-2 libnvfatbin-dev-13-2 libnvjitlink-13-2 libnvjitlink-dev-13-2 libnvjpeg-13-2 libnvjpeg-dev-13-2 libnvptxcompiler-13-2 libnvvm-13-2 libxcb-cursor0
  libxcb-xinerama0 libxcb-xinput0 nsight-compute-2026.1.1 nsight-systems-2025.6.3 openjdk-21-jre openjdk-21-jre-headless
0 upgraded, 71 newly installed, 0 to remove and 97 not upgraded.
Need to get 3,327 MB of archives.
After this operation, 6,681 MB of additional disk space will be used.
Do you want to continue? [Y/n] 


different versions now

ubuntu@13900ksd:~$ nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2023 NVIDIA Corporation
Built on Fri_Jan__6_16:45:21_PST_2023
Cuda compilation tools, release 12.0, V12.0.140
Build cuda_12.0.r12.0/compiler.32267302_0

ubuntu@13900ksd:~$ /usr/local/cuda-13.2/bin/nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2026 NVIDIA Corporation
Built on Fri_May_08_10:53:34_AM_PDT_2026
Cuda compilation tools, release 13.2, V13.2.86
Build cuda_13.2.r13.2/compiler.37953736_0

add to path in ~/.bashrc
export PATH="/usr/local/cuda-13.2/bin:$PATH"

ubuntu@13900ksd:~$ sudo nano ~/.bashrc 
ubuntu@13900ksd:~$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
ubuntu@13900ksd:~$ source ~/.bashrc 
ubuntu@13900ksd:~$ echo $PATH
/usr/local/cuda-13.2/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin

ubuntu@13900ksd:~$ nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2026 NVIDIA Corporation
Built on Fri_May_08_10:53:34_AM_PDT_2026
Cuda compilation tools, release 13.2, V13.2.86
Build cuda_13.2.r13.2/compiler.37953736_0


```


## Ubuntu 24 - enable GPU passthrough with NVIDIA Toolkit

```
  176  sudo apt install docker.io
  177  cd wse_github/obrienlabsdev/
  183  git clone git@github.com:ObrienlabsDev/machine-learning
  185  cd machine-learning/
  187  nano environments/windows/src/tflow.py 
  188  sudo ./build.sh 
  189  nvidia-smi
  191  sudo apt-get install -y nvidia-container-toolkit
  193  sudo nvidia-ctk runtime configure --runtime=docker
  194  sudo systemctl restart docker
  195  sudo ./build.sh 
```
