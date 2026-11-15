# 두 사진에서 3D로

스테레오 카메라로 찍은 사진 두 장에서 3D 점군을 복원하고, 그 점들이 물감처럼 날아와 표면을 이루는 과정을 브라우저에서 보여 주는 프로젝트입니다. 컴퓨터 그래픽스 수업의 팀 과제로 만들었습니다.

복원한 점을 렌더링하는 데 가장 많은 시간을 썼습니다. 점만 그리면 가까이서 볼 때 틈이 드러나고 조명도 표현하기 어려웠습니다. 이를 보완하려고 점마다 표면 방향에 맞춘 작은 원판을 배치하고 조명과 그림자를 계산했습니다. 카메라 행렬, 셰이더, 렌더 패스도 직접 구현했습니다.

| | |
|---|---|
| 저장소 | [hyewonimdang/computer-graphics][repo] |
| 팀원 | 권건호, 양혜원, 임유빈 |
| 기준 코드 | `develop` 브랜치 [`669d8d0`][commit] (2026-11-15) |
| 실행 환경 | Python 3.11, Node.js 22 이상, WebGL2를 지원하는 브라우저 |
| 기획과 회의 기록 | [Notion][notion] |

본문의 코드 링크는 위 커밋에 고정했습니다. 브랜치가 바뀌어도 같은 코드와 줄을 참조합니다.

## 목차

