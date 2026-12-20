<h1 align="center">Seoul 2040 · 초록에 잠긴 거리</h1>

<p align="center">
  <img src="media/seoul2040.gif" width="800" height="450" alt="Seoul 2040 gameplay">
</p>

<p align="center">
  <b>한국어</b> · <a href="#english">English</a>
</p>

> 이 저장소에는 소스 코드가 들어 있지 않습니다. 스크린샷, 플레이 GIF, 에셋 출처만 공개합니다.
> This repository does not contain source code. It shares screenshots, a gameplay GIF and asset credits only.

---

## 한국어

### 스토리

2040년 서울. 도심 기능이 새 행정 도시로 옮겨 가고 큰 홍수가 두 번 지나간 뒤, 출근 버스로 붐비던 이 6차선 도로는 15년째 비어 있습니다.

멈춘 시내버스 지붕에는 흙이 쌓였고, 아스팔트 틈마다 풀이 올라왔습니다. 담쟁이는 6층 창가까지 타고 올랐고, 물이 빠지지 않은 웅덩이에는 하늘과 빈 건물이 비칩니다. 신호등은 꺼졌지만 가로수는 그 어느 때보다 무성합니다.

당신은 도시 재생 조사단의 현장 기록원입니다. 마지막 노선버스가 멈춘 정류장에서 출발해 거리를 걸으며, 도시가 비워진 뒤 자연이 무엇을 되찾았는지 기록합니다. 늦은 오후의 볕, 석양의 빛줄기, 흐린 날의 연무 속에서 같은 거리는 매번 다른 얼굴을 보여 줍니다.

### 지금까지의 개발 내용

현재 단계는 **1인칭으로 걸어 다닐 수 있는 거리 디오라마**입니다. 탐험의 무대가 되는 장면과 이동 조작을 먼저 완성했습니다.

- **실행 환경**: three.js r160과 WebGL 2로 만든 단일 웹 페이지입니다. 설치나 빌드 없이 Chrome에서 실행됩니다.
- **장면**: 약 60 × 140 m의 버려진 서울 도로입니다. 건물, 육교, 버스, 승용차, 정류장, 신호등, 전신주, 가로수, 덩굴과 풀을 배치했습니다. 참조 사진을 분석해 비율과 재질을 맞췄습니다.
- **에셋 57종**: Sketchfab 모델 26종(CC BY 4.0), Poly Haven 모델 14종, 스캔 재질 13종, 하늘 3종(CC0), Godot Realistic Water 텍스처(MIT)를 장면 크기와 색에 맞게 고쳐 썼습니다.
- **렌더링**: PBR 재질과 노멀 맵, GTAO·SSAO 접촉 그림자, 그림자 맵, 블룸, SMAA, ACES 톤 매핑, 거리 안개를 적용했습니다.
- **물웅덩이**: Realistic Water 셰이더를 옮겨 와 반사, 굴절, 바닥 빛무늬, 거품을 표현합니다.
- **거리 효과 6종**: 젖은 노면, 아스팔트 반복 완화, 창 안쪽의 방, 잎과 풀의 바람, 옥상 이끼, 석양 빛줄기입니다. Godot Shaders의 MIT·CC0 셰이더를 WebGL로 옮겼습니다.
- **시간대 3종**: 늦은 오후, 석양, 흐림. 각각 HDRI 하늘과 조명이 바뀝니다.
- **카메라**: 숫자 1~8로 8개 시점을 바꿉니다. 시작 시점은 거리 눈높이입니다.
- **1인칭 이동**: 걷기 초속 2.5 m, 달리기 5.5 m, 점프 0.9 m입니다. 건물과 차량에 막히고, 연석과 계단을 올라 육교 위까지 걸어갈 수 있습니다.
- **성능 기준**: 한 화면에 그리기 명령 최대 347회, 삼각형 약 289만 개로 기준(500회, 300만 개) 안에 들어옵니다.
- **제작 과정**: AI 에이전트 팀이 제작, 품질 검증, 수정을 세 차례 반복했고, 회차마다 같은 시점의 캡처 수백 장으로 결과를 비교했습니다.

### 조작

