# NVIDIA 
- https://www.nvidia.com/en-us/technologies/

# NVIDIA NPN

# NVIDIA NGC
- application hub - https://nvid.nvidia.com/login
- https://org.ngc.nvidia.com/subscriptions
- https://catalog.ngc.nvidia.com/
- https://catalog.ngc.nvidia.com/orgs/nvidia/-/collections/nvidia-ai-enterprise-infra-7/-
- https://catalog.ngc.nvidia.com/orgs/nvidia/runai/collections/run-ai-self-hosted/-?_lr=1

# CUDA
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