- [화면에서 일어나는 일](#화면에서-일어나는-일)
- [주제를 바꾼 과정](#주제를-바꾼-과정)
- [어디까지 직접 만들었나](#어디까지-직접-만들었나)
- [구조](#구조)
- [변환과 카메라](#변환과-카메라)
- [점을 표면으로 그리기](#점을-표면으로-그리기)
- [그림자, 블렌딩, 깊이 윤곽](#그림자-블렌딩-깊이-윤곽)
- [페인트 연출](#페인트-연출)
- [점 데이터를 만드는 과정](#점-데이터를-만드는-과정)
- [검증](#검증)
- [실행 방법](#실행-방법)
- [역할](#역할)
- [한계](#한계)

## 화면에서 일어나는 일

페이지를 열면 뷰파인더 화면에서 왼쪽과 오른쪽 사진을 흰 섬광과 함께 한 장씩 보여 줍니다. 촬영 연출이 끝나면 "복원 시작" 버튼이 활성화됩니다.

복원 화면에는 사진 두 장이 3D 공간에 배치됩니다. "왼쪽 사진에서 점 꺼내기"를 누르면 왼쪽 사진이 파랗게 물들며 사라지고, 픽셀이 물방울처럼 포물선을 따라 각자의 3D 위치로 이동합니다. 착지할 때 작은 방울이 튀고 표면이 잠깐 번졌다가 가라앉습니다. 오른쪽 사진도 분홍 물감으로 같은 과정을 거쳐 나머지 점을 채웁니다. 물감이 마르면 파랑과 분홍이 사라지고 원래 장면의 색이 드러납니다.

연출이 끝나면 완성된 3D 맵이 남습니다. 마우스로 시점을 돌리고 표시 방식, 광원, 그림자, 후처리 설정을 바꿀 수 있습니다. 연출과 결과 화면은 같은 점 데이터와 셰이더를 사용하므로 마지막 프레임이 그대로 완성 화면이 됩니다.

## 주제를 바꾼 과정

처음 제안한 주제는 "스테레오 카메라와 LiDAR를 활용한 실시간 3D 환경 재구성 및 시각화"였습니다. 카메라와 LiDAR를 장착한 로봇이 이동하면서 지도를 만드는 것이 목표였습니다.

작업을 나눠 보니 센서 정합, 위치 추정, 3D 매핑 등 로보틱스와 컴퓨터 비전 작업이 대부분이었습니다. 그래픽스 수업 과제에 맞춰 LiDAR와 위치 추정을 제외하고, 스테레오 사진 한 쌍을 복원해 렌더링하는 것으로 범위를 줄였습니다.

시차 추정과 삼각측량도 컴퓨터 비전 작업이므로, 점군과 복원 정확도만 보여 주는 데 그치지 않도록 렌더링에 더 많은 시간을 쓰기로 했습니다. 제안서에 적었던 페인트 연출을 셰이더로 구현하고, 렌더링 파이프라인과 뷰어도 가능한 범위에서 직접 만들기로 했습니다. 라이브러리 사용 부분과 직접 구현한 부분은 문서에 구분했습니다. 이 과정에서 교수님께 프로젝트 방향에 대한 조언을 받았습니다.

- LiDAR와 위치 추정은 범위에서 뺐습니다. LiDAR 관련 코드는 복원 결과를 대조해 보는 [점검용][kitti]으로만 남아 있고 복원이나 렌더링에는 쓰지 않습니다.
- 점을 원판으로 그리는 부분과 조명, 그림자, 색 섞기, 깊이 윤곽은 셰이더로 직접 작성했습니다([`splats.js`][splats], [`effects.js`][effects]).
- 카메라는 Three.js에 있는 카메라와 마우스 조작 기능을 쓰지 않고, 투영 행렬과 뷰 행렬, 역행렬, 마우스로 돌려 보는 조작까지 직접 구현했습니다([`camera.js`][camera]).
- 페인트 연출을 프로젝트의 중심으로 잡았습니다([`stereo-transition.js`][transition]).
- 정확도 수치는 [검증](#검증)에 참고용으로만 넣었고, 시연은 렌더링 결과 위주로 합니다.

## 어디까지 직접 만들었나

WebGL 컨텍스트 생성, GPU 버퍼 업로드, 드로 호출에는 Three.js를 사용했습니다. 화면을 그리는 방식과 순서는 직접 구현했습니다.

### 렌더러 (JavaScript, GLSL)

| 영역 | Three.js에 맡긴 것 | 직접 구현한 것 |
|---|---|---|
| 그래픽스 API | WebGL 초기화, 버퍼 업로드, 렌더 타깃과 깊이 텍스처 생성, 드로 호출 | 표면, 그림자, 누적, 합성 패스의 셰이더 전부와 패스 실행 순서 |
| 카메라 | 계산한 행렬 값을 담아 두는 `THREE.Camera` 객체 | 투영 행렬, lookAt 뷰 행렬, 4×4 역행렬, 직교 투영, 오빗 카메라와 마우스 입력 처리 |
| 표면 | 인스턴싱에 쓰는 지오메트리 컨테이너 | 법선 방향 원판, 원형으로 잘라내기, 주변 간격으로 반경 추정 |
| 조명과 그림자 | 없음 | Blinn-Phong 조명, 젖은 물감 재질, 그림자 매핑과 3×3 PCF |
| 후처리 | 화면 전체를 덮는 사각형 | 가우시안 가중 블렌딩, 깊이 윤곽(EDL), 2×2 디버그 뷰 |
| 연출 | 사진 텍스처 로딩, 사진을 붙일 평면 | 비행 궤적, 출발 순서, 착지 번짐, 튀는 방울, 사진이 녹는 효과, 단계 전환 |

표면 셰이더에는 직접 계산한 행렬을 전달하며, Three.js의 자동 행렬 주입은 사용하지 않습니다. 연출 셰이더는 Three.js가 전달하는 행렬을 사용하지만, 그 값도 [`viewer.js`][viewer]에서 직접 계산합니다. Three.js의 카메라 계산, 마우스 조작, 조명, 그림자, 재질 기능은 사용하지 않았습니다.

### 복원 (Python)

| 영역 | 라이브러리에 맡긴 것 | 직접 구현한 것 |
|---|---|---|
| 정류 | OpenCV의 `remap`(계산해 둔 좌표로 픽셀 옮기기), 크기 조절 | 정류에 쓰는 회전, 새 내부 행렬, 기선 계산 |
| 시차 추정 | OpenCV의 흑백 변환 | 5×5 Census, 비용 집계, 8방향 SGM, 서브픽셀 보간, 좌우 일관성 검사 |
| 3D 복원 | NumPy의 SVD | DLT 삼각측량, 깊이 범위 필터, 격자별 대표점 선택 |
| 법선과 반경 | NumPy의 선형계 풀이 | 깊이 연결 이웃 탐색, Huber IRLS 평면 적합 |
| 전달 | websockets의 전송 계층 | 32바이트 바이너리 규약, 청크와 ACK 순서, JavaScript 디코더 |

시차 추정과 법선 추정에는 OpenCV의 SGBM이나 Open3D의 법선 추정 함수를 쓰지 않았습니다. 카메라 보정 도구([`calibration_tools.py`][calib])와 초기에 만들어 본 희소 매칭 단계(ORB, RANSAC)에서는 OpenCV 함수를 그대로 사용했습니다.

## 구조

```mermaid
flowchart LR
  subgraph A["데이터 파이프라인 (Python)"]
    A1["스테레오 사진 한 쌍"] --> A2["정류"]
    A2 --> A3["Census + 8방향 SGM<br/>시차"]
    A3 --> A4["DLT 삼각측량<br/>XYZ, RGB"]
    A4 --> A5["격자별 대표점 선택"]
    A5 --> A6["법선과 반경<br/>Huber IRLS 평면"]
  end
  A5 -- "new_points.bin" --> B1
  A6 -- "surface.bin" --> B1
  A2 -- "정류 사진 2장, frame.json" --> C1
  subgraph R["렌더러 (브라우저)"]
    B1["디코더, point_id 대조"] --> B2["표면 원판 셰이더"]
    C1["사진 패널과 물감 파티클"] -- "진행률" --> B2
    B2 --> B3["다중 패스 합성<br/>그림자, 블렌딩, 깊이 윤곽"]
  end
```

| 파일 | 내용 |
|---|---|
| `frame.json` | 영상 크기, 정류 카메라의 내부 행렬, 두 카메라 간격, 카메라 포즈, 점 개수 |
| `new_points.bin` | 점 하나에 32바이트. XYZ(미터), RGB, 왼쪽 영상의 픽셀 좌표, 시차, 신뢰도, `point_id` |
| `surface.bin` | 점 하나에 32바이트. `point_id`, 단위 법선, 반경(미터), 유효 여부 |
| `left_rectified.png`, `right_rectified.png` | 정류된 좌우 사진. 인트로와 연출에서 씁니다 |

두 바이너리는 `point_id`로 연결합니다. 렌더러는 시작할 때 점 개수와 `point_id` 순서를 확인하고, 일치하지 않으면 렌더링을 중단합니다([`splats.js`][splats-create]). 픽셀 좌표와 시차는 점 자체를 그리는 데는 필요 없지만, 연출에서 각 점의 출발 픽셀을 계산하는 데 사용합니다.

좌표계는 한 번만 바꿉니다. Python 쪽은 컴퓨터 비전 관례대로 +Y가 아래, +Z가 앞이고, 뷰어는 +Y가 위이며 카메라가 −Z를 봅니다. 점과 법선은 (X, −Y, −Z)로 뒤집고 카메라 포즈는 F·T·F (F = diag(1, −1, −1, 1))로 옮깁니다([`camera.js`][camera-pose]).

```text
renderer/
  camera.js             변환 행렬과 오빗 카메라
  splats.js             표면 원판 셰이더
  effects.js            렌더 패스: 그림자, 누적, 합성
  spacing.js            주변 간격으로 반경 추정
  stereo-transition.js  사진 패널, 물감 파티클, 튀는 방울, 단계 전환
  viewer.js             데이터 로드, UI 연결, 렌더 루프
  index.html, intro.css 인트로와 컨트롤 화면
```

## 변환과 카메라

코드는 [`renderer/camera.js`][camera]에 있습니다. 초기 버전에서 사용하던 Three.js 카메라와 `OrbitControls`를 직접 구현한 코드로 교체했습니다.

### 투영 행렬

투영 행렬은 복원에 사용한 카메라의 내부 행렬 K로 계산했습니다.

```text
m[0]  = 2·fx / W                 m[8]  = 1 − 2·(cx + 0.5) / W
m[5]  = 2·fy / H                 m[9]  = 2·(cy + 0.5) / H − 1
m[10] = −(f + n) / (f − n)       m[14] = −2·f·n / (f − n)        m[11] = −1
```

화면의 화각과 종횡비를 촬영 카메라에 맞춰, 같은 위치에서 보면 복원된 점이 원래 사진의 픽셀 위치에 투영됩니다. 픽셀 중심을 정수 좌표로 두는 규약에 따라 주점에 0.5를 더했고, 아래쪽으로 증가하는 영상의 v축에 맞춰 y 부호를 뒤집었습니다. 깊이 항은 OpenGL 표준을 따릅니다. 합성 패스에서는 이 식을 역으로 풀어 하드웨어 깊이를 미터 단위 거리로 변환합니다.

### 나머지 행렬

`lookAt`은 시선의 반대 방향을 카메라의 +Z로 잡고 외적 두 번으로 직교 기저를 세웁니다. `invert`는 여인수 전개로 구한 일반 4×4 역행렬이고 특이 행렬이면 `null`을 돌려줍니다. `orthographic`은 그림자 맵을 찍는 광원 카메라용입니다. 행렬은 모두 열 우선 `Float32Array(16)`으로 다루고, 결과를 셰이더의 `uProjection`, `uView`, `uCameraPosition`에 직접 넣습니다.

### 오빗 카메라

카메라는 한 점 주위를 좌우 각도, 상하 각도, 거리 세 값으로 돕니다. 입력은 브라우저의 포인터 이벤트만 받습니다.

- 드래그하면 회전합니다. 화면 너비만큼 끌면 한 바퀴, 높이만큼 끌면 반 바퀴입니다. 상하 각도는 ±1.5 rad에서 막아 화면이 뒤집히지 않게 했습니다.
- 휠을 굴리면 거리에 `exp(deltaY × 0.001)`을 곱합니다. 거리에 비례해서 변하기 때문에 가까이 있을 때와 멀리 있을 때 감도가 같습니다.
- 오른쪽 버튼이나 Shift를 누른 채 끌면 평행 이동합니다. 중심점 깊이에서 화면 한 픽셀이 차지하는 길이를 구해 그만큼 옮기기 때문에 마우스를 따라 정확히 움직입니다.

회전축은 촬영 카메라의 위쪽 방향으로 잡았습니다. 촬영 카메라가 기울어 있어도 장면이 똑바로 선 채로 돕니다.

## 점을 표면으로 그리기

코드는 [`renderer/splats.js`][splats]와 [`renderer/spacing.js`][spacing]입니다.

### 원판 깔기

점만 그리면 가까이서 볼 때 점 사이로 배경이 비치고 표면 방향도 구분하기 어렵습니다. 그래서 각 점에 표면 방향(법선)을 따른 작은 원판을 배치했습니다. 원판 크기는 미터 단위로 정합니다.

```glsl
vec3 normalDir = normalize(surfaceNormal);
vec3 axis      = abs(normalDir.y) < 0.9 ? vec3(0,1,0) : vec3(1,0,0);
vec3 tangent   = normalize(cross(axis, normalDir));
vec3 bitangent = cross(normalDir, tangent);
p += radius * (disc.x * tangent + disc.y * bitangent);
```

원판의 방향은 평면 위의 두 기저 벡터로 정합니다. 법선과 평행하지 않은 축을 골라 외적하면 첫 번째 벡터를 얻고, 이 벡터와 법선을 외적해 두 번째 벡터를 구합니다. 코드의 `disc`는 −1에서 1 사이 값을 갖는 사각형 꼭짓점 좌표입니다. 사각형을 점 개수만큼 반복해서 그리고, 원 밖의 픽셀(`dot(disc, disc) > 1.0`)은 프래그먼트 셰이더에서 제거합니다.

미터 단위로 크기를 지정하므로 멀리 있는 원판은 작게, 가까운 원판은 크게 그려집니다. 도로처럼 비스듬한 면에서는 타원으로 보입니다. 법선을 구하지 못한 점은 작은 점으로 표시합니다.

화면에서는 RGB 점, 표면 법선(법선 방향을 색으로 표시), RGB splat, 조명 splat 네 가지 중에 골라서 볼 수 있습니다.

### 조명

조명은 Blinn-Phong 모델로 계산합니다.

```text
diffuse  = max(N·L, 0) × 그림자 가시성
H        = normalize(L + V)
specular = (N·H)^shininess × 정반사 강도 × 그림자 가시성 × (1 − wetPhoto)
ambient  = mix(0.34, 0.68, wetPhoto) × mix(0.45, 1.0, 그림자 가시성)
색       = 선형RGB × (ambient + mix(0.8, 0.30, wetPhoto) × diffuse) + specular
```

사진의 sRGB 색은 2.2 제곱으로 선형화해 조명을 계산하고, 마지막에 감마를 적용합니다. `wetPhoto`는 점을 덮은 물감의 양을 나타냅니다. 젖어 있는 동안에는 주변광을 높이고 확산광과 정반사를 낮춰 물감 색이 고르게 보이도록 했습니다. 마르면서 표면 방향에 따른 명암이 드러납니다. 마른 표면의 광택 지수는 8, 정반사 강도는 0.03입니다.

광원 방위와 높이 슬라이더를 움직여 보면 같은 장면에서 도로와 벽이 다르게 밝아집니다. 법선이 조명 계산에 제대로 쓰이는지 확인할 때 이 방법을 썼습니다.

### 반경 보정

파이프라인에서 전달하는 반경은 관측 픽셀 하나의 크기를 기준으로 합니다. 격자 단위로 점을 줄인 뒤에는 원판 사이에 틈이 남습니다. 반경을 일괄적으로 1.5배, 2배 키우면 틈은 줄지만 물체 가장자리에서 원판이 표면 밖으로 돌출됩니다.

[`spacing.js`][spacing]는 점마다 따로 판단합니다. 정류 영상에서 반경 8픽셀 안의 이웃을 탐색해, 같은 평면 위에 있고(평면에서 벗어난 거리가 2.5 cm 또는 깊이의 0.9% 이하) 법선도 비슷한(내적 0.75 이상) 이웃만 남깁니다. 상하좌우 네 방향 가운데 세 방향 이상에서 이웃이 잡혀야 반경을 키우고, 근처에 깊이가 급격히 달라지는 경계가 있으면 거기까지의 거리를 상한으로 둡니다. 최대 반경은 원래 반경의 4배로 제한합니다. UI의 보정 강도 슬라이더로 원래 반경과 추정 반경 사이를 오가며 비교할 수 있습니다.

### 점 개수 줄여 보기

성능을 비교하려고 점을 절반이나 4분의 1만 그리는 옵션을 넣었습니다. `point_id`를 해시해서 점마다 0과 1 사이 값을 미리 정해 두고, 기준보다 큰 점은 버텍스 셰이더가 화면 밖으로 보냅니다. 해시 값은 실행할 때마다 같아서 몇 번을 다시 실행해도 같은 점이 남습니다.

## 그림자, 블렌딩, 깊이 윤곽

코드는 [`renderer/effects.js`][effects]입니다. 옵션을 켜면 한 프레임을 여러 번에 나눠 그립니다.

```mermaid
flowchart LR
  S["그림자 깊이<br/>광원 시점, 직교 투영<br/>2048² 깊이 텍스처"] --> N
  N["최전면 색과 깊이<br/>카메라 시점"] --> NR["법선 버퍼<br/>디버그 뷰용"]
  NR --> W["가중 누적<br/>16비트 실수, 더해서 쌓기"]
  W --> C["합성<br/>정규화, 깊이 윤곽, 2×2 디버그"]
```

아무 옵션도 켜지 않으면 뒤의 네 단계는 건너뛰고 화면에 바로 그립니다.

### 그림자

광원 위치에서 장면을 한 번 그려 깊이를 저장해 두고, 화면을 그릴 때 각 픽셀이 그 깊이보다 뒤에 있으면 그늘로 처리하는 방식입니다. 광원은 태양 같은 방향광이라 직교 투영을 썼고, 장면 전체를 감싸는 구를 덮도록 범위를 잡았습니다. 깊이 텍스처는 2048²입니다.

원판 사이의 틈 때문에 그림자에도 구멍이 생깁니다. 그림자 패스에서만 원판을 3배로 키워 이를 보완했습니다. 화면에 보이는 원판 크기는 그대로 유지합니다.

화면을 그릴 때는 픽셀의 월드 위치를 광원 좌표로 옮겨 저장된 깊이와 비교합니다. 주변 3×3 자리를 아홉 번 비교해 평균을 내므로(PCF) 그림자 가장자리가 계단지지 않습니다. 표면이 자기 자신에게 그림자를 드리우는 얼룩은 깊이 비교에 여유값을 줘서 줄였고, 표면이 빛을 비스듬히 받을수록 여유값을 키웁니다(`shadowBias × (1.5 − N·L)`).

광원이 카메라 뒤쪽 높은 곳에 있으면 빛을 가리는 물체가 적어 그림자를 확인하기 어렵습니다. "그림자 시연" 버튼을 누르면 광원을 장면 앞쪽 낮은 곳(방위 150°, 높이 0.25)으로 옮겨 도로에 긴 그림자가 생기도록 했습니다.

### 블렌딩

불투명한 원판이 겹치면 경계가 드러납니다. 같은 표면에 속한 원판의 색을 섞어 이 경계를 줄였습니다.

먼저 픽셀마다 가장 앞에 있는 깊이를 구합니다. 그다음 모든 원판을 다시 그리면서, 그 깊이에서 1.5 cm 또는 깊이의 0.3% 가운데 큰 쪽보다 더 뒤에 있는 조각은 버립니다. 이 조건이 없으면 뒤쪽 표면의 색이 앞쪽 표면에 섞여 들어옵니다. 남은 조각에는 원판 중심에서 멀수록 작아지는 가중치 `exp(−2.5 · r²)`를 곱해 16비트 실수 버퍼에 누적하고, 마지막에 가중치 합으로 나눕니다. 색은 선형 공간에서 평균합니다.

부동소수점 렌더 타깃을 지원하지 않는 기기에서는 이 옵션을 꺼 두고 체크박스에 이유를 표시합니다.

### 깊이 윤곽

깊이 윤곽은 법선 없이 깊이 차이만으로 물체의 윤곽을 살리는 후처리입니다. Eye-Dome Lighting(EDL)이라는 기법을 따랐습니다. 상하좌우로 2픽셀 떨어진 네 이웃마다 `max(0, log(내 거리 / 이웃 거리))`를 구해 더하고 색에 `max(0.45, exp(−2 × 합))`를 곱합니다. 이웃 픽셀이 현재 픽셀보다 앞에 있을수록 현재 픽셀이 어두워지므로 물체 뒤로 물러난 면에 음영이 생깁니다.

### 디버그 뷰

중간 결과를 확인할 수 있도록 화면을 네 칸으로 나누는 디버그 모드를 추가했습니다.

| 칸 | 보여 주는 것 |
|---|---|
| 왼쪽 위 | 최전면 깊이. 가까울수록 밝고 40 m에서 검정. 그림자를 켜면 광원에서 본 깊이로 바뀜 |
| 오른쪽 위 | 법선 버퍼 |
| 왼쪽 아래 | 블렌딩 가중치 합. 원판이 많이 겹친 곳일수록 밝음 |
| 오른쪽 아래 | 최종 화면 |

하드웨어 깊이 값은 비선형이므로 거리로 변환해야 합니다. `n·f / mix(f, n, d)`로 미터 단위 거리로 되돌려서 씁니다.

## 페인트 연출

코드는 [`renderer/stereo-transition.js`][transition]가 중심이고, 착지 이후는 [`splats.js`][splats]가 이어받습니다.

### 단계

```mermaid
stateDiagram-v2
  direction LR
  [*] --> ready
  ready --> left: 왼쪽 버튼
  left --> rightReady: 5.3초
  rightReady --> right: 오른쪽 버튼
  right --> reveal: 5.3초
  reveal --> complete: 1.25초
  complete --> ready: 처음부터
```

JavaScript는 매 프레임 좌우 진행률 두 값만 갱신합니다. 셰이더는 이 값으로 약 4만 개 점의 위치, 크기, 색을 계산합니다. 매 프레임 버퍼를 GPU에 다시 올릴 필요가 없고, 같은 진행률에서는 같은 화면을 그립니다.

### 출발 순서

모든 점이 동시에 날아가면 덩어리 하나가 움직이는 것처럼 보입니다. 카메라에 가까운 점부터 차례로 떠나도록 점마다 출발 시각을 다르게 줬습니다.

```text
flight = (progress − (0.065 + 0.31 × depthOrder)) / 0.36
```

`depthOrder`는 촬영 카메라에서 본 깊이를 0(가장 가까움)부터 1(가장 멂)로 정규화한 값입니다. `flight`가 0이면 출발, 1이면 착지입니다. 순서를 화면 카메라가 아닌 촬영 카메라 기준으로 정했기 때문에 재생 도중에 시점을 돌려도 순서가 바뀌지 않습니다.

이 함수는 `splats.js`에 정의해 비행 파티클, 튀는 방울, 표면 셰이더가 공유합니다. 같은 시간 계산식을 사용해 방울의 도착, 표면 등장, 작은 방울이 튀는 시점을 맞췄습니다.

### 비행

출발점은 각 점의 픽셀 좌표를 3D 공간의 사진 패널 위로 옮겨 구합니다. 오른쪽 사진의 위치는 왼쪽 좌표에서 시차를 빼서 계산합니다. 복원에 사용한 좌우 대응 관계를 연출에도 적용했습니다.

비행 궤적은 출발점과 도착점을 잇는 직선에 포물선 `4t(1 − t)`를 더해 만듭니다. 이 항은 양 끝에서 0, 중간에서 1이므로 비행 높이와 관계없이 복원된 3D 좌표에 도착합니다. 높이와 좌우 흔들림은 방울마다 다르게 설정했습니다. 방울은 프래그먼트 셰이더에서 원으로 그리고, 비행 후반에는 한쪽을 좁혀 꼬리를 표현했습니다.

파랑과 분홍은 시연을 위해 나눈 구분입니다. 완성된 점군을 왼쪽 영상의 가로 위치 53%를 기준으로 둘로 나눠서 왼편은 왼쪽 사진에서 파랗게, 오른편은 오른쪽 사진에서 분홍으로 날려 보냅니다. 점 하나의 3D 좌표는 어느 쪽이든 두 사진을 비교해서 구한 값입니다.

사진 패널도 같이 움직입니다. 프래그먼트 셰이더가 사진을 물감 색으로 물들인 다음 아래쪽부터 차례로 투명하게 만듭니다. 방울이 떠나는 시각과 완전히 일치하지는 않지만, 사진이 점으로 풀려 나가는 것처럼 보입니다.

### 착지

방울이 닿은 뒤의 변화는 표면 셰이더가 계산합니다.

| 효과 | 계산 |
|---|---|
| 표면 나타나기 | `coverage = smoothstep(1.0, 1.12, flight)`. 도착 전에는 그 점을 그리지 않음 |
| 번졌다 가라앉기 | 착지 직후 원판 반경이 최대 1.65배까지 커졌다가 제 크기로 돌아옴 |
| 마르기 | `wetPhoto = 1 − smoothstep(1.18, 1.72, flight)`. 물감 색이 빠지며 원래 RGB가 드러남 |

착지점 가운데 일부에서는 작은 방울이 다섯 개씩 튑니다. 표면 법선으로 접선 방향을 구해 방울마다 다른 각도로 퍼뜨리고, 법선 방향으로는 포물선을 그리며 솟았다 떨어지게 했습니다. 원판을 깔 때와 같은 방법으로 기저를 구하므로 도로에서는 위로, 벽에서는 옆으로 튑니다.

### 인트로

복원 화면 앞에 붙은 촬영 장면은 [`viewer.js`][viewer-intro]에 있습니다. 준비된 사진 두 장을 차례로 보여 주는 연출이고 실제 카메라를 켜지는 않습니다. 운영체제에서 "동작 줄이기"를 켜 둔 사용자에게는 섬광을 약하고 짧게 줄입니다.

## 점 데이터를 만드는 과정

복원 코드는 [`stereo_reconstruction/`][sr]에 있습니다. 아래에 전체 단계를 정리하고, 조명 품질에 영향을 주는 법선 추정을 자세히 설명했습니다.

| 단계 | 하는 일 | 코드 |
|---|---|---|
| 정류 | 두 영상의 행을 맞춰, 같은 점이 같은 높이에 오게 합니다 | [`dense_stereo.py`][dense] |
| 매칭 비용 | 5×5 Census 서명의 해밍 거리에 밝기 차이를 더합니다 | [`sgm_stereo.py`][sgm-cost] |
| SGM | 여덟 방향에서 경로 비용을 누적합니다. 밝기가 급히 변하는 곳에서는 깊이 점프를 더 쉽게 허용합니다 | [`sgm_stereo.py`][sgm-agg] |
| 시차 선택 | 최소 비용 주변을 포물선으로 보간해 소수점 시차를 구하고, 좌우 결과가 어긋나는 픽셀을 버립니다 | [`sgm_stereo.py`][sgm-select] |
| 삼각측량 | 대응점마다 4×4 DLT 행렬을 세워 SVD로 XYZ를 구합니다 | [`triangulation.py`][tri] |
| 솎아내기 | 15 cm 격자 칸마다 신뢰도가 가장 높은 관측 하나만 남깁니다 | [`point_stream.py`][stream] |
| 법선과 반경 | 주변 점에 평면을 맞춰 법선과 원판 반경을 구합니다 | [`surface_attributes.py`][surface] |

격자별로 점을 줄일 때는 평균 좌표 대신 실제 관측 하나를 선택합니다. 평균 좌표는 원래 픽셀과의 대응이 사라져 연출의 출발 픽셀을 정할 수 없기 때문입니다.

SGM의 경로 비용 L은 직전 픽셀에서 시차가 같으면 그대로, 1만큼 다르면 P1을, 그보다 크게 다르면 P2를 더해서 이어 갑니다.

```text
L_r(p, d) = C(p, d) + min( L_r(p−r, d),
                           L_r(p−r, d±1) + P1,
                           min_k L_r(p−r, k) + P2 ) − min_k L_r(p−r, k)
```

### 법선 추정

초기 버전은 상하좌우 이웃 점과의 차분으로 법선을 구했습니다. 계산은 빨랐지만 작은 깊이 오차에도 법선이 크게 변해 조명에 얼룩이 생겼습니다. 이웃이 한쪽에만 있는 점에서는 법선을 구하지 못했습니다.

현재는 주변 점에 평면을 적합해 법선을 구합니다.

1. 점 주변 7×7 영역을 봅니다. 그중에서 중심에서부터 깊이가 끊기지 않고 이어지는 이웃만 모읍니다. 영역 안에 있더라도 다른 깊이 층에 속한 점은 빠지므로 물체 경계에서 앞뒤 표면이 섞이지 않습니다.
2. 핀홀 카메라에서는 평면 위 점의 역깊이가 픽셀 좌표의 1차식 `1/z = a·u + b·v + c`가 됩니다. 이 성질을 이용해 변수 세 개짜리 회귀를 풉니다.
3. 가까운 이웃에 가중치를 더 주고, Huber IRLS를 세 번 반복해 튀는 값의 영향을 줄입니다.
4. 관측이 8개 미만이거나 한 줄로만 늘어서 있거나 잔차가 크면 적합을 버리고 예전 차분 결과를 씁니다.
5. 구한 평면에서 원판 반경(미터)을 계산합니다. 점의 위치는 건드리지 않습니다.

## 검증

수치 원본은 [`validation/`][validation]에 있습니다.

### 법선이 얼마나 나아졌나

같은 KITTI 복원 결과의 점 73,229개를 그대로 두고 법선 계산만 바꿔서 비교했습니다([`comparison.json`][comparison]).

| | 예전 차분 | 지금 방식 |
|---|---:|---:|
| 법선을 구한 점의 비율 | 54.46% | 74.41% |
| 이웃끼리 법선 각도 차이 (중앙값) | 30.49° | 9.15° |
| 이웃끼리 법선 각도 차이 (90백분위) | 99.51° | 39.27° |
| 계산 시간 (한 번 측정) | 0.07초 | 1.48초 |

실제 사진에는 정답 법선이 없어 이웃 간 각도 차이를 법선의 고른 정도를 나타내는 간접 지표로 사용했습니다. 정확도는 정답을 아는 합성 장면에서 별도로 측정했습니다. 방향과 깊이가 다른 두 평면에 깊이 노이즈 0.4%와 결측 약 12%를 넣었습니다.

| | 예전 차분 | 지금 방식 |
|---|---:|---:|
| 정답과의 오차 (중앙값) | 33.86° | 4.82° |
| 정답과의 오차 (90백분위) | 55.63° | 8.98° |
| 깊이 경계 근처 오차 (중앙값) | 34.48° | 4.73° |
| 깊이 경계 근처에서 법선을 구한 관측 | 304 / 330 | 329 / 330 |

계산 시간은 약 20배 늘었지만 전처리에서 한 번만 수행하므로 이 방식을 사용했습니다. 유효한 법선이 늘어 더 많은 점을 원판으로 그릴 수 있고, 이웃 법선의 방향 차이가 줄어 조명 얼룩도 감소합니다.

### 그 밖에 확인한 것

- Python 테스트 61개가 Python 3.8과 3.11에서 통과합니다.
- Python이 쓴 바이너리를 JavaScript 디코더가 그대로 읽는지 두 데이터(73,229점, 39,983점)로 확인했습니다([`js_validation.json`][jsval]).
- 시연에 쓰는 KITTI 첫 프레임은 점 39,983개이고 그중 26,088개가 법선을 갖고 있습니다. 나머지는 작은 점으로 그려집니다.

렌더러 쪽은 자동 테스트가 없습니다. 대신 디버그 뷰로 중간 버퍼를 직접 보고, 점 개수를 바꿔 가며 FPS를 비교합니다. 컨트롤의 id를 URL 쿼리로 주면 같은 설정을 다시 띄울 수 있어서(`renderer/?shadowMap=1&debug=1&blend=1`) 캡처할 때 씁니다. 그림자와 디버그 설정은 "3D 맵 바로 보기"로 연출을 끝낸 뒤에야 화면에 반영됩니다.

## 실행 방법

저장소 루트에서 실행합니다. Windows는 Git Bash 기준입니다.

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

정류 사진 두 장이 없으면 연출을 재생하지 않습니다. 인트로에 사진을 찾을 수 없다는 안내를 띄우고 완성된 맵만 표시합니다. Windows에서는 `python -m http.server` 대신 `serve.py`를 사용해야 합니다. 기본 서버가 `.mjs` 파일을 `text/plain`으로 전달하면 브라우저가 모듈 로드를 거부하기 때문입니다. `serve.py`는 이 문제를 피하기 위한 정적 서버입니다.

| 컨트롤 | 하는 일 |
|---|---|
| ① 왼쪽 / ② 오른쪽 사진에서 점 꺼내기 | 해당 사진의 연출을 시작 |
| 처음부터 / 3D 맵 바로 보기 | 연출을 되돌리거나 건너뜀 |
| 표시 | RGB 점, 표면 법선, RGB splat, 조명 splat |
| 광원 방위, 광원 높이 | 방향광을 돌림. 0°가 카메라 뒤, ±180°가 장면 앞쪽 |
| Shadow Mapping, 그림자 시연 | 그림자를 켬. 시연 버튼은 긴 그림자가 보이는 위치로 광원을 옮김 |
| 고정 배율 확대, 주변 간격 기반 반경 | 원판 반경을 키우는 두 방식 |
| 다중 패스 블렌딩, 깊이 윤곽 (EDL) | 후처리 |
| 패스별 디버그 뷰, 점 개수 | 중간 버퍼 2×2 표시, 점 솎아내기 |

## 역할

| 팀원 | 맡은 일 | 커밋 |
|---|---|---|
| 권건호 | 복원 파이프라인 전체(정류, SGM, 삼각측량, 격자별 선택, 법선과 반경), 바이너리 규약과 JavaScript 디코더, 테스트와 검증 기록. 렌더러의 첫 버전(표면 원판, 블렌딩, 깊이 윤곽, 반경 보정)과 첫 페인트 데모도 만들었습니다. | [`049dba0`][c1], [`53b540b`][c2] |
| 양혜원 | Three.js 카메라와 컨트롤을 직접 구현한 행렬과 오빗 카메라로 교체, 셰이더를 `RawShaderMaterial`로 전환, 그림자 매핑, 디버그 뷰, 점 개수와 FPS 비교, 그림자 시연 버튼, `serve.py` | [`c91e28b`][c3], [`f7ce0d1`][c4], [`78e44f8`][c5], [`5498534`][c6] |
| 임유빈 | 촬영 인트로, 사진 패널 배치, 비행 파티클과 튀는 방울, 사진 녹이기, 단계 전환, 착지와 표면 등장을 맞추는 작업, 팀 렌더러와의 통합 | [`669d8d0`][c7] |

파이프라인과 렌더러는 32바이트 레코드 규약에 맞춰 데이터를 주고받습니다. 길이는 미터, 법선은 단위 벡터로 저장하고, 법선을 구하지 못한 점은 플래그로 표시합니다. 렌더러는 복원 코드의 내부 구현과 관계없이 이 규약에 따라 데이터를 읽습니다.

연출 코드는 진행률을 정하고, 착지한 점은 표면 셰이더가 그리도록 역할을 나눴습니다. 착지가 끝나면 점의 위치는 복원 좌표, 반경 배율은 1이 됩니다. 따라서 연출이 끝난 화면과 연출을 건너뛴 화면이 같습니다.

## 한계

초기 제안서에는 "실시간" 복원을 목표로 적었지만, 현재는 미리 복원해 저장한 한 프레임을 렌더러에서 읽어 표시합니다. 점 데이터를 WebSocket으로 전송하는 서버와 수신 예제는 만들었으나 브라우저 렌더러에는 연결하지 못했습니다. 여러 프레임을 합치는 기능도 복원 코드에만 구현되어 있으며 뷰어에서는 지원하지 않습니다.

다른 물체에 가린 면이나 좌우 사진에서 대응점을 찾지 못한 부분은 점이 없는 상태로 남습니다. 별도로 빈 영역을 채우지는 않았습니다. 원판 확대와 블렌딩은 점 사이의 좁은 틈을 줄이는 데 사용하며, 큰 구멍은 메우지 못합니다.

그림자 패스의 원판을 3배로 키웠기 때문에 구멍은 줄었지만 그림자가 실제보다 넓고 번져 보입니다. 그림자는 연출이 끝난 뒤에만 켤 수 있습니다. 블렌딩이나 깊이 윤곽을 켰을 때 물체 가장자리의 계단 현상이 달라지는 것은 후처리용 버퍼에 안티앨리어싱을 적용하지 않았기 때문입니다.

초기 페인트 데모(붓질, 페인트총)의 코드([`paint.js`][paint])와 관련 셰이더는 남아 있지만 현재 화면에서는 사용하지 않습니다. 해당 데모의 착지 후 광택 효과도 현재는 동작하지 않습니다. [`renderer/README.md`][rreadme]에는 초기 데모 기준의 설명이 남아 있어 수정이 필요합니다.

WebGL 초기화, 버퍼 관리, 드로 호출은 Three.js에 의존합니다.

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
[rreadme]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/README.md
[paint]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/paint.js
[spacing]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/spacing.js
[camera]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/camera.js
[camera-pose]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/camera.js#L118-L122
[splats]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/splats.js
[splats-create]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/splats.js#L193-L239
[effects]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/effects.js
[transition]: https://github.com/hyewonimdang/computer-graphics/blob/669d8d0d43b23ec8af2c3e02af8a69e2250ba0ad/renderer/stereo-transition.js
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
[c1]: https://github.com/hyewonimdang/computer-graphics/commit/049dba0
[c2]: https://github.com/hyewonimdang/computer-graphics/commit/53b540b
[c3]: https://github.com/hyewonimdang/computer-graphics/commit/c91e28b
[c4]: https://github.com/hyewonimdang/computer-graphics/commit/f7ce0d1
[c5]: https://github.com/hyewonimdang/computer-graphics/commit/78e44f8
[c6]: https://github.com/hyewonimdang/computer-graphics/commit/5498534
[c7]: https://github.com/hyewonimdang/computer-graphics/commit/669d8d0
