---
tags:
  - GPU Instance
---

# GPU 인스턴스를 만들고 AI/ML 실행 환경 준비하기

## 시작하기 전에

GPU Instance는 가상 서버에 NVIDIA GPU를 추가로 구성해 제공하는 Compute 서비스입니다. 딥 러닝 학습과 추론, 고성능 컴퓨팅처럼 같은 연산을 대량으로 병렬 처리해야 하는 작업에서 CPU만 사용할 때보다 빠르게 결과를 얻을 수 있습니다. GPU Instance에서 선택할 수 있는 이미지에는 NVIDIA 드라이버와 CUDA(Compute Unified Device Architecture, NVIDIA GPU에서 범용 연산을 수행하기 위한 병렬 컴퓨팅 플랫폼)가 설치되어 제공되므로, 드라이버를 직접 내려받아 설치하는 과정 없이 인스턴스를 만든 직후부터 GPU를 사용할 수 있습니다.

여기에서는 T4 GPU 인스턴스를 생성한 뒤, 인스턴스에 접속해 GPU가 정상적으로 인식되는지 확인하고, 컨테이너에서 GPU를 사용할 수 있도록 NVIDIA Container Toolkit까지 구성하는 방법을 살펴봅니다.

<img src="../.gitbook/assets/gpu-instance-setup-flow.svg" alt="GPU 인스턴스 준비 흐름도" width="100%">

GPU 인스턴스를 생성하고 GPU 인식을 확인한 뒤, 컨테이너에서 GPU를 사용하도록 설정하는 흐름입니다. NVIDIA 드라이버와 CUDA Toolkit은 이미지에 사전 설치되어 제공되며, Docker와 NVIDIA Container Toolkit은 접속한 뒤 직접 설치합니다.

## 사전 준비하기

