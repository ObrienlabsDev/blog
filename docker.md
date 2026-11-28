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

```
