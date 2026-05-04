# 2026_YanjiMediaArt_ZoneB - 리서치 파일

업데이트 날짜: `2026-05-04`

## 핵심 이미지

| 구분 | 용도 | 이미지 |
|---|---|---|
| Concept / Reference | 공간 흐름과 인터랙션 방향 참고 | <img src="./assets/zoneb_core_images/zoneb_01_concept_reference.png" width="420" alt="Zone B concept reference"> |
| Overview | Zone B 전체 비주얼 방향 요약 | <img src="./assets/zoneb_core_images/zoneb_02_overview_reference.png" width="420" alt="Zone B overview reference"> |
| Moodboard | 빛의 흐름, 입자감, 컬러 무드 참고 | <img src="./assets/zoneb_core_images/zoneb_03_moodboard.png" width="420" alt="Zone B moodboard"> |
| Scene 01 / Intro | 빛의 형성, 낮은 밀도, 첫 반응 | <img src="./assets/zoneb_core_images/zoneb_04_scene_01_intro.png" width="420" alt="Zone B scene 01 intro"> |
| Scene 02 / Flow Start | 바닥에서 벽면으로 이어지는 흐름 시작 | <img src="./assets/zoneb_core_images/zoneb_05_scene_02_flow_start.png" width="420" alt="Zone B scene 02 flow start"> |
| Scene 03 / Expansion | 라인 중첩과 공간 전체 확장 | <img src="./assets/zoneb_core_images/zoneb_06_scene_03_expansion.png" width="420" alt="Zone B scene 03 expansion"> |
| Scene 04 / Outro | 속도 감소, 백색 잔상, 여운 | <img src="./assets/zoneb_core_images/zoneb_07_scene_04_outro.png" width="420" alt="Zone B scene 04 outro"> |
| Storyboard | 3분 구성의 Scene 01-04 요약 | <img src="./assets/zoneb_core_images/zoneb_08_storyboard.png" width="420" alt="Zone B storyboard"> |

## 1. 콘텐츠 분석

### 프로젝트/존 개요

- 전시명: `万象归延 - Yanji, Where All Things Gather`
- 대상 존: `Zone B / 生光路(생광로)`
- 임시 영문명: `The Luminous Path` (TBD)
- 유형: `IMMERSIVE + INTERACTIVE`
- 핵심 문장: 서로 다른 움직임이 교차하며 만들어낸 빛의 궤적, 그 경계에서 확장되는 역동적인 에너지의 파동과 흐름.
- 공간 콘셉트: 연길을 "경계 위의 도시"로 보고, 사람의 이동과 문화/언어의 교차를 빛의 흐름으로 시각화한다.

### 공간/표면 구성

- 기본 표면: 정면, 좌측, 우측, 바닥, 후면.
- 핵심 구성: 3면 몰입형 벽면 영상 + 바닥 실시간 인터랙션.
- 추가 프롭: 은경 패널 `1.2 x 2.4m x 2ea`, 후면 벽 일렬 배치 후보.
- 은경 의도: 실제 공간 경계를 넘어 빛이 확장되는 착시, 반사/투과/중첩을 통한 다층 흐름.
- 핵심 효과: 무한 확장, 깊이감, 레이어 증폭.

### 비주얼 언어

- 어두운 몰입 공간 위에 얇은 곡선 라인, 원형 반응, 리본형 궤적, 입자성 잔상.
- 바닥에서 생성된 빛이 벽면으로 상승/확장되는 구조.
- 관람객 발 아래에서 점/원형 반응이 생기고, 이동 방향에 따라 선/곡선 궤적으로 변화.
- 후반부에는 다수의 라인이 교차/중첩되어 고밀도 유기 패턴이 되고, 마지막에는 백색 잔상으로 수렴.
- 가장 가까운 룩은 `volumetric particle field`, `light ribbon`, `sound-reactive density`, `shader-based depth`, `wide-screen abstract flow`.

### 3분 스토리보드

| 구간 | 시간 | 제목 | 벽면 | 바닥 인터랙션 |
|---|---:|---|---|---|
| Scene 01 | 00:00-00:40 | 빛의 형성 / Intro | 무드 있는 컬러, 낮은 밀도, 공기감 | 발 아래 원형 점/얇은 곡선 반응 |
| Scene 02 | 00:40-01:30 | 흐름의 시작 | 하단에서 라인이 상승, 바닥과 시각 연결 | 이동 방향에 따른 라인 트래킹 |
| Scene 03 | 01:30-02:20 | 흐름의 확장 | 라인 다중 교차/중첩, 밀도 극대화 | 라인 수량/컬러/파형 증가 |
| Scene 04 | 02:20-03:00 | 잔향과 여운 / Outro | 속도 감소, 흐름 단순화, 백색 잔상 | 곡선 수량 감소, 잔상 중심 |

### 사운드 방향

