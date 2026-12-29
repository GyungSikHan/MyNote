---
tags:
  - DirectX
  - DX11
  - DX12
  - CUDA
  - Cpp
  - Graphics
  - vcpkg
---

# DirectX 11 · DirectX 12 · CUDA 예제 및 학습 가이드

## 1. 개발 환경

| 항목 | 환경 |
|---|---|
| IDE | Visual Studio 2022 / 2026 |
| 언어 | C++17 이상, HLSL, CUDA C++ |
| CUDA Toolkit | 12.4 |
| CUDA 컴파일용 MSVC | 14.38 (v143 계열, 설치 확인 필요) |
| 패키지 관리자 | vcpkg (`D:\vcpkg`) |
| Windows SDK | 설치된 Windows 10/11 SDK |

기본 Direct3D 11/12 API는 Windows SDK에 포함되어 있으므로 별도의 구형 DirectX SDK는 필요하지 않다. DX11/12와 CUDA 예제는 Visual Studio에서 솔루션을 열어 빌드하는 것을 권장한다.

> [!note] vcpkg
> DirectXMath, DirectXTK(DX11), DirectXTex, DirectXMesh, ImGui(DX11/Win32), OpenCV(CUDA 지원) 등이 이미 설치된 상태를 기준으로 한다. 기본 DX11/12 예제를 내려받는다고 OpenCV를 다시 빌드할 필요는 없다.

## 2. DirectX 11 예제

