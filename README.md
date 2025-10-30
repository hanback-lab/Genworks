# Genworks Manual

**Genworks** 란 인공지능 학습과 실험, 데이터 분석, 시뮬레이션 등 다양한 교육 목적에 활용할 수 있는 고성능 인공지능 워크스테이션입니다.

이 워크스테이션을 통하여 인공지능 학습 및 시뮬레이션, 데이터 분석 등 다양한 인공지능 활용 분야에 사용할 수 있습니다.

![genworks](pds/genworks.png)

## 사양

Genworks는 아래의 하드웨어 사양을 가지고 있습니다.

| 종류 | 명칭 | 성능 |
| --- | ---- | --- |
| CPU | Intel Core i9-14900KF | 3.2GHz/36MB |
| GPU | Geforce RTX 5090 Gallardo OC D7 | 32GB/3352 TOPS |
| RAM | Micron Crucial DDR5-51200 CL52 CDUIMM | 6.4GHz/64GB |
| SSD | SK hynix Platinum P41 M.2 NVMe 2280 | 2TB/R:7000M/W:6000M |

Genworks는 아래의 소프트웨어 사양을 가지고 있습니다.

| 명칭 | 버전 |
| ---- | --- |
| Ubuntu | 24.04 |
| Nvidia driver | 580 |
| CUDA | 13.0 |
| cuDNN | 9.14.0 |
| Python | 3.12 |
| numpy | 1.26.4 |
| pytorch | 2.9.0+cu130 |

본 소프트웨어 사양은 Genworks의 표준 사양입니다. **본 사양에 기재된 소프트웨어 버전과 상이한 버전을 설치할 시, Genworks에서 발생된 소프트웨어 문제 지원이 불가하다는 점을 고지드립니다.** 안정적인 워크스테이션 사용을 위하여, 패키지 업그레이드는 신중히 진행하시기 바랍니다.

## 워크스테이션 접속

Genworks 기본 계정 정보는 다음과 같습니다.

- ID : genworks
- PW : genworks

PC 전원 공급 시 자동으로 로그인이 되게끔 설정되어 있습니다.

## 개발환경 구축

Genworks는 출고 시 실습에 필요한 개발환경이 모두 구축되어져 있습니다. 본 매뉴얼은 참고용으로 확인해주시길 바랍니다.

### Nvidia graphic driver 설치

Nvidia 그래픽장치를 워크스테이션에서 다루기 위해서는 Graphic driver 설치가 필요합니다. 다음 명령어를 통해 그래픽 드라이버를 설치합니다.

```sh
> sudo apt update
```

![apt_update](pds/apt_update.png)

```sh
> sudo apt install nvidia-driver-580-open
```

![nvidia-driver-install](pds/driver-install.png)

명령어들을 순차적으로 잘 입력할 시 자동으로 드라이버를 설치해줍니다. 이 후, 터미널의 다음 명령어를 입력하시어 정상적으로 출력하는 것을 확인합니다.

```sh
> nvidia-smi
```

![nvidia-smi](pds/nvidia-smi.png)

### Nvidia CUDA 설치

다음 사이트를 방문하여 CUDA Toolkit repo 패키지들을 설치합니다.

- https://developer.nvidia.com/cuda-13-0-0-download-archive

사이트에 접속하여 아래 사진과 같이 항목들을 선택합니다.

![cuda_select](pds/cuda_select.png)

이 후 하단에 표시되는 명령어들을 순차적으로 실행합니다.

```sh
> wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-ubuntu2404.pin
> sudo mv cuda-ubuntu2404.pin /etc/apt/preferences.d/cuda-repository-pin-600
> wget https://developer.download.nvidia.com/compute/cuda/13.0.0/local_installers/cuda-repo-ubuntu2404-13-0-local_13.0.0-580.65.06-1_amd64.deb
> sudo dpkg -i cuda-repo-ubuntu2404-13-0-local_13.0.0-580.65.06-1_amd64.deb
> sudo cp /var/cuda-repo-ubuntu2404-13-0-local/cuda-*-keyring.gpg /usr/share/keyrings/
> sudo apt-get update
> sudo apt-get -y install cuda-toolkit-13-0
```

설치 이후 에디터를 사용하여 `~/.profile` 파일에 다음 구문을 추가하여 사용자 환경 변수에 cuda 경로를 지정해줍니다.

```sh
+ last: 
    export PATH=$PATH:/usr/local/cuda-13.0/bin
```

다음 명령어로 설정을 적용합니다.

```sh
> source ~/.profile
```

다음 명령어로 CUDA 설치를 확인합니다.

```sh
> nvcc --version
```

![nvcc_install_check](pds/nvcc_install_check.png)

### Nvidia cuDNN 설치

다음 사이트를 방문하여 cuDNN 패키지들을 설치합니다.

- https://developer.nvidia.com/cudnn-9-14-0-download-archive