| 키 | 동작 |
|---|---|
| 1 ~ 8 | 카메라 시점 전환 |
| F | 1인칭(FPS) 모드 켜기·끄기 |
| W A S D | 이동 |
| Shift | 달리기 |
| Space | 점프 |
| 마우스 이동 | 시선 돌리기 |
| 오른쪽 버튼 드래그 | 궤도 회전 |
| 휠 | 줌 |
| Esc / 화면 클릭 | 일시정지 / 재개 |

---

<a id="english"></a>

## English

### Story

Seoul, 2040. After the city's offices moved to a new administrative capital and two great floods swept through, this six-lane road, once crowded with commuter buses, has stood empty for fifteen years.

Soil has gathered on the roof of a stalled city bus, and grass has pushed up through every crack in the asphalt. Ivy has climbed to sixth-floor windows, and puddles that never drained mirror the sky and the empty buildings. The traffic lights are dark, yet the street trees have never been greener.

You are a field recorder with an urban renewal survey team. Starting from the bus stop where the last route bus came to a halt, you walk the street and record what nature has reclaimed since the city left. In late-afternoon sun, sunset light shafts and overcast haze, the same street shows a different face each time.

### Development so far

The current stage is a **street diorama you can explore on foot in first person**. The scene and movement controls come first.

- **Platform**: a single web page built with three.js r160 and WebGL 2. It runs in Chrome with no install or build step.
- **Scene**: an abandoned Seoul road about 60 × 140 m, with buildings, a pedestrian overpass, a bus, cars, a bus stop, traffic lights, power poles, street trees, ivy and grass. Proportions and materials were matched to reference photos.
- **57 assets**: 26 Sketchfab models (CC BY 4.0), 14 Poly Haven models, 13 scanned materials and 3 skies (CC0), plus Godot Realistic Water textures (MIT), all adjusted to the scene's scale and colour.
- **Rendering**: PBR materials with normal maps, GTAO/SSAO contact shadows, shadow maps, bloom, SMAA, ACES tone mapping and distance fog.
- **Puddles**: a port of the Realistic Water shader with reflection, refraction, caustics and foam.
- **Six street effects**: wet road, asphalt tiling breakup, interior rooms behind windows, wind in leaves and grass, rooftop moss and sunset light shafts, ported to WebGL from MIT and CC0 shaders on Godot Shaders.
- **Three times of day**: late afternoon, sunset and overcast, each with its own HDRI sky and lighting.
- **Cameras**: keys 1–8 switch between eight views. The game starts at street eye level.
- **First-person movement**: walk 2.5 m/s, run 5.5 m/s, jump 0.9 m. Buildings and vehicles block you, and you can climb kerbs and stairs up to the overpass deck.
- **Performance budget**: at most 347 draw calls and about 2.89 million triangles per frame, within the 500 / 3 million budget.
- **Process**: an AI agent team ran three rounds of build, quality review and fixes, comparing hundreds of captures from the same viewpoints each round.

### Controls

| Key | Action |
|---|---|
| 1 – 8 | Switch camera view |
| F | Toggle first-person (FPS) mode |
| W A S D | Move |
| Shift | Run |
| Space | Jump |
| Mouse move | Look around |
| Right-button drag | Orbit |
| Wheel | Zoom |
| Esc / click | Pause / resume |

---

## 스크린샷 · Screenshots

실제 게임 화면을 1920 × 1080으로 캡처했습니다. 이미지를 누르면 원본 크기로 열립니다.
Captured in-game at 1920 × 1080. Click an image to open it at full size.