- 공식 저장소: [Microsoft DirectX-SDK-Samples](https://github.com/microsoft/DirectX-SDK-Samples)
- [DirectX 11 Tutorials](https://github.com/microsoft/DirectX-SDK-Samples/tree/main/C%2B%2B/Direct3D11/Tutorials)
- [DirectXTK Getting Started](https://github.com/microsoft/DirectXTK/wiki/Getting-Started)

### 다운로드

PowerShell에서 실행한다. 이미 받은 폴더가 있다면 다시 clone하지 않는다.

```powershell
cd D:\
git clone https://github.com/microsoft/DirectX-SDK-Samples.git
```

### 예제 위치

```text
D:\DirectX-SDK-Samples\C++\Direct3D11\Tutorials
```

### 추천 학습 예제

| 완료 | 예제 | 학습 목표 |
|---|---|---|
| ☐ | Tutorial01 | D3D11 디바이스 생성, 화면 초기화 |
| ☐ | Tutorial02 | 삼각형 렌더링, 정점 버퍼 |
| ☐ | Tutorial03 | 셰이더와 정점 색상 |
| ☐ | Tutorial04 | 3D 큐브, 월드·뷰·투영 변환 |
| ☐ | Tutorial05 | 행렬 변환을 통한 애니메이션 |
| ☐ | Tutorial06 | 조명 계산 |
| ☐ | Tutorial07 | 텍스처 매핑 |

추가 학습 후보: BasicHLSL11, BasicCompute11, ComputeShaderSort11, NBodyGravityCS11, EmptyProject11. 구형 샘플 저장소이므로 프로젝트 및 SDK 설정을 최신 환경에 맞춰 조정해야 할 수 있다.

## 3. DirectX 12 예제

- 공식 저장소: [Microsoft DirectX-Graphics-Samples](https://github.com/microsoft/DirectX-Graphics-Samples)
- [D3D12 HelloWorld](https://github.com/microsoft/DirectX-Graphics-Samples/tree/master/Samples/Desktop/D3D12HelloWorld)
- [DirectXTK12](https://github.com/microsoft/DirectXTK12)

### 다운로드

```powershell
cd D:\
git clone https://github.com/microsoft/DirectX-Graphics-Samples.git
```

### 예제 위치

```text
D:\DirectX-Graphics-Samples\Samples\Desktop
D:\DirectX-Graphics-Samples\Samples\Desktop\D3D12HelloWorld
```

| 완료 | 예제 | 학습 목표 | 난이도 |
|---|---|---|---|
| ☐ | HelloWindow | 디바이스, 스왑체인, 윈도우 초기화 | 입문 |
| ☐ | HelloTriangle | 정점 버퍼, PSO, 명령 리스트 | 입문 |
| ☐ | HelloTexture | 텍스처, 디스크립터 | 초급 |
| ☐ | HelloConstBuffers | 상수 버퍼 | 초급 |
| ☐ | HelloBundles | 명령 번들 | 중급 |
| ☐ | D3D12nBodyGravity | GPU 병렬 계산 | 고급 |
| ☐ | D3D12Raytracing | 레이트레이싱 | 고급 |

DX12의 핵심 키워드: Device, Command Queue, Command Allocator, Command List, Fence, Resource Barrier, Descriptor Heap, Root Signature, Pipeline State Object(PSO).

### DirectXTK12 추가 설치(선택)

기본 DX12 예제를 실행하기 위해 반드시 설치할 필요는 없다. DirectXTK12를 이용한 자체 프로젝트에서 필요할 때 설치한다.

```powershell
cd D:\vcpkg
.\vcpkg.exe install directxtk12:x64-windows --dry-run
```

설치 계획에 기존 OpenCV 재빌드 또는 원하지 않는 패키지 변경이 없는지 확인한 후:

```powershell
.\vcpkg.exe install directxtk12:x64-windows
```

주의: dry-run은 설치가 아니라 계획 확인이다. 이미 설치된 DX11용 DirectXTK와 DX12용 DirectXTK12는 별도 라이브러리다.

## 4. CUDA + DirectX 상호운용(Interop)

### NVIDIA 공식 예제 다운로드

- [NVIDIA CUDA Samples](https://github.com/NVIDIA/cuda-samples)
- [CUDA 12.4.1 태그](https://github.com/NVIDIA/cuda-samples/tree/v12.4.1)

현재 CUDA 12.4 계열과 맞추기 위해 동일한 계열의 예제를 받는다.

```powershell
cd D:\
git clone -b v12.4.1 --depth 1 https://github.com/NVIDIA/cuda-samples.git cuda-samples-12.4
```

### Direct3D 예제 폴더 찾기

```powershell
Get-ChildItem D:\cuda-samples-12.4 -Directory -Recurse |
Where-Object { $_.Name -match "D3D11|D3D12" } |
Select-Object FullName
```

| 완료 | 예제 | 학습 목표 |
|---|---|---|
| ☐ | simpleD3D11Texture | CUDA에서 생성·처리한 텍스처를 Direct3D 11에서 렌더링 |
| ☐ | simpleD3D12 | CUDA 커널로 정점 데이터를 생성하고 Direct3D 12에서 시각화 |

예제 구성과 솔루션 이름은 태그에 따라 다를 수 있다. 폴더 검색 결과를 기준으로 열고, 실제 CUDA 빌드에는 호환되는 MSVC 툴셋을 지정한다.

### DX11 Interop 핵심 개념

- Direct3D 11 리소스(텍스처/버퍼)를 CUDA에 등록한다.
- CUDA에서 사용할 동안 리소스를 매핑한다.
- CUDA 커널을 통해 GPU 데이터를 처리한다.
- 매핑을 해제하고 DirectX에서 렌더링한다.

주요 API: `cudaGraphicsD3D11RegisterResource`, `cudaGraphicsMapResources`, `cudaGraphicsUnmapResources`, `cudaGraphicsUnregisterResource`.

### DX12 Interop 핵심 개념

- 공유 가능한 D3D12 GPU 리소스를 생성한다.
- 공유 핸들을 CUDA 외부 메모리로 가져온다.
- GPU 작업 동기화는 공유 Fence/외부 세마포어를 활용한다.
- 리소스 상태 전환과 수명 관리에 유의한다.

주요 API: `cudaImportExternalMemory`, `cudaExternalMemoryGetMappedBuffer`, `cudaImportExternalSemaphore`, `cudaWaitExternalSemaphoresAsync`, `cudaSignalExternalSemaphoresAsync`.

## 5. 기본 데이터 전달과 GPU 공유의 차이

### CPU 경유 방식

```
CUDA GPU 연산
    ↓ GPU → CPU 복사
CPU 데이터
    ↓ CPU → GPU 업로드
DirectX 렌더링
```

### CUDA–DirectX Interop 방식

```
CUDA GPU 연산
    ↓
공유 GPU 리소스 (텍스처 또는 정점 버퍼)
    ↓ 리소스 동기화
DirectX GPU 렌더링
```

GPU 리소스를 직접 공유할 수 있다면 CPU 왕복 복사를 줄일 수 있다. 단, 리소스 형식, 어댑터 일치, 동기화, 작업량에 따라 실제 효과는 다르다. 모든 복사가 없어지거나 무조건 빨라지는 것은 아니다.

### OCT/3D 측정 업무 적용 예시

1. CUDA로 보간, FFT 및 피크 계산을 수행한다.
2. GPU에서 Height Map 데이터를 생성한다.
3. Height Map을 정점 데이터 또는 텍스처로 변환한다.
4. DirectX로 3D 표면을 렌더링한다.
5. 기존 CPU 경유 방식과 공유 방식의 프레임 시간 및 결과 일치 여부를 비교한다.

## 6. Visual Studio 실행 방법

1. 예제 폴더의 `.sln` 또는 `.slnx` 파일을 Visual Studio에서 연다.
2. 빌드 구성을 Debug/Release 및 x64로 확인한다.
3. CUDA 예제의 경우 설치된 CUDA 12.4와 호환되는 MSVC 14.38 툴셋을 선택할 수 있는지 확인한다.
4. 예제가 요구하는 Windows SDK 또는 NuGet 패키지를 확인한다.
5. 시작 프로젝트를 지정하고 Ctrl+Shift+B로 빌드한다.
6. F5로 디버깅한다.

> [!important]
> Visual Studio 2026의 기본 최신 MSVC 툴셋과 CUDA 12.4는 호환되지 않을 수 있다. CUDA 예제는 Visual Studio 2022와 호환되는 툴셋을 사용하는 것을 우선 추천한다. 14.38이 해당 Visual Studio에 실제로 설치됐는지, CUDA 12.4 빌드 사용자 지정 파일이 존재하는지 확인한다.
>
> VS Code의 기본 cl.exe 활성 파일 빌드 방식은 vcpkg MSBuild 자동 연동을 사용하지 않는다. 기존 솔루션을 Visual Studio에서 여는 편이 편리하다.

## 7. 추천 학습 순서 (체크리스트)

- [ ] DX11 디바이스 및 스왑체인 초기화
- [ ] DX11 삼각형 그리기
- [ ] DX11 3D 큐브, 텍스처, 조명
- [ ] HLSL Vertex Shader / Pixel Shader
- [ ] DirectXMath: 벡터, 행렬, World/View/Projection
- [ ] Assimp 모델 로딩 및 렌더링
- [ ] DX11 Compute Shader 기초
- [ ] CUDA + DX11 텍스처 Interop
- [ ] CUDA Height Map을 DX11로 시각화
- [ ] DX12 HelloWindow / HelloTriangle
- [ ] DX12 명령 큐, 리소스 상태 전환, 디스크립터, Fence
- [ ] CUDA + DX12 외부 메모리 및 세마포어
- [ ] DX11/DX12 렌더링과 CUDA 연동 방식 비교

## 8. 참고 자료

- [Microsoft DirectX SDK Samples](https://github.com/microsoft/DirectX-SDK-Samples)
- [Microsoft DirectXTK Getting Started](https://github.com/microsoft/DirectXTK/wiki/Getting-Started)
- [Microsoft DirectX Graphics Samples](https://github.com/microsoft/DirectX-Graphics-Samples)
- [Microsoft DirectXTK12](https://github.com/microsoft/DirectXTK12)
- [NVIDIA CUDA Samples](https://github.com/NVIDIA/cuda-samples)
- [NVIDIA CUDA 11.6.1 샘플 설명(Interop 개념 참고)](https://docs.nvidia.com/cuda/archive/11.6.1/cuda-samples/index.html)
- [NVIDIA CUDA 12.4 Programming Guide](https://docs.nvidia.com/cuda/archive/12.4.0/cuda-c-programming-guide/index.html)

## 검증 범위

저장소와 예제 설명을 기반으로 정리했으며 사용자 PC에서 실제 다운로드 및 빌드를 실행한 것은 아니다. 특히 구형 샘플의 프로젝트 설정, CUDA 12.4의 설치 상태와 툴셋 버전, DX12 예제의 NuGet 의존성은 실행 시 확인이 필요하다.