- GPU Instance 서비스가 활성화되어 있어야 합니다. GPU Instance는 기본 인프라 서비스여서 Instance나 VPC를 사용 중인 프로젝트라면 이미 활성화되어 있습니다. 활성화하는 방법은 [프로젝트 서비스 활성화](https://docs.nhncloud.com/ko/nhncloud/ko/console-guide/#project-service-activate)를 참고하세요.
- 인스턴스를 배치할 VPC와 서브넷이 하나 이상 있어야 합니다. 준비되어 있지 않다면 [VPC 콘솔 사용 가이드](https://docs.nhncloud.com/ko/Network/VPC/ko/console-guide/)를 참고해 **Network > VPC**에서 먼저 생성하세요.

{% hint style="info" %}
GPU 인스턴스는 생성한 뒤에 인스턴스 타입을 변경할 수 없습니다. 작업에 필요한 GPU 개수와 GPU 메모리를 미리 가늠한 뒤 타입을 선택하세요.
{% endhint %}

## GPU 인스턴스 생성하기

이 가이드에서는 T4 GPU 1개가 장착된 `g2.t4.c4m32` 인스턴스 타입과 `Ubuntu Server 24.04 LTS`의 `with NVIDIA` 이미지를 사용합니다. 선택할 수 있는 인스턴스 타입과 이미지 목록은 리전에 따라 다를 수 있으므로, 실제 목록은 인스턴스 생성 화면에서 확인하세요.

1. NHN Cloud 콘솔에서 인스턴스를 만들 프로젝트를 선택하고 **Compute > GPU Instance**를 클릭하세요.
2. **GPU Instance 생성** 영역에서 **생성**을 클릭하세요.
3. **OS 설정**의 **이미지**에서 이미지 이름이 `Ubuntu Server 24.04 LTS`이고 설명이 `Ubuntu Server 24.04.5 LTS with NVIDIA`로 시작하는 이미지를 선택합니다. 설명에 표시되는 세부 버전은 이미지가 업데이트되면 달라질 수 있습니다. GPU Instance에서는 NVIDIA 드라이버와 CUDA가 설치된 공용 이미지만 제공됩니다.

{% hint style="warning" %}
이미지에 설치된 것과 다른 드라이버 버전이 필요하다면, 설치된 버전을 삭제한 뒤 직접 해당 버전을 설치해야 합니다. NVIDIA와 CUDA 드라이버의 설치와 사용은 기술 지원 대상이 아닙니다.
{% endhint %}

4. **루트 블록 스토리지**를 설정합니다.
    - **블록 스토리지 타입**: `HDD`, `SSD`, `Encrypted HDD`, `Encrypted SSD` 중에서 선택합니다. 학습 데이터를 자주 읽는다면 `SSD`가 유리합니다.
    - **블록 스토리지 크기(GB)**: 선택한 이미지의 최소 크기(`with NVIDIA` 이미지는 `40`GB)부터 최대 `2048`GB까지 지정할 수 있습니다. 컨테이너 이미지와 체크포인트 파일이 빠르게 쌓이므로 최솟값보다 넉넉하게 잡으세요.
    - **삭제 정책**: 기본값은 **인스턴스 삭제 시 유지**입니다. 인스턴스를 지워도 루트 블록 스토리지가 남아 과금이 이어지므로, 실습용이라면 **인스턴스 삭제 시 삭제**를 선택하는 편이 안전합니다.
5. **기본 정보 설정**의 **인스턴스 정보**를 입력합니다.
    - **가용성 영역**: `임의의 가용성 영역`을 선택합니다.
    - **인스턴스 이름**: `gpu-t4-lab`처럼 용도를 알아볼 수 있는 이름을 입력합니다. 90자 이내의 영문자와 숫자, `-`, `.`만 사용할 수 있습니다.
    - **인스턴스 타입**: **인스턴스 타입 선택**을 클릭해 `g2.t4.c4m32`를 선택합니다.
    - **인스턴스 수**: `1`로 둡니다.
6. **키페어**에서 인스턴스에 SSH로 접속할 때 사용할 키페어를 선택합니다. 키페어가 없다면 **생성**을 클릭해 새로 만듭니다. 키페어를 생성할 때 내려받는 개인 키 파일(`.pem`)은 분실하면 인스턴스에 접속할 수 없으므로 안전한 위치에 보관하세요.
7. **네트워크 설정**에서 접속 경로를 구성합니다.
    - **네트워크**: 사용 가능한 서브넷 목록에서 인스턴스를 배치할 서브넷을 선택합니다.
    - **플로팅 IP**: **설정 변경**을 클릭해 **사용**을 선택합니다. 플로팅 IP가 없으면 NHN Cloud 외부에서 SSH로 접속할 수 없습니다.
    - **보안 그룹**: SSH 접속을 허용하는 보안 그룹을 선택합니다. 방향이 `수신`이고 포트 범위가 `22 (SSH)`, 원격이 접속할 공인 IP 대역인 규칙이 들어 있는지 확인하세요. 이런 보안 그룹이 없다면 **보안 그룹 생성**을 클릭해 새로 만드세요. `default` 보안 그룹은 같은 보안 그룹에 속한 인스턴스끼리의 통신만 허용하므로 SSH 접속에 사용할 수 없습니다.
8. 입력한 내용을 확인한 뒤 화면 아래의 **인스턴스 생성**을 클릭하세요. 인스턴스를 생성하는 순간부터 과금이 시작됩니다.
9. **GPU Instance 관리** 영역의 **관리**를 클릭해 인스턴스 목록을 엽니다. 목록에서 **상태**가 활성 상태로 바뀌면 접속할 수 있습니다.

## GPU 인식 확인하기

인스턴스가 활성화됐다고 해서 GPU를 바로 사용할 수 있는 것은 아닙니다. 드라이버가 올라와 있는지, 애플리케이션이 쓸 CUDA 버전이 무엇인지 접속해서 확인합니다.

1. 인스턴스 목록의 **IP 주소** 열에서 생성한 인스턴스의 플로팅 IP를 확인합니다. 사설 IP 뒤에 표시되는 주소가 플로팅 IP입니다. 사설 IP만 표시된다면 플로팅 IP가 연결되지 않은 상태이므로 **Network > Floating IP**에서 플로팅 IP를 생성해 인스턴스에 연결하세요.
2. 개인 키 파일로 인스턴스에 접속합니다. Ubuntu 이미지의 계정 이름은 `ubuntu`입니다.

    ```sh
    ssh -i {key_file}.pem ubuntu@{floating_ip}
    ```

    접속에 실패한다면 [인스턴스에 SSH로 접속되지 않습니다](instance-ssh-connection-failed.md) 가이드를 참고하세요.

3. `nvidia-smi`로 드라이버가 GPU를 인식하는지 확인합니다. 이 명령은 드라이버가 정상 동작할 때만 결과를 출력하므로, GPU 상태를 확인하는 가장 빠른 방법입니다.

    ```sh
    nvidia-smi
    ```

    출력에서 다음 세 가지를 확인합니다.
    - 표 상단의 **Driver Version**: 설치된 NVIDIA 드라이버 버전입니다.
    - 표 상단의 **CUDA Version**: 이 드라이버가 지원하는 **최대** CUDA 버전입니다. 실제로 설치된 CUDA Toolkit 버전과는 다를 수 있습니다.
    - 표 하단의 GPU 목록: 선택한 타입의 GPU 개수와 모델명이 나옵니다.
4. 실제로 설치된 CUDA Toolkit 버전을 확인합니다. 프레임워크나 컨테이너 이미지를 고를 때 기준이 되는 값입니다.

    ```sh
    /usr/local/cuda/bin/nvcc --version
    ```

{% hint style="warning" %}
NVIDIA 드라이버와 CUDA 버전은 별도 공지 없이 업데이트됩니다. 특정 버전에 의존하는 코드를 운영한다면 버전을 문서에 적어 두는 대신, 배포 전에 위 두 명령으로 실제 값을 확인하는 절차를 넣으세요.
{% endhint %}

## 컨테이너에서 GPU 사용하기

학습 환경을 컨테이너로 관리하면 프레임워크와 CUDA 조합을 인스턴스마다 재설정하지 않아도 됩니다. 다만 Docker는 기본적으로 호스트의 GPU 장치를 컨테이너에 넘겨주지 않으므로, NVIDIA Container Toolkit을 설치해 Docker 런타임에 GPU 연결 기능을 추가해야 합니다.

1. 인스턴스에 Docker를 설치합니다. 설치 방법은 [Docker 공식 문서](https://docs.docker.com/engine/install/ubuntu/)를 참고하세요. 이미 설치되어 있다면 이 단계를 건너뜁니다.
2. NVIDIA Container Toolkit 저장소를 등록하고 설치합니다.

    ```sh
    curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey \
      | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
    curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
      | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' \
      | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
    sudo apt-get update
    sudo apt-get install -y nvidia-container-toolkit
    ```

3. Docker가 NVIDIA 런타임을 사용하도록 설정합니다. 설정 파일을 직접 편집하는 대신 `nvidia-ctk`를 쓰면 런타임 등록을 자동으로 처리합니다.

    ```sh
    sudo nvidia-ctk runtime configure --runtime=docker
    ```

4. Docker를 재시작합니다. 변경한 런타임 설정은 Docker를 재시작해야 적용됩니다.

    ```sh
    sudo systemctl restart docker
    ```

5. 컨테이너 안에서 GPU가 보이는지 확인합니다. `--gpus all` 옵션이 호스트의 GPU를 컨테이너에 연결합니다.

    ```sh
    sudo docker run --rm --gpus all nvidia/cuda:{cuda_version}-base-ubuntu22.04 nvidia-smi
    ```

    호스트에서 실행했을 때와 같은 GPU 목록이 나오면 성공입니다. 런타임 설정이 적용되지 않았다면 컨테이너가 시작되지 않고, Docker 버전에 따라 `AMD CDI spec not found` 또는 `could not select device driver "" with capabilities: [[gpu]]` 오류가 발생합니다. 이 오류가 보이면 3~4단계를 다시 확인하세요.

{% hint style="info" %}
- 이때 출력되는 **CUDA Version**은 컨테이너 이미지의 CUDA 버전이 아니라 **호스트 드라이버가 보고하는 값**입니다. `nvidia-smi`는 컨테이너 안에서 실행해도 호스트 드라이버의 정보를 그대로 표시하므로, 이미지보다 높은 버전이 표시되더라도 정상입니다.
- `{cuda_version}`에는 `nvidia-smi`가 표시한 **CUDA Version** 이하의 버전을 `12.4.1`처럼 태그에 있는 세 자리 형식으로 지정하세요. 호스트 드라이버가 지원하는 것보다 높은 CUDA 버전의 컨테이너 이미지를 실행하면 컨테이너가 GPU를 인식하지 못합니다. 사용 가능한 태그는 [Docker Hub의 nvidia/cuda](https://hub.docker.com/r/nvidia/cuda/tags)에서 확인합니다.
{% endhint %}

## 응용하기

<table data-view="cards">
  <thead>
    <tr>
      <th></th>
      <th></th>
      <th></th>
      <th data-hidden data-card-target data-type="content-ref"></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><h4><i class="fa-layer-group">:layer-group:</i></h4></td>
      <td><strong>프레임워크가 설치된 이미지 사용하기</strong></td>
      <td><code>for Deep Learning</code> 이미지에는 TensorFlow와 PyTorch가 설치되어 있습니다.</td>
      <td><a href="https://docs.nhncloud.com/ko/Machine%20Learning/Deep%20Learning%20Instance/ko/overview/">https://docs.nhncloud.com/ko/Machine%20Learning/Deep%20Learning%20Instance/ko/overview/</a></td>
    </tr>
    <tr>
      <td><h4><i class="fa-brain">:brain:</i></h4></td>
      <td><strong>학습 작업을 관리형으로 운영하기</strong></td>
      <td>학습, 모델, 엔드포인트를 서비스로 관리하려면 AI EasyMaker를 사용합니다.</td>
      <td><a href="https://docs.nhncloud.com/ko/Machine%20Learning/AI%20EasyMaker/ko/overview/">https://docs.nhncloud.com/ko/Machine%20Learning/AI%20EasyMaker/ko/overview/</a></td>
    </tr>
    <tr>
      <td><h4><i class="fa-clone">:clone:</i></h4></td>
      <td><strong>설정한 환경을 이미지로 복제하기</strong></td>
      <td>설정을 마친 인스턴스를 이미지로 만들면 동일한 GPU 인스턴스를 반복해서 생성할 수 있습니다.</td>
      <td><a href="https://docs.nhncloud.com/ko/Compute/Image/ko/overview/">https://docs.nhncloud.com/ko/Compute/Image/ko/overview/</a></td>
    </tr>
  </tbody>
</table>

## 리소스 정리하기

실습 목적으로 따라한 경우, 더 이상 사용하지 않는 리소스를 삭제해 불필요한 과금을 방지합니다. 생성할 때와 반대 순서로, 인스턴스를 먼저 지우고 남은 스토리지와 IP를 정리합니다.

1. **Compute > GPU Instance**에서 **GPU Instance 관리** 영역의 **관리**를 클릭해 인스턴스 목록을 엽니다.
2. 목록에서 `gpu-t4-lab` 인스턴스를 선택한 다음 목록 상단의 더보기(⋯) 아이콘을 클릭하고 **인스턴스 삭제**를 클릭합니다.
3. 생성할 때 **삭제 정책**을 **인스턴스 삭제 시 삭제**로 선택했다면 루트 블록 스토리지는 인스턴스와 함께 삭제됩니다. 기본값인 **인스턴스 삭제 시 유지**로 두었다면 루트 블록 스토리지가 남아 과금이 이어지므로 **Storage > Block Storage**에서 삭제합니다.
4. 인스턴스를 삭제해도 플로팅 IP는 그대로 남아 과금이 이어집니다. 더 쓰지 않는다면 **Network > Floating IP**에서 삭제합니다.

{% hint style="warning" %}
블록 스토리지를 삭제하면 저장된 데이터는 복구할 수 없습니다. 작업 결과물은 삭제 전에 Object Storage 등 다른 저장소로 옮기세요.
{% endhint %}

## 용어 알아보기

<table data-full-width="false"><thead><tr><th width="168">용어</th><th width="600">설명</th></tr></thead><tbody><tr><td>GPU instance</td><td>인스턴스에 GPU(graphics processing unit)가 추가로 구성된 가상 서버</td></tr><tr><td>이미지</td><td>애플리케이션을 실행하기 위해 필요한 모든 소프트웨어 및 설정이 패키징된 가상 디스크</td></tr><tr><td>CUDA</td><td>NVIDIA GPU에서 범용 연산을 수행하기 위한 병렬 컴퓨팅 플랫폼</td></tr><tr><td>컨테이너</td><td>애플리케이션이 다양한 컴퓨팅 환경에서 빠르고 안정적으로 실행되도록 코드와 모든 종속성을 패키지화한 것</td></tr><tr><td>NVIDIA Container Toolkit</td><td>컨테이너에서 호스트의 NVIDIA GPU를 사용할 수 있도록 컨테이너 런타임을 구성하는 도구 모음</td></tr><tr><td>Docker</td><td>가상화된 애플리케이션 컨테이너들을 생성, 배포, 관리하기 위한 오픈소스 소프트웨어 플랫폼</td></tr><tr><td>VPC</td><td>가상 사설 클라우드. 논리적으로 분리된 가상의 네트워크</td></tr><tr><td>서브넷</td><td>IP 네트워크를 더 작은 단위로 세분화한 IP 주소 영역</td></tr><tr><td>키페어</td><td>공개 키 기반 구조(PKI, public key infrastructure)를 바탕으로 한 SSH 공개 키, 개인 키 쌍으로, 인스턴스 접속 수단으로 사용됨</td></tr><tr><td>플로팅 IP</td><td>외부 네트워크와 통신할 수 있도록 별도 요청을 통해 지정된 네트워크로부터 할당 받는 IP 주소</td></tr><tr><td>보안 그룹</td><td>인스턴스의 송수신 트래픽을 제어하는 기능</td></tr></tbody></table>

***

{% hint style="info" %}
이 문서는 작성 시점을 기준으로 한 참고용 정보입니다. 실제 서비스 화면·기능 및 공식 [NHN Cloud 사용자 가이드](https://docs.nhncloud.com/ko/nhncloud/ko/overview/)의 내용과 다를 수 있으므로, 최신 정보는 공식 사용자 가이드에서 확인하세요.
{% endhint %}
