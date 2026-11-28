# Docker installs for Kubernetes orchestration
## Ubuntu SNAP
```
sudo snap install docker
sudo addgroup --system docker
sudo adduser ubuntu docker
reboot
docker login -u o...
use PAT


```

## Rancher / RKE
```
sudo usermod -aG docker ubuntu
```


## NVIDIA CUDA
20261128 - SR250a
- ubuntu 24+ will install the cuda device drivers and cli by default including the nvcc compiler - however docker still needs the full nvidia plugin.  To avoid


```
ubuntu@sr250:~/wse_github/obrienlabsdev/performance/gpu/nvidia/cuda/cpp/128bit/collatz_cuda$ cat build.sh 
docker build -t collatz_cuda .
docker run --rm --gpus all --name collatz_cuda collatz_cuda

avoid


tep 6/6 : CMD ["./kernel_collatz"]
 ---> Running in 386591eea951
 ---> Removed intermediate container 386591eea951
 ---> f0c5f25127b2
Successfully built f0c5f25127b2
Successfully tagged collatz_cuda:latest
docker: Error response from daemon: could not select device driver "" with capabilities: [[gpu]]



sudo apt install curl
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

# Update and install
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit

ubuntu@sr250:~$ nvidia-smi
Sat Nov 28 18:34:43 2026       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 595.99.02              Driver Version: 595.99.02      CUDA Version: 13.2     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA RTX A1000               Off |   00000000:02:00.0 Off |                  N/A |
| 30%   58C    P0            N/A  /   50W |     103MiB /   8188MiB |     64%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A            2476      G   /usr/lib/xorg/Xorg                        4MiB |
|    0   N/A  N/A            8649      C   ./kernel_collatz2                        80MiB |



ubuntu@sr250:~/wse_github/obrienlabsdev/performance/gpu/nvidia/cuda/cpp/64bit/collatz_cuda$ nvcc -o kernel_collatz kernel_collatz.cu
ubuntu@sr250:~/wse_github/obrienlabsdev/performance/gpu/nvidia/cuda/cpp/64bit/collatz_cuda$ ./kernel_collatz 
1 CUDA devices found - reallocatingarray allocation bytes per GPU: 8 * 32768 is 262144 maxSearch: 1
GPU0: Threads: 32768 ThreadsPerBlock: 256 Blocks: 128
GPU0:Sec: 0 GlobalMax: 1: 4 last search: 65537
GPU0:Sec: 0 GlobalMax: 3: 16 last search: 65537
GPU0:Sec: 0 GlobalMax: 7: 52 last search: 65537
GPU0:Sec: 0 GlobalMax: 15: 160 last search: 65537
GPU0:Sec: 0 GlobalMax: 27: 9232 last search: 65537
GPU0:Sec: 0 GlobalMax: 255: 13120 last search: 65537
GPU0:Sec: 0 GlobalMax: 447: 39364 last search: 65537
GPU0:Sec: 0 GlobalMax: 639: 41524 last search: 65537
GPU0:Sec: 0 GlobalMax: 703: 250504 last search: 65537
GPU0:Sec: 0 GlobalMax: 1819: 1276936 last search: 65537
GPU0:Sec: 0 GlobalMax: 4255: 6810136 last search: 65537
GPU0:Sec: 0 GlobalMax: 4591: 8153620 last search: 65537
GPU0:Sec: 0 GlobalMax: 9663: 27114424 last search: 65537
GPU0:Sec: 0 GlobalMax: 20895: 50143264 last search: 65537
GPU0:Sec: 0 GlobalMax: 26623: 106358020 last search: 65537
GPU0:Sec: 0 GlobalMax: 31911: 121012864 last search: 65537
GPU0:Sec: 0 GlobalMax: 60975: 593279152 last search: 65537
GPU0:Sec: 0 GlobalMax: 77671: 1570824736 last search: 131073
GPU0:Sec: 0 GlobalMax: 113383: 2482111348 last search: 131073
GPU0:Sec: 0 GlobalMax: 138367: 2798323360 last search: 196609
GPU0:Sec: 0 GlobalMax: 159487: 17202377752 last search: 196609
GPU0:Sec: 0 GlobalMax: 270271: 24648077896 last search: 327681
GPU0:Sec: 0 GlobalMax: 665215: 52483285312 last search: 720897
GPU0:Sec: 0 GlobalMax: 704511: 56991483520 last search: 720897
GPU0:Sec: 0 GlobalMax: 1042431: 90239155648 last search: 1048577
GPU0:Sec: 0 GlobalMax: 1212415: 139646736808 last search: 1245185
GPU0:Sec: 0 GlobalMax: 1441407: 151629574372 last search: 1441793
GPU0:Sec: 0 GlobalMax: 1875711: 155904349696 last search: 1900545
GPU0:Sec: 0 GlobalMax: 1988859: 156914378224 last search: 2031617
GPU0:Sec: 0 GlobalMax: 2643183: 190459818484 last search: 2686977
GPU0:Sec: 0 GlobalMax: 2684647: 352617812944 last search: 2686977
GPU0:Sec: 0 GlobalMax: 3041127: 622717901620 last search: 3080193
GPU0:Sec: 0 GlobalMax: 3873535: 858555169576 last search: 3932161
GPU0:Sec: 0 GlobalMax: 4637979: 1318802294932 last search: 4653057
GPU0:Sec: 0 GlobalMax: 5656191: 2412493616608 last search: 5701633
GPU0:Sec: 0 GlobalMax: 6416623: 4799996945368 last search: 6422529
GPU0:Sec: 0 GlobalMax: 6631675: 60342610919632 last search: 6684673
GPU0:Sec: 1 GlobalMax: 19638399: 306296925203752 last search: 19660801
GPU0:Sec: 1 GlobalMax: 38595583: 474637698851092 last search: 38600705
GPU0:Sec: 1 GlobalMax: 80049391: 2185143829170100 last search: 80084993
GPU0:Sec: 1 GlobalMax: 120080895: 3277901576118580 last search: 120127489
GPU0:Sec: 1 GlobalMax: 210964383: 6404797161121264 last search: 211025921
GPU0:Sec: 2 GlobalMax: 319804831: 1414236446719942480 last search: 319815681
GPU0:Sec: 6 GlobalMax: 1410123943: 7125885122794452160 last search: 1410138113
collatz:
GPU0: 0: 4294901761 = 12884705284
GPU0: 1: 4294901763 = 19327057936
GPU0: 2: 4294901765 = 12884705296
GPU0: 3: 4294901767 = 28990586932
GPU0: 4: 4294901769 = 21742940212
GPU0: 5: 4294901771 = 19327057972
GPU0: 6: 4294901773 = 12884705320
GPU0: 7: 4294901775 = 43485880480
GPU0: 8: 4294901777 = 12884705332
GPU0: 9: 4294901779 = 19327058008
GPU0: 10: 4294901781 = 12884705344
GPU0: 11: 4294901783 = 28990587040
GPU0: 12: 4294901785 = 14495293528
GPU0: 13: 4294901787 = 357444430360
GPU0: 14: 4294901789 = 12884705368
GPU0: 15: 4294901791 = 92874629860
GPU0: 16: 4294901793 = 12884705380
GPU0: 17: 4294901795 = 19327058080
GPU0: 18: 4294901797 = 12884705392
GPU0: 19: 4294901799 = 32614410544
duration: 16
Sec: 16 GlobalMax: 1410123943 : 7125885122794452160 last search : 4294967297
```