사이트에 접속하여 아래 사진과 같이 항목들을 선택합니다.

![cudnn_install_check](pds/cudnn_install_check.png)

이 후 하단에 표시되는 명령어들을 순차적으로 실행합니다.

```sh
> wget https://developer.download.nvidia.com/compute/cudnn/9.14.0/local_installers/cudnn-local-repo-ubuntu2404-9.14.0_1.0-1_amd64.deb
> sudo dpkg -i cudnn-local-repo-ubuntu2404-9.14.0_1.0-1_amd64.deb
> sudo cp /var/cudnn-local-repo-ubuntu2404-9.14.0/cudnn-*-keyring.gpg /usr/share/keyrings/
> sudo apt-get update
> sudo apt-get -y install cudnn
```

설치 이후 에디터를 사용하여 cuDNN 패키지를 환경 변수로 등록시켜 줍니다.

```sh
+ last:
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib/python3.12/dist-packages/nvidia/cudnn/lib
```

댜음 명령어로 설정을 적용합니다.

```sh
> source ~/.profile
```

다음 명령어로 cuDNN 설치를 확인합니다. 다음 명령어의 출력문 중 `CUDNN_MAJOR` 가 9, `CUDNN_MINOR` 가 13으로 표시될 경우 설치가 잘 된 것입니다.

```sh
> tail -n 14 /usr/local/lib/python3.12/dist-packages/nvidia/cudnn/include/cudnn_version.h
```

![cudnn_version_check](pds/cudnn_version_check.png)

### Numpy 설치

다음 명령어를 사용하여 numpy를 설치합니다. 추후 설치할 PyTorch는 numpy를 참조하며, 현재(작성일 기준) 2.9 버전에서는 numpy버전이 1.x 인경우를 지원하고 있습니다. numpy 를 2.0 이상을 설치하는 경우 의존성 문제가 발생할 수 있는점 참고하시기 바랍니다. 

```sh
> sudo pip3 install 'numpy<2.0'
```

![numpy_install](pds/numpy_install.png)

### PyTorch 설치

다음 명령어를 입력하여 PyTorch 패키지를 설치합니다. 

```sh
> sudo pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cu130
```

![pytorch_install](pds/pytorch_install.png)

### 원격 터미널 
최신 Ubuntu 에서는 보안상의 문제로 SSH를 통한 원격 터미널 관련 프로그램이 기본적으로 설치되어 있지 않습니다. 원격 터미널 활용을 위해서는 SSH Server 설치가 필요합니다. 설치는 다음 명령을 통해 손쉽게 진행 가능합니다. 

```sh
> sudo apt-get install openssh-server 
```

![openssh-server](pds/openssh.png)

SSH Server 설치가 완료되면 Genworks 의 IP를 먼저 확인합니다. 유선 네트워크의 경우 eno1 의 IP를 확인하시면 됩니다. 

```sh
> ip addr
```

![ip](pds/ip.png)

이제 원격 PC 에서 SSH 접속 툴을 이용하여 접속을 합니다. 앞서 확인한 Genworks의 IP를 입력하며, SSH Key는 최초 접속시에 저장을 묻게되어 있으며 저장되지 않는다면 이후 접속에 제한이 생깁니다. 

![putty](pds/putty.png)

![putty key](pds/putty_key.png)

![putty login](pds/putty_login.png)

### 원격 데스크톱 
원격 데스크톱은 원격 프레임 버퍼 프로토콜 기반의 GUI 데스크톱 공유 시스템으로 Server 의 화면을 Client의 화면에 표기하며, Client의 자원(모니터, 키보드, 마우스)를 통해 원격으로 제어도 가능합니다. 

NoMachine은 이런 원격 데스크톱 시스템중 하나로 다음 주소에서 다운로드 받을 수 있습니다. 

- https://www.nomachine.com/

![NoMachine Page](pds/nomachine_page.png)

다양한 OS 를 지원하며 사용하려는 PC 환경에 맞춰 설치를 진행하면 됩니다. Genworks 는 Ubuntu 가 설치되어 있음으로 Ubuntu 에 맞는 설치 파일을 다운로드 받아 설치를 진행합니다. 

설치 클라이언트에서는 별도로 설정할 내용이 없으며, 설치경로를 별도로 지정하고 싶다면 지정하시기 바랍니다. 

![NoMachine Setup](pds/nomachine_setup.png)

Genworks 에서 NoMachine을 이용해 다른 데스크톱에 접속하는것도 가능하고, 다른 데스크톱에서 Genworks 에 접속하는것도 가능합니다. NoMachine은 설치 이후 서버와 클라이언트가 모두 설치됩니다. Genworks 에 원격 접속을 하려는 데스크톱에서 앞서 설치와 같은 방법으로 NoMachine 설치를 진행합니다. 설치시 데스크톱의 OS 버전을 잘 확인하시기 바랍니다. 