<table>
  <tr>
    <td width="50%" valign="top"><a href="media/screenshots/01.jpg"><img src="media/screenshots/01.jpg" alt="01 sunset street"></a><br><sub><b>01</b> · 폐차와 버스 사이로 저녁 햇살이 젖은 도로를 따라 길게 번진다.<br>The last light of day stretches across the wet road between a stranded bus and a wreck.</sub></td>
    <td width="50%" valign="top"><a href="media/screenshots/02.jpg"><img src="media/screenshots/02.jpg" alt="02 sixth-floor window"></a><br><sub><b>02</b> · 6층 창가에서 내려다보면 빌딩 사이로 청록색 버스의 지붕이 보인다.<br>From a sixth-floor window, the turquoise roof of a bus stands out between the buildings.</sub></td>
  </tr>
  <tr>
    <td valign="top"><a href="media/screenshots/03.jpg"><img src="media/screenshots/03.jpg" alt="03 city bus"></a><br><sub><b>03</b> · 덩굴이 빈 시내버스의 앞유리와 옆창을 타고 내려온다.<br>Vines trail across the windshield and windows of an empty city bus.</sub></td>
    <td valign="top"><a href="media/screenshots/04.jpg"><img src="media/screenshots/04.jpg" alt="04 puddle reflection"></a><br><sub><b>04</b> · 열린 차 문 아래, 빗물에 녹슨 차체와 건물 창문이 거꾸로 비친다.<br>A puddle beneath an open car door reflects the rusted bodywork and windows overhead.</sub></td>
  </tr>
  <tr>
    <td valign="top"><a href="media/screenshots/05.jpg"><img src="media/screenshots/05.jpg" alt="05 ivy-covered shops"></a><br><sub><b>05</b> · 버스와 불탄 차 사이로 보이는 상가의 아치창에 덩굴이 드리웠다.<br>Between the bus and a burned-out car, ivy spills over the arched windows above the shops.</sub></td>
    <td valign="top"><a href="media/screenshots/06.jpg"><img src="media/screenshots/06.jpg" alt="06 traffic lights in mist"></a><br><sub><b>06</b> · 무너진 벽의 잔해를 지나면 안개 속으로 신호등이 모습을 드러낸다.<br>Beyond a pile of rubble, traffic lights emerge from the mist.</sub></td>
  </tr>
  <tr>
    <td valign="top"><a href="media/screenshots/07.jpg"><img src="media/screenshots/07.jpg" alt="07 intersection at sunset"></a><br><sub><b>07</b> · 해가 건물 사이로 내려앉으며 텅 빈 횡단보도와 차단봉에 긴 그림자를 드리운다.<br>The setting sun casts long shadows across an empty crosswalk and a roadblock.</sub></td>
    <td valign="top"><a href="media/screenshots/08.jpg"><img src="media/screenshots/08.jpg" alt="08 bus stop"></a><br><sub><b>08</b> · 풀이 올라온 보도 옆 정류장에 빨간 좌석만 한 줄 남았다.<br>A row of red seats stands empty beside the overgrown sidewalk.</sub></td>
  </tr>
  <tr>
    <td valign="top"><a href="media/screenshots/09.jpg"><img src="media/screenshots/09.jpg" alt="09 overturned car"></a><br><sub><b>09</b> · 뒤집힌 차가 중앙선을 가로막고 그 너머로 끊어진 육교가 보인다.<br>An overturned car straddles the centerline on the way to a broken footbridge.</sub></td>
    <td valign="top"><a href="media/screenshots/10.jpg"><img src="media/screenshots/10.jpg" alt="10 footbridge view"></a><br><sub><b>10</b> · 육교 난간 너머로 가로등과 전선이 안개 낀 거리를 따라 이어진다.<br>Beyond the footbridge railing, streetlights and power lines recede into the mist.</sub></td>
  </tr>
  <tr>
    <td valign="top"><a href="media/screenshots/11.jpg"><img src="media/screenshots/11.jpg" alt="11 broken footbridge"></a><br><sub><b>11</b> · 저녁빛이 끊어진 육교와 그 아래 멈춘 작은 트럭을 물들인다.<br>Evening light catches the broken spans of the footbridge and a small truck below.</sub></td>
    <td valign="top"><a href="media/screenshots/12.jpg"><img src="media/screenshots/12.jpg" alt="12 full diorama"></a><br><sub><b>12</b> · 거리 전체를 한눈에 보면 교차로와 끊어진 육교가 건물 사이로 이어진다.<br>The full diorama traces the street from the intersection to the broken footbridge.</sub></td>
  </tr>
</table>

---

## 출처 · Credits

화면에 등장하는 3D 모델, 스캔 재질, 하늘, 셰이더의 제작자와 라이선스는 [CREDITS.md](CREDITS.md)에 정리했습니다. 원작의 권리는 각 제작자에게 있습니다.

Creators and licences of the 3D models, scanned materials, skies and shaders shown here are listed in [CREDITS.md](CREDITS.md). All rights to the original works remain with their creators.