- 레퍼런스: [Rival Consoles - Untravel](https://www.youtube.com/watch?v=cxxIN6fyj58)
- 톤: 몽환, 확장, 몰입, 신비.
- 스피커: 5.1ch / 입체 / 모노 가능.
- 구성: Sub bass 기반 저주파 드론, 긴 리버브 테일, 미세한 입자/공기 흐름.
- 음악: 약 100BPM 부근의 느린 신디사이저 아르페지오. 기승전결에 따라 밀도와 하모닉 확장.
- 동기화: 영상 타임라인을 기준으로 `SceneIndex`, `Phase`, `Beat`, `Intensity` 값을 Unreal 반응 레이어와 공유한다.

## 2. 제작 방향 요약

이 프로젝트의 핵심은 "벽면 영상"과 "바닥 실시간 인터랙션"이 같은 물리 법칙 안에서 반응하는 것처럼 보이게 만드는 일이다. Unreal은 단순 플레이어가 아니라 룩 개발, 프리비즈, 사전 렌더, 실시간 반응 레이어를 모두 만드는 중심 툴로 둔다.

권장 구조:

1. Unreal Engine에서 실제 공간 치수 기반 3D 룸을 만든다.
2. Niagara, shader, Sequencer로 전체 3분 룩을 먼저 하나의 세계로 설계한다.
3. 벽면은 Movie Render Queue 또는 실시간 캡처로 장폭 영상화한다.
4. 바닥은 같은 Niagara/material 파라미터를 쓰는 실시간 콘텐츠로 유지한다.
5. 클라이언트 업데이트용 목업 씬은 Unreal 안에서 벽/바닥/은경/카메라를 모두 볼 수 있게 구성한다.

## 3. 가장 가까운 레퍼런스

| 우선 | 레퍼런스 | 링크 | 작업 계열 | 우리 작업에 쓰는 방식 |
|---:|---|---|---|---|
| 1 | RealTime Volumetric Sampling Unreal Niagara at Sphere Las Vegas | [ArtStation](https://gridtraveler.artstation.com/projects/YGzLeY) | Unreal Engine Niagara, volumetric sampling, Sphere 대형 화면, 실시간 입자/볼륨 | 현재 이미지와 가장 가까운 방향. `점/입자 볼륨 -> 라인/흐름 -> 공간 전체 파동`의 룩 기준으로 삼기 좋음. |
| 2 | GRIDtRAVELER - Real-Time Sound Reactive Unreal Engine | [ArtStation](https://gridtraveler.artstation.com/projects/DvZv90) | Unreal 실시간 사운드 반응 시스템 | 100BPM 신스/아르페지오 기반으로 `Density`, `Bloom`, `LineSpeed`, `PulseScale`을 음악에 묶는 구조 참고. |
| 3 | GRIDtRAVELER - SOUND REACTIVE VISUALS | [ArtStation](https://gridtraveler.artstation.com/projects/dK24kx) | 3D 사운드 반응 비주얼 | Scene 02-03에서 음악 밀도에 따라 화면이 커지는 흐름 연출 참고. |
| 4 | GRIDtRAVELER - Nebula Dynamics R&D | [ArtStation](https://gridtraveler.artstation.com/projects/mDvoba) | 성운/입자/볼륨 동역학 룩 | 벽면 후반부의 유기적 입자 덩어리, 백색/보라/청색 잔상 레이어 참고. |
| 5 | GRIDtRAVELER - Neural AI Dynamics / Particles Simulation | [ArtStation](https://gridtraveler.artstation.com/projects/bKVWVk) | 신경망/입자 시뮬레이션 계열 추상 룩 | 관람객 위치를 `attractor/repulsor`로 쓰고 흐름장이 스스로 재배열되는 느낌에 적합. |
| 6 | GRIDtRAVELER - Enlightened Atomic Dust | [ArtStation](https://gridtraveler.artstation.com/projects/BXlL2k) | 원자 먼지/크리스털 구조 룩 | Scene 04의 잔향, 점묘, 미세 입자 수렴에 유용. |
| 7 | GRIDtRAVELER - Hexagrid Particle Dynamics R&D | [ArtStation](https://gridtraveler.artstation.com/projects/Po2Nyn) | grid/particle dynamics | 바닥 트래킹을 단순 원형이 아니라 공간적 패턴으로 연결할 때 참고. |
| 8 | Moment Factory - Phish at Sphere | [Unreal Spotlight](https://www.unrealengine.com/en-US/spotlights/moment-factory-redefines-live-concerts-with-real-time-visuals-for-phish-at-sphere) | Unreal 기반 16K급 실시간 생성 비주얼, Sphere, 라이브 음악 반응 | 대형 캔버스에서 사전 렌더 대신 실시간 생성 비주얼을 운용한 사례. 긴 파노라마/초대형 스케일 판단에 좋음. |
| 9 | Moment Factory Goes Phishing with VFX | [postPerspective](https://postperspective.com/moment-factory-goes-phishing-with-vfx-at-las-vegas-sphere/) | 13개 Unreal 실시간 씬, 프리렌더/실시간 혼합 | 벽면 영상과 실시간 레이어를 혼합하는 운영 논리 참고. |
| 10 | iPEMiC LED Wall Niagara Case Study | [ArtStation](https://ipemic.artstation.com/projects/5v1qQ8) | UE5 Niagara, LED wall, generative particle motion | 규모는 작지만 현재 프로젝트의 `실시간 Niagara 미디어아트 테스트`로 가장 현실적인 제작 기준. |
| 11 | Unreal Journey: Experience Design / Refik Anadol Studio | [ArtStation Magazine](https://magazine.artstation.com/2020/11/unreal-journey-experience-design) | Unreal 프리비즈, Houdini + Niagara generative visual | 대형 시각 경험에서 Unreal, Houdini, Niagara를 함께 쓰는 제작 방식 참고. |
| 12 | Anyma at Sphere | [Y.M.Cinema](https://ymcinema.com/2025/01/30/the-making-of-anymas-the-end-of-genesys-at-the-las-vegas-sphere-a-groundbreaking-fusion-of-music-and-technology/) | UE5, Sphere, 16K급 실시간/CGI, 동적 조명 | 직접적인 룩은 다르지만, 거대 스크린용 UE5 조명/스케일/렌더 품질 판단에 참고. |

### 추가 구조/룩 참고

| 레퍼런스 | 링크 | 적용 포인트 |
|---|---|---|
| Geometry of Emotions - Parse/Error / Matthieu Pernaud | [Parse/Error](https://www.parseerror.net/portfolio/geometry-of-emotions/) / [Matthieu Pernaud](https://matthieupernaud.net/works/installations/geometry-of-emotions/) | 3면 벽+바닥, 20대 4K 프로젝터, 16ch 사운드, LiDAR, UE5, nDisplay, TouchDesigner. 구조적으로 가장 가까운 설치 사례 중 하나. |
| Shiseido - Mogami Safflower Flower Field | [JXKE](https://jxke.co/projects/shiseido-interactive-flower-field) | Unreal Engine, TouchDesigner, Resolume, Blender 기반 파노라마 프로젝션/근접 반응형 필드. 바닥 또는 전면 반응형 필드 설계 참고. |
| Memories - UE5 Niagara Immersive Media | [The Rookies](https://www.therookies.co/projects/78275) | Unreal Engine 5 Niagara로 기억/입자/몰입형 전시를 구성한 사례. 룩 개발 참고. |
| Realtime Unreal Interactive Installation | [Immersive Design Studios](https://immersivedesignstudios.com/en/project/realtime-unreal/) | 박물관형 상설 운영 구조와 Unreal 기반 실시간 설치 참고. |
| 150 Media Stream | [Unreal Spotlight](https://www.unrealengine.com/spotlights/how-unreal-engine-helped-to-bring-chicago-s-phenomenal-experiential-installation-150-media-stream-to-life) | 거대한 비정형 미디어 월을 Unreal로 프리비즈한 사례. 클라이언트 설득용 목업/프리비즈 접근 참고. |
| Inspired by Refik Anadol - Niagara | [Behance](https://www.behance.net/gallery/204501491/Inspired-by-Refik-Anadol) | Unreal Niagara로 데이터 조각/입자장을 만든 추상 비주얼. 벽면 후반부 고밀도 입자 흐름 참고. |
| Jake Motion Design - UE5 Particles | [jake.education](https://www.jake.education/motiondesign) | 다량의 Niagara 입자를 오디오/리듬에 반응시키는 구조. 사운드 기반 밀도 제어 참고. |
| StyleGAN Particle System | [NYU Documentation](https://wp.nyu.edu/shanghai-dc/2021/12/16/876/) | 영상/이미지를 Niagara 입자 포지션/컬러로 매핑하는 방식. 벽면 영상과 Niagara 레이어 통일에 참고. |
| Holographic Ribbon FX | [CGHOW](https://cghow.com/holographic-ribbon-fx-in-ue5-niagara-tutorial/) | 얇은 홀로그램 리본 라인 제작 참고. |
| Spline Based Ribbon | [CGHOW](https://cghow.com/ue5-spline-based-ribbon-in-unreal-engine-5-2-niagara-tutorial/) | 스플라인을 따라 흐르는 리본 제작. 이번 프로젝트의 핵심 제작 방식 중 하나. |

## 4. Unreal 공식 문서/기술 축

| 항목 | 링크 | 적용 포인트 |
|---|---|---|
| Niagara Examples Pack | [Fab](https://www.fab.com/listings/0e188eca-4e54-4fb2-a9ed-d8b8a565e600) / [Epic 소개](https://www.unrealengine.com/en-US/news/discover-over-50-free-niagara-systems-ready-to-use-in-unreal-engine-5-7) | trails, sparks, mist, lightning, data channel 예제를 분해해서 바닥 반응/잔상 시스템의 베이스로 사용. |
| Niagara Ribbon Effect | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/how-to-create-a-ribbon-effect-in-niagara-for-unreal-engine?application_version=5.6) | 곡선 라인/빛 궤적 구현의 기본 구조. |
| Niagara Data Channels | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/niagara-data-channels-overview?application_version=5.6) | 다수 관람객 위치를 하나의 Niagara 시스템으로 전달해 성능을 아끼는 구조. |
| Niagara Fluids | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/niagara-fluids-in-unreal-engine?application_version=5.6) | 라인이 흐름장/파동처럼 움직이는 효과, 연무/공기 흐름, 미세 입자 레이어 구현. |
| Volumetric Fog | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-fog-in-unreal-engine?application_version=5.6) | 어두운 공간에서 빛줄기, 먼지, 공기 밀도를 만드는 핵심 조명 레이어. |
| Light Functions | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-light-functions-in-unreal-engine?application_version=5.6) | 움직이는 라인/노이즈 마스크를 조명에 입혀 벽과 공기 중에 패턴을 투사. |
| Emissive Materials | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-the-emissive-material-input-in-unreal-engine?application_version=5.6) | 라인, 리본, 입자, 홀로그램 소재의 기본. Bloom과 함께 룩을 만든다. |
| Post Process Effects | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/post-process-effects-in-unreal-engine?application_version=5.6) | exposure lock, bloom, vignette, color grading, afterimage 톤 정리. |
| Media Framework | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/media-framework-overview-for-unreal-engine?application_version=5.6) | Unreal 내부에서 벽면 영상 또는 마스크 영상을 재생할 때 필요. |
| nDisplay | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/ndisplay-overview-for-unreal-engine?application_version=5.6) | 다중 뷰포트, CAVE/이머시브 룸, 3면 실시간 프리뷰와 현장 출력 후보. |
| Movie Render Queue | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/cinematic-rendering-image-quality-settings-in-unreal-engine?application_version=5.6) | 벽면 사전 렌더 출력. 고해상도, 안티앨리어싱, EXR/ProRes 워크플로우. |
| Rendering Niagara Systems | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/rendering-your-niagara-systems?application_version=5.6) | Niagara를 Sequencer/MRQ에서 안정적으로 렌더할 때 확인. |
| Multi Camera Rendering | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/rendering-from-multiple-camera-angles-in-unreal-engine?application_version=5.6) | 3개 카메라를 같은 타임라인에서 별도 렌더할 때 필요. |
| Movie Render Queue Runtime | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/movie-render-queue-in-runtime-in-unreal-engine?application_version=5.6) | 런타임 캡처/빌드 상태에서 렌더 큐를 돌려야 할 때 참고. |
| nDisplay Synchronization | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/synchronization-in-ndisplay-in-unreal-engine?application_version=5.6) | 다중 뷰포트/다중 출력 동기화 확인. |
| Lumen GI/Reflections | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/lumen-global-illumination-and-reflections-in-unreal-engine?pubDate=20250317) | 은경/발광/반사 테스트 시 노이즈와 반사 품질 판단. |

## 5. 실무형 Unreal/Fab 에셋

| 에셋 | 링크 | 사용 툴/기술 | 작업 계열 | 활용 방식 |
|---|---|---|---|---|
| Spiral Galaxy | [Fab](https://www.fab.com/listings/481c7c4b-0dc1-4e41-ad36-d864c5e67dec) | Unreal Engine, Niagara | 스타일라이즈드 나선 은하 VFX | Scene 02-03의 곡선 흐름, 바닥에서 벽으로 올라가는 spiral/galaxy line의 출발점. |
| Abstraction Generator - Niagara Fluids | [Fab](https://www.fab.com/listings/fa0e4d28-e8ad-4964-a455-fbaa9804b112) | Unreal Engine, Niagara Fluids, Mesh/Sprite Renderer, user parameter 기반 제어 | 실시간 추상 효과 생성기 | 이번 작업에 가장 쓸만한 에셋 중 하나. `container`, `skeletal/static mesh`, `spline`, shape location에서 파티클을 만들 수 있어 벽면/바닥 흐름장 R&D에 적합. |
| Niagara Metamorphoses | [Fab](https://www.fab.com/listings/057aecf4-d444-4a9b-8438-62e44efbc6b2) | Unreal Engine, Niagara | background, nebula, star cluster, anomaly, transition | Scene 03에서 Scene 04로 넘어갈 때 `고밀도 -> 잔상/성운/수렴` 전환용. |
| Niagara Abstract Space 2 | [Fab](https://www.fab.com/listings/41d8f5ac-3ece-4984-87d4-381eb714aaf7) | Unreal Engine, Niagara | 추상 Niagara 시스템 라이브러리 | 룩 테스트 라이브러리. 빠르게 클라이언트 목업용 variant를 뽑기 좋음. |
| Fluid Portal VFX Pack | [Fab](https://www.fab.com/listings/7cd03a68-ede1-4f44-aff3-bb82550680a3) | Unreal Engine, Niagara Fluids, effect materials, portal model | vortex, wormhole, realistic fluid portal | 포털 자체보다 `회전하는 유체/볼륨/중앙 흡입` 구조가 유용. 바닥 중심에서 흐름이 빨려 올라가거나 벽면으로 퍼지는 연출에 맞음. |
| Procedural Galaxy System | [Fab](https://www.fab.com/listings/fc525aa7-eb3d-4e69-8d85-30eca12988d9) | Unreal Engine, Niagara FX, Blueprint, custom Niagara modules, Sub-UV nebula | 실시간 은하 생성 도구 | Spiral/nebula/particle density를 파라미터화하는 구조가 좋음. 긴 파노라마 벽면의 거대한 흐름장으로 변형 가능. |
| Niagara Solar System | [Fab](https://www.fab.com/listings/77fafaef-eb9c-4cec-992d-369f330fbe68) | Unreal Engine, Niagara, Blueprint, static mesh | nebula, quasar, orbit, star trail | 실제 태양계보다 `quasar`, `nebula`, `star track`을 분해해 추상 라인/입자 소스로 활용. |
| Machina Fractals: Mecha | [Fab](https://www.fab.com/listings/c75ff257-9984-4071-b9b3-3cd970ad8129) | Unreal Engine 5, ray-marched material, Blueprint, real-time fractal | 3D fractal, shader-heavy abstract space | 쉐이더 기반 추상 구조를 원할 때 매우 유용. 벽면 hero moment 또는 은경 반사에 맞는 깊이감 테스트용. |
| Machina Fractals: Essence | [Fab](https://www.fab.com/listings/7471e902-b1b8-439d-9648-f2d01025c83b) | Unreal Engine 5, fractal material, sequencer animation | 실시간 fractal environment/live visual | Scene 03의 고밀도 구조, 무한 확장감, 클라이언트용 강한 룩 테스트에 좋음. |
| Machina Fractals: Ultima | [Fab](https://www.fab.com/listings/deafc9b8-bfab-4519-a155-42eeb8217d21) | Unreal Engine 5, 3D fractal formulas, real-time parameter animation | fractal/kaleidoscope/abstract stage visual | 긴 벽면에서 `굴절/만다라/프랙탈 흐름` 레이어를 만들 때 후보. |
| Volumetric Black Hole | [Fab](https://www.fab.com/listings/5696e48e-ad7f-4455-9679-187dfaff62d0) | Unreal Engine, ray-marched shader, Blueprint, volumetric material | black hole, gravitational lensing, accretion disk | 중심 흡입/빛 왜곡/렌즈 효과를 추상화하면 바닥 반응이 벽면으로 빨려 올라가는 장면에 좋음. |
| HOLOGRAM VFX With Niagara | [Fab](https://www.fab.com/listings/3e358551-89d4-40de-8fec-99d4b66b6c1e) | Unreal Engine, Niagara, materials, material functions | hologram, scanline, scattering, emissive | 은경/반투명 거울/빛의 다층 중첩을 만들 때 재질 구조 참고. |
| Holo-Gen Hologram Creator System | [Fab](https://www.fab.com/listings/b93edf11-8738-482c-8bf1-a98e4685bc8f) | Unreal Engine, Blueprint, Niagara, Nanite/Lumen 지원 | mesh-to-hologram procedural system | 스플라인/메쉬를 홀로그램화하거나, 관람객 궤적을 scanline 구조로 변환하는 데 참고. |
| Ultra Volumetrics | [Fab](https://www.fab.com/listings/edddcd05-08c2-4f26-93dd-f1d100dd61fc) | Unreal Engine, volumetric fog, Blueprint, distance field, spline fog | local volumetric fog, interactive fog | 라인이 공기 중에 떠 보이게 만드는 공간 레이어. 바닥/벽면 사이의 깊이감에 유용. |
| Easy Atmos | [Fab](https://www.fab.com/listings/a7333445-ba38-4a78-9eab-f51c14c9161a) | Unreal Engine, Niagara, Blueprint, Mesh Distance Fields | dust, sparks, smoke, local volumetric fog | 고밀도 파티클 사이의 먼지/공기감, 라인 주변의 미세한 빛 산란 레이어. |
| Fog Gradients | [Fab](https://www.fab.com/listings/3b6d284f-302a-4486-bc33-9eb2ff9d4a29) | Unreal Engine, post-process shader | volumetric-like color/fog gradient | 실제 볼륨 비용을 줄이고 벽면 컬러 분위기를 빠르게 잡을 때 좋음. |
| Advanced Volumetric Light Function | [Fab](https://www.fab.com/listings/b8dbf768-a880-469b-9106-d7d2e1918892) | Unreal Engine, Blueprint, light function, volumetric lighting | light mask, volumetric beam shaping | 움직이는 라인/텍스처를 빛 마스크로 써서 공간에 빛줄기처럼 뿌리는 방식. 조명 연출 R&D에 적합. |
| Volumetric Spotlight with Shadow | [Fab](https://www.fab.com/listings/ed6bc32e-56a4-40ae-8ba7-ec986a953aa9) | Unreal Engine, shader mask, volumetric spotlight | god ray, light cone, shadowed beam | 은경/안개/어두운 방 안에서 라이트 샤프트 테스트. |
| Animated Materials | [Fab](https://www.fab.com/listings/531ab9d7-bc90-4173-bfc3-f01623a16054) | Unreal Engine materials | caustics, force field, laser, wormhole shader | Niagara 없이도 바닥/벽면에 흐르는 shader layer를 만들 때 참고. |
| Dynamic Laser System | [Fab](https://www.fab.com/listings/6d5fca9a-0dd6-4791-a289-67e23bc54161) | Unreal Engine, Blueprint, Niagara beams | beam, bounce, hit laser | 얇고 선명한 라이트 스트랜드, 모서리를 타고 가는 선형 빛에 활용 가능. |
| Fluid Ninja VFX Tools | [Fab](https://www.fab.com/listings/90266972-0597-4404-a54a-8c0b7e00a005) | Unreal Engine, flowmap, flipbook, volume/particle workflow | fluid texture baking, flowmap, smoke/energy source | Houdini 없이 2D 유동장과 벽면 흐름장을 빠르게 만들 때 유용. |
| Light Magic Bundle VFX | [Fab](https://www.fab.com/listings/a384cb7a-5e6f-406c-ba25-e4f4463f066c) | Unreal Engine, Niagara | trail, ray, beam, circle | 바닥 ring, pulse, beam 요소를 빠르게 분해해 쓸 수 있는 후보. |
| Niagara Constellations | [Fab](https://www.fab.com/listings/d6f5010f-0a1a-441d-91e4-8844ad3e7448) | Unreal Engine, Niagara | constellation, galaxy, star trail | 얇은 라인과 점 연결 구조 참고. Scene 02-03에 적합. |
| Abstract & Sci-Fi Niagara FX | [Fab](https://www.fab.com/listings/990c4a98-600f-419e-869f-a4ecb86a24c0) | Unreal Engine, Niagara | neon, cosmic, electric abstract FX | 하이라이트 레이어와 빠른 룩 테스트 후보. |
| Niagara Abstract Space 4 | [Fab](https://www.fab.com/listings/d5c47d43-2e02-4c69-9a7a-8f03f6741339) | Unreal Engine, Niagara | abstract particle systems | 여러 추상 시스템을 빠르게 비교하는 R&D용. |

## 6. 쉐이더/조명 제작 방향

### 핵심 룩 구조

```text
Base Space
  black room / matte floor / silver mirror panels

Shader Layer
  flowmap material
  ray-marched / fractal / volumetric shader
  additive caustic / laser / force-field material

Niagara Layer
  point cloud particles
  ribbon trails
  mesh particles
  Niagara Fluids abstraction

Lighting Layer
  emissive materials
  limited Niagara particle lights
  volumetric fog / light shaft
  bloom / exposure locked post process
```

### Unreal 조명 판단

- Emissive + Bloom + Fog가 주 조명이다. 실제 Light Actor 수를 많이 늘리는 방식은 성능과 노이즈 리스크가 크다.
- 라인/입자는 기본적으로 `Unlit + Additive/Alpha Composite` 계열 머티리얼로 제작한다.
- Niagara Light Renderer는 모든 입자에 쓰지 않고 Scene 03의 강한 pulse 순간에만 제한적으로 쓴다.
- Lumen은 은경/벽면 mockup에서 공간 반사 확인용으로 유용하지만, 얇고 강한 emissive가 많으면 노이즈와 flicker가 생길 수 있다.
- Volumetric Fog는 빛의 두께를 만들지만 black level을 쉽게 띄우므로 `Extinction Scale`, `Scattering Distribution`, exposure를 고정하고 테스트한다.
- 은경 패널은 실제 mirror shader보다 살짝 roughness를 주고, 반사 강도를 낮춰야 프로젝션/영상 레이어와 충돌이 적다.

### Material 모듈

| 모듈 | 역할 |
|---|---|
| `M_LightRibbon_Unlit` | spline/ribbon용 기본 발광 라인. width, core color, edge falloff, pulse speed 제어. |
| `M_FlowField_Surface` | 바닥/벽면에 흐르는 2D flowmap 레이어. 물결, vector field, curl noise 느낌. |
| `M_VolumeNebula` | 벽면 깊이감을 만드는 raymarch 또는 pseudo-volume shader. |
| `M_FractalWindow` | GRIDtRAVELER/Sphere 계열의 무한 깊이감, 고밀도 hero moment. |
| `M_AfterimageAccum` | Scene 04 백색 잔상/감쇠. Render Target accumulation 또는 post-process 계열. |
| `M_LightMaskFunction` | Light Function으로 쓰는 움직이는 라인/노이즈 마스크. |

### Niagara 모듈

| 시스템 | 역할 |
|---|---|
| `NS_PointVolume` | 공간 전체의 점/먼지/원자 입자. Scene 01-04 전체의 기본 밀도. |
| `NS_RibbonFlow` | 관람객 이동 방향, 바닥에서 벽으로 올라가는 곡선 라인. |
| `NS_FluidAbstraction` | Niagara Fluids 기반 회전/흡입/확산 구조. |
| `NS_AtomicDust` | Scene 04 잔향, 미세 입자 수렴, white afterimage. |
| `NS_LightPulse` | 발 아래 원형 pulse와 beat-reactive flash. |

## 7. 장폭 렌더/3카메라 캡처 구성

### 목표 해상도

| 용도 | 전체 캔버스 | 카메라별 캔버스 |
|---|---:|---:|
| 빠른 테스트 | `3840 x 720` | `1280 x 720` x 3 |
| 기본 HD 장폭 | `5760 x 1080` | `1920 x 1080` x 3 |
| 상위 프리뷰 | `7680 x 1440` | `2560 x 1440` x 3 |
| 고해상도 마스터 | `11520 x 2160` | `3840 x 2160` x 3 |

### FOV 기준

3면 벽이 서로 90도 각도로 이어지는 공간이면 시작점은 다음과 같다.

- Left camera: yaw `-90`
- Front camera: yaw `0`
- Right camera: yaw `90`
- 각 카메라 HFOV 시작값: `90도`
- seam 테스트 범위: `92-100도`
- 왜곡 없이 정확히 나눠야 하면 nDisplay projection policy 또는 오프액시스 frustum을 사용한다.

계산식:

```text
HFOV = 2 * atan((WallWidth / 2) / CameraDistanceToWall)
VFOV = 2 * atan((WallHeight / 2) / CameraDistanceToWall)
```

실제 방 치수와 카메라 위치가 정해지면 위 계산식으로 각 면 카메라의 FOV를 먼저 맞추고, 이후 현장 출력에서는 warp/blend 단계에서 오차를 보정한다.

### 방식 A: nDisplay 기반

- `DCRA_DisplayClusterRootActor`를 만들고 left/front/right/floor screen component를 실제 치수로 배치한다.
- 1대 PC 테스트에서는 1 window 안에 3 viewport를 가로로 배치한다.
- 과거에 3개 플레이어/3개 카메라/3개 뷰포트로 작업했던 방식은 지금도 가능하지만, UE5에서는 nDisplay config가 더 관리하기 쉽다.
- 장점: 면별 카메라/frustum 관리가 명확하고 mockup room과 실제 출력 구조가 이어진다.
- 주의: MRQ처럼 손쉽게 고품질 프레임을 뽑기보다 실시간 운용/캡처 쪽에 가깝다.

### 방식 B: SceneCapture2D x 3

- 세 개의 `SceneCaptureComponent2D`를 각각 `RenderTarget_Left`, `RenderTarget_Front`, `RenderTarget_Right`에 렌더한다.
- UMG 또는 Composure에서 세 RenderTarget을 가로로 붙인 preview/output canvas를 만든다.
- OBS, Off World Live, DeckLink, NDI, 또는 TextureShare로 실시간 녹화한다.
- 장점: 개발 속도가 빠르고 클라이언트 업데이트 영상 만들기 좋다.
- 주의: SceneCapture는 메인 카메라와 별도 렌더 비용이 들어가므로 Niagara/volumetric이 무거운 장면에서는 성능을 빨리 확인해야 한다.

### 방식 C: Sequencer/MRQ 카메라 3대

- `Camera_Left`, `Camera_Front`, `Camera_Right`를 Sequencer에 같은 타임라인으로 둔다.
- MRQ에서 카메라별 EXR/ProRes를 뽑고 후반에서 가로 결합한다.
- 벽면 영상의 최종 마스터 제작에는 이 방식이 가장 안정적이다.
- 단, 실시간 Niagara 상호작용까지 녹화해야 하면 Take Recorder, runtime capture, 또는 gameplay replay 기반 캡처가 필요하다.

## 8. 바닥 실시간 인터랙션 구성

### 데이터 구조

```text
VisitorData
  id
  position_x
  position_y
  velocity_x
  velocity_y
  speed
  age
  confidence
```

### Unreal 처리

- 실제 공간 미터 좌표를 Unreal 월드 좌표와 바닥 UV 좌표로 변환한다.
- 관람객 데이터는 Blueprint/C++에서 정리한 뒤 Niagara Data Channel 또는 User Parameter로 보낸다.
- 발 아래 원형 pulse는 위치 이벤트마다 ring particle을 spawn한다.
- 이동 궤적은 velocity 방향을 기준으로 ribbon 또는 spline mesh를 생성한다.
- 바닥에서 벽으로 올라가는 라인은 `wall attraction vector`를 두어 Scene 02부터 서서히 상승시킨다.
- Scene 03에서는 density, branch, color spread, curl noise strength를 높인다.
- Scene 04에서는 spawn rate를 줄이고 white afterimage만 남긴다.

### 센서 후보

| 방식 | 후보 | 장점 | 주의 |
|---|---|---|---|
| 오버헤드 Depth Camera | Orbbec Femto Bolt/Mega, Azure Kinect 계열 | 발 위치/사람 blob 추적에 적합 | 설치 높이, IR 간섭, 다중 센서 캘리브레이션 필요 |
| LiDAR / ToF | 2D LiDAR, 산업용 ToF | 어두운 공간 안정성, 프라이버시 유리 | 사람 ID/속도 추정 로직 별도 필요 |
| RGB 카메라 + AI | MediaPipe/OpenCV/YOLO | 저비용, TouchDesigner 연동 쉬움 | 조명 변화, 그림자, 관람객 겹침에 취약 |
| UWB / BLE 태그 | 태그 기반 위치 | 다중 사용자 ID 안정 | 관람객에게 태그 지급이 필요해 전시 경험에 부담 |
| 압력/터치 바닥 | 센서 매트 | 정확한 발 접촉 | 시공비/내구/유지보수 부담 큼 |

## 9. 목업 씬 구성

클라이언트와 내부 업데이트용 Unreal 레벨은 실제 현장보다 "보여주기와 검증"을 우선한다.

```text
ZB_Mockup_GridTravelerStyle
  BP_Room_ThreeWallFloor
  BP_WideCanvasPreview
  BP_Camera_LeftFrontRight
  BP_PhaseController
  NS_PointVolume
  NS_RibbonFlow
  NS_AtomicDust
  M_VolumeNebula
  M_LightRibbon_Unlit
  M_FractalWindow
  PPV_LockedExposureBloom
```

### 레벨 구성

- 실제 치수 비율의 3면 벽과 바닥.
- 후면 은경 패널은 rough metallic material로 대체하고 반사 강도는 낮게 시작한다.
- preview mode:
  - `Room View`: 관람객이 공간을 보는 카메라.
  - `Wide Output`: 3카메라 장폭 출력 미리보기.
  - `Floor Debug`: 센서 좌표/바닥 반응만 확인.
  - `Wall Render`: 벽면 영상 렌더 카메라 확인.
- `BP_PhaseController`에서 3분 타임라인의 `Phase`, `Intensity`, `Density`, `ColorPalette`, `Afterimage`를 제어한다.

## 10. 작업 순서

### 1단계: 룩 프로토타입

- `NS_PointVolume`로 GRIDtRAVELER/Sphere 계열 점/볼륨 룩을 만든다.
- `M_LightRibbon_Unlit`로 얇은 곡선 라인과 발 아래 pulse를 만든다.
- `M_VolumeNebula` 또는 Fab의 fractal/volumetric 에셋으로 벽면 깊이감을 테스트한다.
- 20-30초짜리 look clip을 `5760 x 1080`으로 캡처한다.

### 2단계: 공간 목업

- 3면 벽 + 바닥 + 은경 패널을 실제 치수 비율로 만든다.
- 세 카메라와 장폭 preview canvas를 넣는다.
- Scene 01-04 phase curve를 만든다.
- 클라이언트 업데이트용 still/video output preset을 만든다.

### 3단계: 3분 타임라인

- Sequencer에서 벽면 영상용 3분 flow를 만든다.
- 같은 phase parameter를 바닥 실시간 Niagara에 연결한다.
- 음악의 BPM/scene transition에 따라 density와 bloom을 curve로 제어한다.

### 4단계: 출력 테스트

- 3카메라 realtime capture와 MRQ 렌더를 비교한다.
- nDisplay 1 window / 3 viewport 구성을 만든다.
- 장폭 출력, seam, FOV, exposure, black level을 확인한다.

## 11. 후반 참고 항목

콘텐츠 제작팀의 핵심 범위는 아니지만, 현장 설치팀/운영팀과 맞출 때 확인해야 하는 항목이다.

| 항목 | 링크 | 확인 포인트 |
|---|---|---|
| DMX | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/dmx-overview?application_version=5.6) | 조명/레이저/포그/무빙라이트와 Unreal 콘텐츠 연동이 필요한 경우. |
| Remote Control Protocols | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/remote-control-protocols-in-unreal-engine?application_version=5.6) | 외부 콘솔, TouchDesigner, Ableton 등에서 Unreal 파라미터를 제어하는 경우. |
| Live Link | [Epic Docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/live-link-in-unreal-engine?application_version=5.6) | 모션캡처/카메라/외부 트래킹 데이터 수신이 필요한 경우. |
| TouchEngine for Unreal | [GitHub](https://github.com/TouchDesigner/TouchEngine-UE) | TouchDesigner `.tox`를 Unreal 안에서 로드하거나 데이터 교환이 필요한 경우. |
| SideFX Houdini Niagara | [SideFX Docs](https://www.sidefx.com/docs/houdini/unreal/niagara.html) | Houdini에서 만든 포인트/시뮬레이션 데이터를 Niagara로 가져오는 경우. |
| Off World Live - NDI/Spout to nDisplay | [Guide](https://knowledge.offworld.live/en/detailed-feature-guides/how-to-live-stream-video-into-n-display-in-unreal-engine-using-spout-or-ndi) | 외부 비디오/TD/Resolume 소스를 Unreal nDisplay 안으로 입력하는 경우. |
| Off World Live - Unreal to NDI | [Guide](https://knowledge.offworld.live/en/detailed-feature-guides/how-to-live-stream-from-unreal-engine-with-ndi) | Unreal 실시간 레이어를 TouchDesigner/Resolume/VMIX 등으로 송출하는 경우. |

## 12. 첫 제작 타깃

1. `Abstraction Generator - Niagara Fluids` 또는 자체 `NS_PointVolume`로 Sphere 스타일의 입자 볼륨을 만든다.
2. `M_LightRibbon_Unlit`로 바닥 반응과 벽면 상승 라인을 만든다.
3. `M_VolumeNebula`, `NS_AtomicDust`로 후반 백색 잔상과 공간 깊이를 만든다.
4. `5760 x 1080` 장폭 캡처를 먼저 성공시킨다.
5. 30초 룩 영상과 3분 phase preview를 별도로 만든다.