설치 완료 이후 NoMachine 클라이언트를 실행하면 다음과 같은 화면을 확인할 수 있으며, 여기에 접속 가능한 PC 목록이 자동으로 겁색됩니다. 검색이 되지 않는다면 상단의 입력창에 IP를 입력하여 별도로 접속도 가능합니다. 

![NoMachine Login1](pds/nomachine_login1.png)

ID 와 Password 는 Genworks 로그인시 사용한 내용을 동일하게 사용하면 되며 이제 원격으로 Genworks의 화면을 확인하며 제어할 수 있습니다. 

![NoMachine Login2](pds/nomachine_login2.png)

## Demo : Autograd

## Demo : Compare performence between CPU and GPU

Genworks에서 Pytorch 데모 프로그램을 실행해봅니다. 데모 프로그램은 점점 사이즈가 커지는 2차원 텐서(Matrix; 행렬)를 각각 CPU와 GPU에 텐서곱 연산을 실행시켜, 그 성능을 비교하는 프로그램입니다.

`demo.py` 파일을 생성한 뒤, 편집기를 사용하여 아래 코드를 입력합니다.

```python
# demo.py
import torch
import time

def measure_cpu_time(size, repeat=30):
    times = []
    for _  in range(repeat):
        a = torch.randn(size, size)
        b = torch.randn(size, size)
        start = time.time()
        torch.matmul(a,b)
        end = time.time()
        times.append(end-start)
    return sum(times) / repeat

def measure_gpu_time(size, repeat=30):
    times = []
    a = torch.randn(size, size, device='cuda')
    b = torch.randn(size, size, device='cuda')
    torch.matmul(a,b)
    torch.cuda.synchronize()

    for _  in range(repeat):
        a = torch.randn(size, size, device='cuda')
        b = torch.randn(size, size, device='cuda')
        start = time.time()
        torch.matmul(a,b)
        end = time.time()
        times.append(end-start)
    return sum(times) / repeat

sizes = [100,200,400,800,1600]
cpu_times = [measure_cpu_time(size) for size in sizes]
gpu_times = [measure_gpu_time(size) for size in sizes]

import matplotlib.pyplot as plt

plt.plot(sizes, cpu_times, label='CPU', marker='o')
plt.plot(sizes, gpu_times, label='GPU', marker='o')
plt.xlabel('Matrix size (N x N)')
plt.ylabel('Average execution time (seconds)')
plt.title("Execution time comparison: CPU vs GPU (Average of 30 runs)")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.savefig('tensor_timing_avg.png')
```

다음 명령을 활용하여 작성한 프로그램을 실행합니다. 

```sh
> python3 demo.py 
```

프로그램을 실행한 후, `tensor_timing_avg.png` 이름으로 저장된 사진을 확인합니다.

![cpu_vs_gpu](pds/cpu_vs_gpu.png)

X축은 2차원 텐서 크기, Y축은 연산 실행 시간을 의미합니다.

사진을 확인하였을 때, CPU의 경우 2차원 텐서의 크기가 점점 커질수록 연산 실행 시간이 점점 증가하는 것을 확인할 수 있었습니다. 하지만 GPU의 경우 큰 차이점 없이 일정한 실행 시간이 소요되는 것을 확인할 수 있습니다. 코드가 문제없이 실행되었고 다음 결과도 잘 출력되었다면 Genworks를 사용할 준비가 모두 완료되었습니다.

## Demo : Simple model

이 데모 프로그램은 아주 간단한 모델(Linear -> ReLU -> Dropout) 을 생성한 뒤, Dropout의 동작 유무를 구분지어 두 방식의 차이를 비교하는 프로그램입니다.

`demo_model.py` 파일을 생성한 뒤, 편집기를 사용하여 아래 코드를 입력합니다.

```python
# demo_model.py
import torch
import time
import torch.nn as nn

x = torch.randn(1, 10)

model = nn.Sequential(
    nn.Linear(10, 10),
    nn.ReLU(),
    nn.Dropout(p=0.5)  
)

model.train()
print("Print on studying mode : ")
for i in range(5):
    output_train = model(x)
    print(output_train)
    time.sleep(1)

model.eval()
print("Print on inference mode : ")
for i in range(5):
    output_eval = model(x)
    print(output_eval)
    time.sleep(1)
```

다음 명령을 활용하여 작성한 프로그램을 실행합니다.

```sh
> python3 demo_model.py
```

프로그램을 실행한 후, 출력된 결과물을 확인합니다.

![compare_model](pds/comapre_model_mode.png)

Dropout 동작 활성화 시 학습 모드가 활성화되어, 총 5번의 추론 결과가 전부 상이한 것을 확인할 수 있습니다. 다만 Dropout 동작 비활성화 시 추론 모드가 활성화되어, 총 5번의 추론 결과가 전부 동일한 것을 확인할 수 있습니다.