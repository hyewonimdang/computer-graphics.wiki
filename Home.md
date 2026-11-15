# 두 사진에서 3D로 — 스테레오 복원 점군의 표면 렌더링과 페인트 연출

> 스테레오 사진 한 쌍에서 복원한 점들이 **물감 방울처럼 날아와 착지하고, 조명과 그림자를 받는 3D 표면을 이루는 과정**을 브라우저에서 보여 주는 컴퓨터 그래픽스 팀 프로젝트입니다.

이 문서는 `develop` 브랜치의 커밋 [`669d8d0`][commit] (2026-11-15) 코드를 기준으로 작성했습니다. 본문의 코드 링크는 모두 이 커밋에 고정되어 있어, 이후 브랜치가 바뀌어도 설명과 코드가 어긋나지 않습니다.

| | |
|---|---|
| **저장소** | [hyewonimdang/computer-graphics][repo] |
| **팀원** | 권건호 (A · 데이터 파이프라인) · 양혜원 (B · 렌더링 코어) · 임유빈 (C · 연출과 화면) |
| **실행 환경** | Python 3.11, Node.js 22 이상, WebGL2 지원 브라우저 |
| **기획·회의 기록** | [Notion 프로젝트 페이지][notion] |

## 목차

1. [한눈에 보기](#1-한눈에-보기)
2. [주제가 정해진 과정과 피드백 반영](#2-주제가-정해진-과정과-피드백-반영)
3. [직접 구현한 것과 라이브러리가 하는 것](#3-직접-구현한-것과-라이브러리가-하는-것)
4. [전체 구조](#4-전체-구조)
5. [그래픽스 구현 ① 변환과 카메라](#5-그래픽스-구현--변환과-카메라)
6. [그래픽스 구현 ② 표면 splat과 조명](#6-그래픽스-구현--표면-splat과-조명)
7. [그래픽스 구현 ③ 다중 패스: 그림자, 블렌딩, EDL](#7-그래픽스-구현--다중-패스-그림자-블렌딩-edl)
8. [그래픽스 구현 ④ 페인트 연출](#8-그래픽스-구현--페인트-연출)
9. [입력 데이터: 스테레오 복원 파이프라인](#9-입력-데이터-스테레오-복원-파이프라인)
10. [검증](#10-검증)
11. [실행 방법](#11-실행-방법)
12. [역할과 기여](#12-역할과-기여)
13. [한계와 남은 일](#13-한계와-남은-일)

---

## 1. 한눈에 보기

사용자가 브라우저에서 보는 흐름은 다음과 같습니다.

1. **촬영 인트로** — 뷰파인더에 왼쪽·오른쪽 카메라 사진이 차례로 찍힙니다.
2. **왼쪽 사진에서 점 꺼내기** — 3D 공간에 세워진 왼쪽 사진이 파란 물감으로 물들며 녹아내리고, 사진의 픽셀들이 포물선을 그리며 날아가 자기 3D 위치에 착지합니다. 착지한 자리에는 작은 방울이 튑니다.
3. **오른쪽 사진에서 점 꺼내기** — 같은 과정을 분홍 물감으로 반복해 나머지 표면을 채웁니다.
4. **마름** — 착지한 물감이 퍼졌다 가라앉고, 물감 색이 빠지면서 원래 RGB가 드러납니다.
5. **완성된 3D 맵** — 오빗 카메라로 돌려 보며 표시 모드, 광원, 그림자, 블렌딩, 깊이 윤곽, 패스별 디버그 뷰를 전환합니다.

연출의 마지막 프레임이 곧 완성된 3D 장면입니다. 연출용 장면과 결과용 장면을 따로 만들지 않고, 같은 점 데이터와 같은 splat 셰이더가 시간에 따라 다른 상태를 그립니다.

핵심 구현은 네 가지입니다.

- **변환과 카메라를 직접 계산합니다.** 카메라 내부 행렬에서 투영 행렬을 만들고, 뷰 행렬·역행렬·직교 투영·오빗 조작을 Three.js의 카메라 클래스 없이 구현했습니다.
- **점을 표면으로 그립니다.** 각 점의 법선에 수직인 접평면 위에 미터 단위 원판을 펼치고, Blinn-Phong 조명과 젖음→마름 재질을 GLSL로 계산합니다.
- **렌더 패스를 직접 구성합니다.** 광원 시점 깊이 패스(Shadow Mapping + 3×3 PCF), 최전면 깊이 패스, 가우시안 가중 누적 패스, 합성 패스(EDL, 2×2 디버그 뷰)의 순서와 셰이더를 모두 직접 작성했습니다.
- **복원 과정을 GPU 파티클로 연출합니다.** 비행 궤적, 깊이 순서에 따른 출발 시각, 착지 퍼짐, 튀는 방울, 사진이 녹는 효과를 모두 버텍스·프래그먼트 셰이더에서 계산합니다.

## 2. 주제가 정해진 과정과 피드백 반영

처음 제안(2026-10-09)은 "스테레오 카메라와 LiDAR를 이용한 실시간 3D 환경 재구성과 시각화"였습니다. 제안 평가에서 다음 지적을 받았습니다.

- 핵심 기술이 센서 정합·위치 추정·3D 매핑에 몰려 있어 **컴퓨터 그래픽스 과제로서의 기술 목표가 불명확**하다.
- 기존 라이브러리를 활용한 3D 재구성 외에 **직접 구현할 그래픽스 기술이 무엇인지** 밝혀야 한다.

이후 방향을 스테레오 영상 기반 복원과 렌더링으로 좁혔고, 다시 받은 피드백의 요지는 "시차 추정과 삼각측량은 컴퓨터 비전 성격이 강하다. 점군을 출력하고 정확도 수치를 제시하는 데 그치면 그래픽스 과제로 평가하기 어렵다. 셰이더를 활용한 시각 효과·애니메이션, 또는 라이브러리에 의존하지 않는 렌더링 파이프라인과 3D 뷰어의 직접 구현을 보여 달라. 라이브러리가 하는 부분과 직접 구현한 부분을 명확히 구분하라"였습니다.

각 지적을 다음과 같이 반영했습니다.

| 피드백 | 반영한 내용 | 근거 코드 |
|---|---|---|
| 센서 정합·위치 추정 중심이라 그래픽스 목표가 불명확하다 | LiDAR와 SLAM을 범위에서 뺐습니다. LiDAR는 복원 결과를 점검하는 독립 검증에만 쓰고 복원·렌더링에는 쓰지 않습니다. | [`kitti_pipeline.py`][kitti] |
| 직접 구현할 그래픽스 기술을 구체화하라 | 표면 splat, Blinn-Phong, Shadow Mapping, 다중 패스 블렌딩, EDL을 GLSL로 직접 작성했습니다. | [`splats.js`][splats], [`effects.js`][effects] |
| 렌더링 파이프라인과 뷰어의 주요 기능을 직접 구현하라 | 투영·뷰·역행렬·직교 투영과 오빗 카메라를 직접 구현했습니다. 셰이더는 `RawShaderMaterial`이라 Three.js가 넣어 주는 행렬 uniform을 쓰지 않습니다. | [`camera.js`][camera] |
| 페인트 연출이 그래픽스 관점에서 더 의미 있다 | 사진의 픽셀이 물감 방울이 되어 3D 위치로 날아가 착지하는 연출을 GPU 파티클로 구현했습니다. | [`stereo-transition.js`][transition] |
| 라이브러리와 직접 구현을 구분하라 | 아래 3장의 표로 영역별로 구분했습니다. | — |
| 정확도 수치 나열에 그치지 말라 | 수치는 10장에 근거로만 두고, 시연은 표시 모드 전환·광원 이동·패스별 디버그 뷰 등 렌더링 결과를 중심으로 구성했습니다. | [`index.html`][index] |

## 3. 직접 구현한 것과 라이브러리가 하는 것

### 렌더러 (JavaScript, GLSL)

| 영역 | Three.js가 하는 일 | 직접 구현한 것 |
|---|---|---|
| 그래픽스 API | WebGL 컨텍스트 초기화, GPU 버퍼 업로드, 렌더 타깃(FBO)·깊이 텍스처 생성, 드로 호출 | 표면 splat·그림자·누적·합성 패스의 모든 GLSL 셰이더와 패스 실행 순서 |
| 변환·카메라 | 직접 계산한 행렬 값을 담아 두는 `THREE.Camera` 객체 | 내부 행렬 기반 투영 행렬, lookAt 뷰 행렬, 4×4 역행렬, 직교 투영, 오빗 카메라와 포인터 입력 |
| 표면 표현 | 인스턴싱용 지오메트리 컨테이너 | 법선 방향 원판 splat, 원형 경계 `discard`, 주변 간격 기반 반경 추정 |
| 조명·그림자 | — | Blinn-Phong, 젖음→마름 재질, Shadow Mapping(직교 깊이 패스, 기울기 비례 bias, 3×3 PCF) |
| 후처리 | 전체 화면 사각형 지오메트리 | 최전면 깊이 기준 가우시안 가중 블렌딩, EDL, 2×2 패스별 디버그 뷰 |
| 연출 | 텍스처 로딩, 사진 평면 지오메트리, 연출용 셰이더에 넣어 주는 투영·모델뷰 uniform | 비행 궤적, 깊이 순 출발 시각, 착지 퍼짐과 튀는 방울, 사진 녹이기, 물방울 꼬리 모양, 단계 전환 상태 기계 |

연출용 셰이더([`stereo-transition.js`][transition])는 `ShaderMaterial`을 써서 Three.js가 `projectionMatrix`와 `modelViewMatrix`를 넣어 줍니다. 다만 그 값은 [`viewer.js`][viewer]에서 직접 계산한 투영·뷰 행렬을 카메라 객체에 복사한 것이므로, 화면에 쓰이는 변환은 모두 [`camera.js`][camera]에서 나옵니다. `OrbitControls`, `PerspectiveCamera`, Three.js 내장 조명·그림자·재질은 사용하지 않습니다.

### 데이터 파이프라인 (Python)

| 영역 | 라이브러리가 하는 일 | 직접 구현한 것 |
|---|---|---|
| 정류 | OpenCV: 계산된 좌표로 픽셀을 옮기는 `remap`, 크기 조절 | 정류 기하(공통 회전, 새 내부 행렬, 기선) 계산 |
| 시차 추정 | OpenCV: BGR→회색 변환 | 5×5 Census, 경계 보존 비용 집계, 8방향 SGM, 적응형 P2, 서브픽셀 보간, 좌우 일관성 검사와 신뢰도 필터 |
| 3D 복원 | NumPy: SVD와 행렬 연산 | DLT 삼각측량 행렬 구성, 깊이 범위 필터, voxel 대표점 선택 |
| 표면 속성 | NumPy: 선형계 풀이 | 깊이 연결 이웃 탐색, Huber IRLS 평면 적합으로 구한 법선, 미터 단위 splat 반경 |
| 전달 | websockets: 전송 계층 | 32바이트 바이너리 레코드 규약(STP1, SRF1), 청크·ACK 순서, JavaScript 디코더 |

OpenCV의 SGBM, Open3D의 법선 추정 같은 완성 함수로 핵심 계산을 대체하지 않았습니다. 카메라 보정 도구([`calibration_tools.py`][calib])와 초기 희소 매칭 단계(ORB, RANSAC)에는 OpenCV 함수를 그대로 사용합니다.

## 4. 전체 구조

```mermaid
flowchart LR
  subgraph A["A · 데이터 파이프라인 (Python)"]
    A1["스테레오 사진 한 쌍"] --> A2["정류"]
    A2 --> A3["Census + 8방향 SGM<br/>시차"]
    A3 --> A4["DLT 삼각측량<br/>XYZ, RGB"]
    A4 --> A5["voxel 대표점 선택"]
    A5 --> A6["법선 · 반경<br/>Huber IRLS 평면"]
  end
  A5 -- "new_points.bin (STP1)" --> B1
  A6 -- "surface.bin (SRF1)" --> B1
  A2 -- "정류 사진 2장, frame.json" --> C1
  subgraph R["렌더러 (브라우저, WebGL2)"]
    B1["디코더 · point_id 대조"] --> B2["B · 표면 splat 셰이더"]
    C1["C · 사진 패널과 물감 파티클"] -- "진행률 uniform" --> B2
    B2 --> B3["B · 다중 패스 합성<br/>그림자 · 블렌딩 · EDL"]
  end
```

A와 B·C 사이의 약속은 두 개의 32바이트 레코드입니다. 같은 `point_id`로 두 파일을 연결하며, 렌더러는 시작할 때 개수와 `point_id` 순서를 대조해 어긋나면 실행을 멈춥니다([`splats.js` L193-L197][splats-create]).

| 규약 | 한 레코드의 내용 | 쓰임 |
|---|---|---|
| **STP1** | XYZ(m), RGB, 정류 영상 좌표 (u, v), 시차, 신뢰도, `point_id` | 점의 위치와 색. (u, v)와 시차는 연출에서 사진 위 출발점을 계산하는 데 다시 씁니다. |
| **SRF1** | 단위 법선, 반경(m), support, 유효 flags, `point_id` | 접평면 원판의 방향과 크기. 법선이 무효인 점은 flags로 구분해 작은 RGB 점으로 그립니다. |

좌표는 A의 카메라 규약(+X 오른쪽, +Y 아래, +Z 앞)에서 뷰어 규약(+Y 위, 카메라가 −Z를 봄)으로 한 번만 바꿉니다. 점과 법선에는 (X, −Y, −Z)를, 카메라 포즈에는 F·T·F (F = diag(1, −1, −1, 1))를 적용합니다([`camera.js` L118-L122][camera-pose]).

```text
renderer/
  camera.js             B  변환 행렬과 오빗 카메라
  splats.js             B  표면 splat 셰이더 (C의 착지·건조 계산 포함)
  effects.js            B  렌더 패스 구성: 그림자, 누적, 합성
  spacing.js            B  주변 간격 기반 반경 추정
  stereo-transition.js  C  사진 패널, 물감 파티클, 튀는 방울, 단계 전환
  viewer.js             B·C  데이터 로드, UI 연결, 렌더 루프
  index.html, intro.css C  촬영 인트로와 컨트롤 화면
stereo_reconstruction/  A  복원 파이프라인, 테스트, 규약 문서, JS 디코더
validation/             A  고정 샘플 비교 수치와 테스트 기록
```

## 5. 그래픽스 구현 ① 변환과 카메라

구현 파일: [`renderer/camera.js`][camera]

### 카메라 내부 행렬에서 투영 행렬 만들기

시야각을 임의로 정하지 않고, 복원에 쓴 정류 카메라의 내부 행렬 K(fx, fy, cx, cy)에서 OpenGL 투영 행렬을 직접 만듭니다. 그래서 화면의 화각과 종횡비가 촬영 카메라와 같고, 카메라를 촬영 위치에 두면 복원된 점이 사진의 픽셀 위치에 그대로 투영됩니다([L53-L64][camera-proj]). 연출이 있을 때의 시작 시점은 사진과 맵이 함께 보이는 조망 위치입니다.

```text
m[0]  = 2·fx / W                 m[8]  = 1 − 2·(cx + 0.5) / W
m[5]  = 2·fy / H                 m[9]  = 2·(cy + 0.5) / H − 1
m[10] = −(f + n) / (f − n)       m[14] = −2·f·n / (f − n)        m[11] = −1
```

- 픽셀 중심이 정수 좌표에 있다는 규약에 맞춰 주점에 0.5를 더합니다.
- 영상의 v는 아래로 증가하므로 y 부호를 뒤집어 NDC의 +y가 위를 향하게 합니다.
- 깊이 항은 표준 OpenGL 규약이어서, 합성 패스에서 하드웨어 깊이를 미터 단위 거리로 되돌리는 식과 맞물립니다.

### 뷰 행렬, 역행렬, 직교 투영

- `lookAt`: 시선의 반대 방향을 카메라 +Z로 두고 외적으로 직교 기저를 만든 뒤, 회전의 전치와 −R·eye로 월드→카메라 행렬을 구성합니다([L78-L88][camera-lookat]).
- `invert`: 여인수 전개로 일반 4×4 역행렬을 구합니다. 특이 행렬이면 `null`을 돌려줍니다([L23-L49][camera-invert]).
- `orthographic`: 그림자 맵의 방향광 카메라에 씁니다([L66-L76][camera-ortho]).

행렬은 WebGL 규약대로 열 우선 `Float32Array(16)`이며, 계산 결과를 셰이더의 `uProjection`, `uView`, `uCameraPosition` uniform으로 직접 넘깁니다.

### 오빗 카메라

target 주위를 yaw, pitch, distance로 공전합니다([L128-L195][camera-orbit]). 브라우저 포인터 이벤트만 사용합니다.

| 조작 | 계산 |
|---|---|
| 드래그 회전 | 화면 너비를 한 바퀴(2π), 높이를 반 바퀴(π)로 대응. pitch는 ±1.5 rad로 제한해 뒤집힘을 막음 |
| 휠 확대 | `distance × exp(deltaY × 0.001)`. 거리에 비례해 변하므로 가까이서도 멀리서도 같은 감도 |
| 오른쪽 드래그 또는 Shift+드래그 이동 | target 깊이에서 화면 한 픽셀이 차지하는 길이 `2·distance / (m[5] × 화면 높이)`만큼 target을 이동 |
| 카메라 초기화 | 촬영 시점 또는 사진과 맵이 함께 보이는 조망 시점으로 복귀 |

공전 기준축은 월드 축이 아니라 촬영 카메라의 위쪽 방향과 초기 시선으로 정합니다. 그래서 카메라가 기울어진 데이터에서도 회전이 자연스럽습니다.

## 6. 그래픽스 구현 ② 표면 splat과 조명

구현 파일: [`renderer/splats.js`][splats], [`renderer/spacing.js`][spacing]

### 점을 접평면 원판으로 펼치기

점군을 화면 공간의 사각형 점으로만 그리면 가까이 갈수록 틈이 벌어지고 표면의 방향을 알 수 없습니다. 이 렌더러는 점마다 **법선에 수직인 평면 위에 미터 단위 반지름의 원판**을 그립니다([버텍스 셰이더 L118-L124][splats-disc]).

```glsl
vec3 normalDir = normalize(surfaceNormal);
vec3 axis      = abs(normalDir.y) < 0.9 ? vec3(0,1,0) : vec3(1,0,0);   // 법선과 평행하지 않은 보조축
vec3 tangent   = normalize(cross(axis, normalDir));
vec3 bitangent = cross(normalDir, tangent);
p += radius * (disc.x * tangent + disc.y * bitangent);                  // disc는 [-1,1]² 사각형의 꼭짓점
```

- 사각형 하나(삼각형 2개)를 **인스턴싱**해 점 하나당 한 번씩 그립니다. 위치·법선·반경·색·착지 시각 등은 인스턴스 속성입니다([L193-L239][splats-create]).
- 프래그먼트 셰이더는 `dot(disc, disc) > 1.0`인 픽셀을 버려 원형 경계를 만듭니다([L146][splats-frag]).
- 반경이 월드 단위이므로 원근 투영에서 자연스럽게 크기가 줄고, 비스듬한 표면에서는 타원으로 보입니다.
- 법선이 무효인 점은 접평면을 만들 수 없으므로 화면 공간의 작은 점으로 그립니다.

표시 모드는 네 가지입니다: RGB 점, 표면 법선(단위 법선을 [0, 1] 색으로 매핑), RGB splat, 조명 splat.

### Blinn-Phong과 젖음→마름 재질

조명 splat 모드의 프래그먼트 셰이더입니다([L149-L167][splats-light]).

```text
diffuse  = max(N·L, 0) × 그림자 가시성
H        = normalize(L + V)
specular = (N·H)^shininess × 정반사 강도 × 그림자 가시성 × (1 − wetPhoto)
ambient  = mix(0.34, 0.68, wetPhoto) × mix(0.45, 1.0, 그림자 가시성)
색       = 선형RGB × (ambient + mix(0.8, 0.30, wetPhoto) × diffuse) + specular
```

- sRGB 색을 2.2 제곱으로 선형화해 조명을 계산하고, 마지막에 다시 감마를 적용합니다.
- `wetPhoto`는 물감이 덮여 있는 정도입니다(8장). 젖어 있는 동안에는 주변광 비중을 높이고 확산광과 정반사를 눌러 물감 색이 고르게 보이게 하고, 마르면 표면 방향에 따른 명암이 살아납니다.
- 마른 표면의 광택 지수는 8, 정반사 강도는 0.03입니다. 셰이더에는 착지 시각으로 광택을 8에서 64까지 높이는 항도 있는데, 이는 초기 시제품의 연출에서 쓰던 것으로 현재 화면에서는 작동하지 않습니다(13장).
- 그늘에서는 주변광도 절반 가까이 줄여 그림자의 경계가 분명히 보이게 했습니다.

광원 방위와 높이 슬라이더를 움직이면 같은 도로와 벽이 표면 방향에 따라 다르게 밝아집니다. 법선이 실제로 조명에 쓰이고 있음을 확인하는 가장 직접적인 시연입니다.

### 주변 간격 기반 반경

A가 준 반경은 관측된 픽셀 하나의 footprint라서 점을 솎아낸 데이터에서는 원판 사이에 틈이 남습니다. 모든 원판을 같은 배율로 키우면 물체 경계 밖으로 번집니다. [`spacing.js`][spacing]는 점마다 적절한 반경을 따로 추정합니다.

1. 정류 영상에서 반경 8픽셀 안의 이웃을 찾습니다.
2. 같은 접평면 위에 있고(평면 잔차가 2.5 cm 또는 깊이의 0.9% 이하) 법선이 비슷한(내적 0.75 이상) 이웃만 남깁니다.
3. 상하좌우 네 구역별로 가장 가까운 이웃까지의 3D 거리를 구합니다. 세 구역 이상에 이웃이 있어야 추정합니다.
4. 깊이 단차가 관측된 방향으로는 그 경계까지의 거리로 반경을 제한하고, 원래 반경의 4배를 넘지 않게 합니다.

UI에서 보정 강도 0%(원래 반경)부터 100%(추정 반경)까지 선형 보간해 비교할 수 있습니다.

### 점 개수 비교

`point_id`의 정수 해시로 점마다 [0, 1) 값을 미리 부여하고, 버텍스 셰이더에서 기준값보다 큰 점을 화면 밖으로 보냅니다([L188-L190][splats-lots]). 재생할 때마다 같은 부분집합이 선택되므로 전체, 1/2, 1/4에서의 FPS를 같은 조건으로 비교할 수 있습니다.

## 7. 그래픽스 구현 ③ 다중 패스: 그림자, 블렌딩, EDL

구현 파일: [`renderer/effects.js`][effects]

Three.js에는 렌더 타깃 생성과 드로 호출만 맡기고, 어떤 패스를 어떤 순서로 어떤 셰이더로 그릴지는 직접 정합니다([`draw` L176-L202][effects-draw]).

```mermaid
flowchart LR
  S["① 그림자 깊이<br/>광원 시점 · 직교 투영<br/>2048² 깊이 텍스처"] --> N
  N["② 최전면 색 · 깊이<br/>카메라 시점"] --> NR["③ 법선 버퍼<br/>디버그 뷰용"]
  NR --> W["④ 가중 누적<br/>half-float · 가산 블렌딩"]
  W --> C["⑤ 합성<br/>정규화 · EDL · 2×2 디버그"]
```

후처리와 디버그가 모두 꺼져 있으면 ②~⑤를 건너뛰고 화면에 바로 그립니다.

### Shadow Mapping

- **광원 카메라**: 방향광이므로 장면 경계 구를 덮는 직교 투영을 씁니다. 눈 위치는 장면 중심에서 광원 방향으로 반지름의 2배만큼 떨어진 곳입니다([L31-L65][effects-shadow]).
- **깊이 패스**: 같은 splat 버텍스 셰이더를 광원의 투영·뷰 행렬로 실행해 2048² 깊이 텍스처에 기록합니다.
- **틈 메우기**: 점군은 원판 사이가 비어 있어 그림자가 체처럼 샙니다. 그림자를 드리우는 쪽(캐스터)의 원판만 3배로 키웁니다. 화면에 보이는 원판 크기는 그대로입니다.
- **비교와 필터**: 프래그먼트의 월드 위치를 광원 클립 공간으로 옮겨 저장된 깊이와 비교합니다. 3×3 PCF로 9번 샘플링해 경계를 부드럽게 합니다([`splats.js` L32-L52][splats-shadow]).
- **bias**: `shadowBias × (1.5 − N·L)`. 표면이 광원에 비스듬할수록 bias를 키워 자기 그림자 얼룩(shadow acne)을 줄입니다.

"그림자 시연" 버튼은 광원을 장면 앞쪽 낮은 위치(방위 150°, 높이 0.25)로 옮겨 긴 그림자가 도로에 드리우는 상태를 바로 보여 줍니다.

### 다중 패스 가우시안 블렌딩

불투명 원판을 깊이 테스트만으로 그리면 겹치는 원판의 경계가 비늘처럼 보입니다. 같은 표면에 속한 조각들의 색을 가중 평균해 매끄럽게 만듭니다([L67-L84][effects-blend]).

1. 최전면 패스에서 픽셀별로 가장 앞의 깊이를 구합니다.
2. 누적 패스에서 모든 조각을 다시 그리되, 최전면에서 **1.5 cm 또는 깊이의 0.3% 중 큰 값**보다 뒤에 있는 조각은 버립니다. 뒤쪽 표면의 색이 앞 표면에 섞이지 않게 하기 위해서입니다.
3. 남은 조각은 가중치 `exp(−2.5 · r²)`(r은 원판 중심에서의 거리)를 곱해 half-float 타깃에 가산 블렌딩합니다. RGB에는 가중 색을, 알파에는 가중치 합을 쌓습니다.
4. 합성 패스에서 RGB를 알파로 나눠 정규화합니다.

색은 선형 공간에서 평균합니다. 부동소수점 렌더 타깃을 지원하지 않는 장치에서는 이 옵션을 비활성화하고 이유를 표시합니다.

### EDL (Eye-Dome Lighting)

법선이 없어도 깊이 차이만으로 윤곽을 강조하는 후처리입니다([합성 셰이더 L86-L155][effects-composite]). 상하좌우 2픽셀 떨어진 네 이웃에 대해 `max(0, log(중심 거리 / 이웃 거리))`를 더하고, 색에 `max(0.45, exp(−2 × 합))`를 곱합니다. 이웃이 더 가까울수록(자신이 뒤쪽일수록) 어두워져 물체의 앞뒤 관계가 드러납니다.

### 패스별 디버그 뷰

화면을 넷으로 나눠 중간 결과를 동시에 보여 줍니다([합성 셰이더 L86-L155][effects-composite]).

| 왼쪽 위 | 오른쪽 위 |
|---|---|
| 최전면 깊이 (가까울수록 밝음, 40 m 기준). Shadow Mapping이 켜져 있으면 **광원 시점 깊이** | 법선 버퍼 |
| **왼쪽 아래** | **오른쪽 아래** |
| 블렌딩 누적 가중치 (원판이 많이 겹칠수록 밝음) | 최종 합성 |

하드웨어 깊이는 비선형이므로 `n·f / mix(f, n, d)`로 미터 단위 거리로 되돌려 사용합니다.

## 8. 그래픽스 구현 ④ 페인트 연출

구현 파일: [`renderer/stereo-transition.js`][transition], [`renderer/splats.js`][splats], [`renderer/viewer.js`][viewer]

### 단계 전환

```mermaid
stateDiagram-v2
  direction LR
  [*] --> ready
  ready --> left: ① 왼쪽 사진에서 점 꺼내기
  left --> rightReady: 5.3초
  rightReady --> right: ② 오른쪽 사진에서 점 꺼내기
  right --> reveal: 5.3초
  reveal --> complete: 1.25초
  complete --> ready: 처음부터
```

상태 기계는 CPU에서 두 개의 진행률(왼쪽, 오른쪽)만 갱신해 `paintBuild` uniform으로 넘깁니다. 수만 개 점의 위치·크기·색은 전부 셰이더가 이 두 값에서 계산합니다. 프레임마다 CPU에서 GPU로 다시 올리는 버퍼가 없고, 같은 진행률은 항상 같은 화면을 만듭니다.

### 점마다 다른 출발 시각

모든 점이 한꺼번에 날아가면 덩어리로 보입니다. 카메라에 가까운 점부터 출발하도록 점별 비행 진행률을 정의했습니다([`splats.js` L18-L21][splats-flight]).

```text
flight = (progress − (0.065 + 0.31 × depthOrder)) / 0.36
```

`depthOrder`는 촬영 카메라 기준 깊이를 0(가장 가까움)에서 1(가장 멂)로 정규화한 인스턴스 속성입니다. `flight`가 0보다 작으면 아직 사진 속에 있고, 0에서 1 사이면 비행 중이며, 1을 넘으면 착지한 것입니다. 이 함수 하나를 비행 파티클, 튀는 방울, 표면 splat이 공유하므로, 입자가 도착하는 순간에 그 자리의 표면이 나타나고 방울이 튑니다.

### 사진에서 3D 위치까지의 비행

- **출발점**: 각 점의 정류 영상 좌표 (u, v)를 3D 공간에 세운 사진 패널 위의 위치로 바꿉니다. 오른쪽 사진의 좌표는 `u − 시차`로 구합니다. 스테레오 대응 관계를 연출에 그대로 사용한 것입니다([L235-L343][transition-create]).
- **궤적**: 출발점과 도착점을 선형 보간한 위치에 포물선 `4t(1 − t)`를 더합니다. 최고 높이와 좌우 흔들림은 점마다 해시 값으로 다르게 줍니다([L67-L150][transition-points]).
- **방울 모양**: 프래그먼트 셰이더에서 `gl_PointCoord`로 원을 그리되, 비행 후반에는 한쪽을 좁혀 꼬리가 달린 물방울 모양으로 바꿉니다([L67-L150][transition-points]).
- **색**: 사진의 원래 픽셀 색에 물감 색(왼쪽은 파랑, 오른쪽은 분홍)을 83% 섞습니다. 두 그룹은 시연을 위해 나눈 것입니다. 왼쪽 영상에서의 가로 위치가 53% 미만인 점은 왼쪽 사진(파랑)에서, 나머지는 오른쪽 사진(분홍)에서 출발합니다. 점 하나의 3D 좌표는 언제나 두 사진의 대응으로 계산한 것이며, 한 사진이 맵의 절반을 따로 만드는 것은 아닙니다.

### 사진 녹이기

사진 패널의 프래그먼트 셰이더는 픽셀 높이마다 사라지기 시작하는 시각을 다르게 줍니다. 먼저 물감 색으로 물들고, 입자의 출발 지연과 같은 상수(0.065, 0.31)를 깊이 순서 대신 픽셀 높이에 적용해 차례로 투명해집니다([L23-L64][transition-panel]). 입자의 출발 시각과 정확히 같지는 않지만, 사진이 그냥 사라지는 것이 아니라 점으로 분해되어 날아간다는 인상을 줍니다.

### 착지: 퍼짐, 튀는 방울, 마름

착지 이후는 B의 표면 splat 셰이더가 이어받습니다([`splats.js` L82-L97][splats-landing]).

| 효과 | 계산 |
|---|---|
| 표면 드러내기 | `coverage = smoothstep(1.0, 1.12, flight)`. 도착 전에는 해당 점을 그리지 않음 |
| 퍼졌다 가라앉기 | 착지 직후 원판 반경이 최대 1.65배까지 커졌다가 원래 크기로 돌아옴 |
| 마름 | `wetPhoto = 1 − smoothstep(1.18, 1.72, flight)`. 물감 색 비중이 줄며 원래 RGB가 드러남 |
| 젖은 표면의 조명 | 젖어 있는 동안 주변광 비중을 높이고 정반사를 눌러 물감이 덮인 느낌을 줌 |

착지점 일부에서는 작은 방울이 5개씩 튑니다([L153-L232][transition-splash]). 표면 법선으로 접평면 기저를 만들고, 방울마다 다른 각도로 표면을 따라 퍼지면서 법선 방향으로 포물선을 그리며 솟았다 떨어집니다. 6장의 원판과 같은 방법으로 기저를 구하므로 벽에서는 옆으로, 도로에서는 위로 튑니다.

### 촬영 인트로

뷰어에 들어가기 전, 뷰파인더 화면에 좌우 사진이 셔터 플래시와 함께 차례로 찍힙니다([`viewer.js` L27-L75][viewer-intro]). 운영체제의 "동작 줄이기" 설정이 켜져 있으면 플래시를 약하고 짧게 줄입니다.

## 9. 입력 데이터: 스테레오 복원 파이프라인

구현 폴더: [`stereo_reconstruction/`][sr]

이 장은 렌더러에 들어가는 데이터가 어떻게 만들어지는지 요약합니다. 복원 자체는 컴퓨터 비전 영역이므로 프로젝트의 평가 중심은 5~8장이며, 여기서는 **렌더링 품질을 좌우하는 법선과 반경**에 초점을 둡니다.

| 단계 | 내용 | 코드 |
|---|---|---|
| 정류 | 두 카메라의 영상 행을 맞춥니다. 공통 회전과 새 내부 행렬을 직접 계산합니다. | [`dense_stereo.py`][dense] |
| 매칭 비용 | 5×5 Census 서명의 해밍 거리와 제한된 밝기 차이를 더하고, 영상 경계를 넘지 않는 3×3 가중 평균으로 집계합니다. | [`sgm_stereo.py` L73-L107][sgm-cost] |
| SGM | 8방향 경로 비용을 누적합니다. 밝기 경계에서는 P2를 낮춰 깊이 점프를 허용합니다. | [`sgm_stereo.py` L16-L70][sgm-agg] |
| 시차 선택 | 최소 비용 주변의 포물선 보간으로 서브픽셀 시차를 구하고, 좌우 일관성과 유일성으로 신뢰도를 계산합니다. | [`sgm_stereo.py` L110-L157][sgm-select] |
| 삼각측량 | 대응점마다 4×4 DLT 행렬을 구성하고 가장 작은 특이값의 우측 특이벡터로 XYZ를 구합니다. | [`triangulation.py`][tri] |
| 솎아내기 | 15 cm voxel마다 신뢰도가 가장 높은 실제 관측 하나를 남깁니다. 평균을 내지 않아 (u, v)와 시차가 유효하게 유지됩니다. | [`point_stream.py`][stream] |
| 법선·반경 | 아래 참고 | [`surface_attributes.py` L114-L197][surface] |

SGM의 경로 점화식은 다음과 같습니다.

```text
L_r(p, d) = C(p, d) + min( L_r(p−r, d),
                           L_r(p−r, d±1) + P1,
                           min_k L_r(p−r, k) + P2 ) − min_k L_r(p−r, k)
```

### 법선 추정: 조명 품질을 결정하는 부분

조명과 그림자는 법선이 정확해야 의미가 있습니다. 처음에는 상하좌우 이웃의 차분으로 법선을 구했는데, 한 픽셀의 깊이 노이즈에도 크게 흔들려 조명을 켜면 표면이 얼룩져 보였습니다. 이를 다음 방법으로 바꿨습니다.

1. 점 주변 7×7 영역에서, 중심에서 **깊이가 연속인 경로로 도달할 수 있는 이웃**만 모읍니다. 영역 안에 있어도 다른 깊이 층의 점은 제외되므로 물체 경계에서 두 표면이 섞이지 않습니다.
2. 평면 위의 점은 핀홀 영상에서 역깊이가 픽셀 좌표의 1차식 `1/z = a·u + b·v + c`가 된다는 성질을 이용해 3변수 회귀를 구성합니다.
3. 공간 가우시안 가중치와 Huber IRLS 3회 반복으로 이상치의 영향을 줄입니다.
4. 관측이 8개 미만이거나 한 줄로만 늘어서 있거나 잔차가 크면 적합을 거절하고 기존 차분 결과로 돌아갑니다.
5. 적합한 평면의 접선으로 splat 반경(미터)을 계산합니다. 점의 위치는 옮기지 않습니다.

## 10. 검증

수치는 [`validation/`][validation]에 원본 그대로 보존했습니다.

### 법선 개선의 효과

같은 KITTI 스테레오 복원 결과의 점 73,229개를 고정하고 법선 계산 방법만 바꿔 비교했습니다([`comparison.json`][comparison]).

| 항목 | 기존 차분 | 개선 (Huber IRLS 평면) |
|---|---:|---:|
| 유효 법선 비율 | 54.46% | 74.41% |
| 이웃 법선 각도 차이 중앙값 | 30.49° | 9.15° |
| 이웃 법선 각도 차이 90백분위 | 99.51° | 39.27° |
| 계산 시간 (한 번 측정) | 0.07초 | 1.48초 |

실제 영상에는 정답 법선이 없으므로 위 각도 차이는 정확도가 아니라 노이즈와 연속성을 보는 대리 지표입니다. 정답을 아는 합성 장면(방향과 깊이가 다른 두 평면, 깊이 노이즈 0.4%, 결측 약 12%)에서 따로 확인했습니다.

| 항목 | 기존 차분 | 개선 |
|---|---:|---:|
| 정답 법선 오차 중앙값 | 33.86° | 4.82° |
| 정답 법선 오차 90백분위 | 55.63° | 8.98° |
| 깊이 경계 부근 오차 중앙값 | 34.48° | 4.73° |
| 깊이 경계 부근 유효 관측 | 304 / 330 | 329 / 330 |

유효 법선이 늘어난 만큼 원판으로 그려지는 점이 늘고, 이웃 법선이 고르게 정렬되어 조명을 켰을 때 표면의 얼룩이 줄어듭니다.

### 자동 테스트와 규약 검증

- Python 단위·통합 테스트 61개가 Python 3.8과 3.11에서 모두 통과했습니다([기록][tests311]). 삼각측량, SGM, 법선, 스트리밍 규약, KITTI 파이프라인을 다룹니다.
- JavaScript 디코더가 Python이 쓴 바이너리를 그대로 읽는지 두 데이터셋(73,229점, 39,983점)으로 검증했습니다([`js_validation.json`][jsval]).
- 렌더러는 시작할 때마다 점과 표면 레코드의 개수와 `point_id` 순서를 대조합니다.
- 시연에 쓰는 KITTI 첫 프레임 입력은 점 39,983개이고, 그중 26,088개가 유효한 법선을 가집니다(`frame.json` 기록). 나머지는 작은 RGB 점으로 표시됩니다.

### 렌더러에서 직접 확인하는 방법

렌더러에는 결과를 눈으로 검증하는 도구가 들어 있습니다.

- **패스별 디버그 뷰**: 깊이, 법선, 누적 가중치, 최종 결과를 한 화면에서 비교합니다.
- **점 개수 선택과 FPS 표시**: 전체, 1/2, 1/4에서의 프레임 속도를 같은 부분집합으로 비교합니다. FPS는 0.5초마다 갱신됩니다.
- **URL 쿼리**: 컨트롤의 id를 쿼리로 주면 같은 설정을 재현할 수 있습니다. 예: `renderer/?shadowMap=1&debug=1&blend=1`. 그림자·디버그 설정은 "3D 맵 바로 보기"로 완성 단계에 들어가야 화면에 반영됩니다.

## 11. 실행 방법

저장소 루트에서 실행합니다. Windows에서는 Git Bash 기준입니다.

```bash
git clone https://github.com/hyewonimdang/computer-graphics.git
cd computer-graphics

# 1) Python 환경
cd stereo_reconstruction
python -m venv .venv
source .venv/bin/activate            # Windows Git Bash: source .venv/Scripts/activate
python -m pip install -r requirements.txt -r requirements-streaming.txt
python -m unittest discover -s tests

# 2) KITTI 첫 프레임 복원
python download_kitti_sample.py --output data/kitti --frames 0
python kitti_pipeline.py --root data/kitti --frames 0 --output runs/kitti_frame0
cd ..

# 3) 렌더러 입력 복사
npm ci --prefix renderer
FRAME_DIR=stereo_reconstruction/runs/kitti_frame0/frames/0000000000
mkdir -p renderer/data
cp "$FRAME_DIR/frame.json" "$FRAME_DIR/new_points.bin" "$FRAME_DIR/surface.bin" \
   "$FRAME_DIR/left_rectified.png" "$FRAME_DIR/right_rectified.png" renderer/data/

# 4) 서버 실행
python renderer/serve.py
```

브라우저에서 <http://127.0.0.1:8724/renderer/>를 엽니다.

- **정류 사진 두 장을 함께 복사해야 페인트 연출이 재생됩니다.** 사진이 없으면 인트로 화면에 사진을 찾을 수 없다는 안내가 나오고, 연출 없이 완성된 3D 맵을 바로 표시합니다.
- `serve.py`를 쓰는 이유: Windows의 기본 `python -m http.server`는 `.mjs` 파일을 `text/plain`으로 내보내 ES 모듈 로드가 막힙니다. MIME 타입을 바로잡은 정적 서버입니다.

| 컨트롤 | 동작 |
|---|---|
| ① 왼쪽 / ② 오른쪽 사진에서 점 꺼내기 | 해당 사진의 페인트 연출 시작 |
| 처음부터 / 3D 맵 바로 보기 | 연출 되돌리기 / 건너뛰기 |
| 표시 | RGB 점, 표면 법선, RGB splat, 조명 splat |
| 광원 방위·높이 | 방향광 회전 (0°가 카메라 뒤, ±180°가 장면 앞쪽) |
| Shadow Mapping, 그림자 시연 | 그림자 맵 켜기, 긴 그림자가 보이는 광원 위치로 이동 |
| 고정 배율 확대, 주변 간격 기반 반경 | 원판 반경 조절 방식 비교 |
| 다중 패스 블렌딩, 깊이 윤곽 (EDL) | 후처리 켜기 |
| 패스별 디버그 뷰, 점 개수 | 중간 버퍼 2×2 표시, FPS 비교용 솎아내기 |

## 12. 역할과 기여

역할은 저장소 [README][readme]의 담당표를, 구현 내용은 `develop`의 커밋 기록을 근거로 정리했습니다.

| 팀원 | 역할 | 구현한 내용 | 커밋 |
|---|---|---|---|
| **권건호** | A · 데이터 파이프라인 | 정류, Census·8방향 SGM, DLT 삼각측량, voxel 선택, Huber IRLS 법선과 반경, STP1·SRF1 규약과 JavaScript 디코더, 테스트 61개와 검증 기록. 렌더러의 첫 버전(표면 splat, 블렌딩·EDL, 주변 간격 반경, 붓질·페인트총 시제품)과 팀 역할 안내 | [`049dba0`][c1], [`53b540b`][c2] |
| **양혜원** | B · 렌더링 코어 | Three.js 카메라와 컨트롤을 직접 구현한 행렬과 오빗 카메라로 교체, 셰이더를 `RawShaderMaterial`로 전환, Shadow Mapping 깊이 패스와 3×3 PCF, 2×2 패스별 디버그 뷰, 그림자 시연 프리셋, Windows용 정적 서버, 직접 구현 범위 문서화 | [`c91e28b`][c3], [`f7ce0d1`][c4], [`78e44f8`][c5], [`5498534`][c6] |
| **임유빈** | C · 연출과 화면 | 스테레오 페인트 연출(사진 패널, 비행 파티클, 튀는 방울, 사진 녹이기), 단계 전환 상태 기계, 표면 셰이더의 착지 퍼짐·마름 연결, 촬영 인트로 화면과 UI, 팀 렌더러와의 통합 | [`669d8d0`][c7] |

역할이 만나는 지점은 다음과 같이 정했습니다.

- **A → B**: 32바이트 레코드 두 종류와 `point_id`. 단위는 미터, 법선은 단위 벡터, 무효 법선은 flags로 구분합니다. B는 좌표 변환을 한 번만 적용합니다.
- **B ↔ C**: C가 시간에 따른 진행률을 정하고, B의 셰이더가 그 값으로 점의 위치·크기·재질을 그립니다. 착지가 끝나면 위치는 A의 XYZ, 반경 배율은 1이 되어 연출의 마지막 프레임이 B의 완성 장면과 같아집니다. 비행 진행률 함수(`pointFlight`)를 [`splats.js`][splats]에 두고 C의 셰이더가 가져다 쓰는 방식으로 두 사람의 코드가 같은 시간축을 공유합니다.

B의 렌더러는 `feature/b-renderer` 브랜치에서 작업해 Pull Request(#2)로 합쳤고, 이후 `develop`에서 C의 연출과 통합했습니다. 회의록과 일정은 [Notion][notion]에 기록했습니다.

## 13. 한계와 남은 일

| 항목 | 현재 상태 |
|---|---|
| 실시간 처리 | 복원은 사전에 계산해 파일로 저장합니다. 실시간 처리를 달성한 구현이 아니며, 렌더러는 저장된 한 프레임을 읽습니다. WebSocket 스트리밍 서버와 수신 예제는 있지만 브라우저 렌더러에는 연결하지 않았습니다. |
| 여러 프레임 누적 | 파이프라인은 여러 프레임의 신규 점을 누적할 수 있으나 렌더러는 한 프레임만 표시합니다. 포즈는 데이터셋이 제공한 값을 쓰며 직접 추정하지 않습니다. |
| 빈 영역 | 관측되지 않은 영역은 채우지 않습니다. 원판 확대와 블렌딩은 관측된 점 사이의 틈을 줄일 뿐입니다. |
| 붓질·페인트총 연출 | 초기 시제품의 점별 순서 계산([`paint.js`][paint])과 셰이더 분기(착지 시각 기반 광택 포함)가 남아 있지만, 현재 `develop`의 화면에는 연결되어 있지 않습니다. 시연은 스테레오 페인트 연출로 진행합니다. [`renderer/README.md`][rreadme]의 붓질·페인트총 설명과 입력 복사 명령은 이 변경 이전 내용이라 갱신이 필요합니다. |
| 안티앨리어싱 | 후처리 패스는 단일 샘플 렌더 타깃을 쓰므로, 후처리를 켰을 때와 껐을 때 실루엣의 계단 현상이 조금 다릅니다. |
| 그림자 | 캐스터 원판을 3배로 키워 틈을 메우므로 그림자가 실제보다 조금 넓습니다. 연출 중에는 그림자 맵을 끄고 완성 단계에서만 켭니다. |
| 렌더러 테스트 | 자동 테스트는 Python 파이프라인과 디코더에만 있습니다. 렌더러는 디버그 뷰와 URL 쿼리로 수동 확인합니다. |
| Three.js 의존 | WebGL 초기화, 버퍼·렌더 타깃 관리, 드로 호출은 Three.js에 맡깁니다. 연출용 셰이더는 Three.js가 넣어 주는 행렬 uniform을 사용합니다(값은 직접 계산한 행렬). |

---

### 참고 자료

- H. Hirschmüller, "Stereo Processing by Semiglobal Matching and Mutual Information," IEEE TPAMI, 2008.
- R. Zabih, J. Woodfill, "Non-parametric Local Transforms for Computing Visual Correspondence," ECCV, 1994.
- M. Zwicker, H. Pfister, J. van Baar, M. Gross, "Surface Splatting," SIGGRAPH, 2001.
- L. Williams, "Casting Curved Shadows on Curved Surfaces," SIGGRAPH, 1978.
- W. T. Reeves, D. H. Salesin, R. L. Cook, "Rendering Antialiased Shadows with Depth Maps," SIGGRAPH, 1987.
- J. F. Blinn, "Models of Light Reflection for Computer Synthesized Pictures," SIGGRAPH, 1977.
- C. Boucheny, "Visualisation scientifique de grands volumes de données: Pour une approche perceptive," 박사학위 논문, 2009. (Eye-Dome Lighting)
- A. Geiger, P. Lenz, C. Stiller, R. Urtasun, "Vision meets Robotics: The KITTI Dataset," IJRR, 2013. 데이터 사용 조건은 [KITTI 공식 사이트](https://www.cvlibs.net/datasets/kitti/raw_data.php)를 따릅니다.

[repo]: https://github.com/hyewonimdang/computer-graphics
[notion]: https://branched-akubra-75a.notion.site/3f320b0c1cd180cbaeb3f69aac668256
[commit]: https://github.com/hyewonimdang/computer-graphics/commit/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad
[readme]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/README.md
[rreadme]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/README.md
[index]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/index.html
[paint]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/paint.js
[spacing]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/spacing.js
[camera]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/camera.js
[camera-invert]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/camera.js#L23-L49
[camera-proj]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/camera.js#L53-L64
[camera-ortho]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/camera.js#L66-L76
[camera-lookat]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/camera.js#L78-L88
[camera-pose]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/camera.js#L118-L122
[camera-orbit]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/camera.js#L128-L195
[splats]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/splats.js
[splats-flight]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/splats.js#L18-L21
[splats-shadow]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/splats.js#L32-L52
[splats-landing]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/splats.js#L82-L97
[splats-disc]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/splats.js#L118-L124
[splats-frag]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/splats.js#L146
[splats-light]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/splats.js#L149-L167
[splats-lots]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/splats.js#L188-L190
[splats-create]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/splats.js#L193-L239
[effects]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/effects.js
[effects-shadow]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/effects.js#L31-L65
[effects-blend]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/effects.js#L67-L84
[effects-composite]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/effects.js#L86-L155
[effects-draw]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/effects.js#L176-L202
[transition]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/stereo-transition.js
[transition-panel]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/stereo-transition.js#L23-L64
[transition-points]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/stereo-transition.js#L67-L150
[transition-splash]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/stereo-transition.js#L153-L232
[transition-create]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/stereo-transition.js#L235-L343
[viewer]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/viewer.js
[viewer-intro]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/viewer.js#L27-L75
[sr]: https://github.com/hyewonimdang/computer-graphics/tree/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/stereo_reconstruction
[kitti]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/stereo_reconstruction/kitti_pipeline.py#L33-L47
[calib]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/stereo_reconstruction/calibration_tools.py
[dense]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/stereo_reconstruction/dense_stereo.py
[sgm-agg]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/stereo_reconstruction/sgm_stereo.py#L16-L70
[sgm-cost]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/stereo_reconstruction/sgm_stereo.py#L73-L107
[sgm-select]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/stereo_reconstruction/sgm_stereo.py#L110-L157
[tri]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/stereo_reconstruction/triangulation.py#L21-L67
[stream]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/stereo_reconstruction/point_stream.py#L27-L66
[surface]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/stereo_reconstruction/surface_attributes.py#L114-L197
[validation]: https://github.com/hyewonimdang/computer-graphics/tree/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/validation
[comparison]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/validation/comparison.json
[jsval]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/validation/js_validation.json
[tests311]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/validation/tests_python311.txt
[c1]: https://github.com/hyewonimdang/computer-graphics/commit/049dba0
[c2]: https://github.com/hyewonimdang/computer-graphics/commit/53b540b
[c3]: https://github.com/hyewonimdang/computer-graphics/commit/c91e28b
[c4]: https://github.com/hyewonimdang/computer-graphics/commit/f7ce0d1
[c5]: https://github.com/hyewonimdang/computer-graphics/commit/78e44f8
[c6]: https://github.com/hyewonimdang/computer-graphics/commit/5498534
[c7]: https://github.com/hyewonimdang/computer-graphics/commit/669d8d0