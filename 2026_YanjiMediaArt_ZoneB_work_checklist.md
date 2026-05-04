# 2026_YanjiMediaArt_ZoneB - 작업 체크리스트

## 1. 저장소 / 문서 관리

- [ ] 프로젝트 표기를 `2026_YanjiMediaArt_ZoneB`로 통일한다.
- [ ] `The Luminous Path`는 최종명이 확정될 때까지 작업명 `(TBD)`로 유지한다.
- [ ] 리서치 문서는 `2026_YanjiMediaArt_ZoneB_research.md` 하나만 사용한다.
- [ ] 콘텐츠 제작팀 범위와 설치팀/운영팀 참고 항목을 분리한다.
- [ ] Fab/Unreal 에셋은 `사용 툴`, `작업 계열`, `활용 방식`까지 함께 기록한다.

## 2. Unreal 프로젝트 구성

- [ ] 사용할 UE 5.x 버전을 고정한다.
- [ ] Niagara, Niagara Fluids, Movie Render Queue, Media Framework, nDisplay를 활성화한다.
- [ ] 실제 치수 비율의 3면 벽 + 바닥 목업 레벨을 만든다.
- [ ] 은경 패널 목업 머티리얼을 만들고 roughness/reflection을 조절한다.
- [ ] Scene 01-04 타이밍을 제어하는 `ZB_PhaseController`를 만든다.

## 3. 룩 개발

- [ ] `NS_PointVolume`로 GRIDtRAVELER/Sphere 계열 입자 볼륨을 만든다.
- [ ] `NS_RibbonFlow`로 바닥에서 벽으로 올라가는 라인 흐름을 만든다.
- [ ] `NS_LightPulse`로 발 위치 기반 원형 반응을 만든다.
- [ ] Niagara Fluids로 vortex/flow field 계열 추상 흐름을 테스트한다.
- [ ] raymarch/fractal/volumetric shader로 벽면 깊이감을 테스트한다.
- [ ] 노출값과 bloom을 고정한 뒤 룩 variant를 비교한다.

## 4. 벽면 영상 / 장폭 캡처

- [ ] 첫 목표 캔버스를 `5760 x 1080`, `7680 x 1440`, `11520 x 2160` 중 선택한다.
- [ ] 좌/정면/우측 벽 캡처용 카메라 3대를 배치한다.
- [ ] HFOV `90도`를 시작으로 seam 테스트 범위 `92-100도`를 확인한다.
- [ ] nDisplay, SceneCapture2D, MRQ 출력 방식을 비교한다.
- [ ] 전체 3분 제작 전 20-30초 룩 테스트를 먼저 출력한다.

## 5. 인터랙션 레이어

- [ ] 관람객 데이터 포맷을 `id`, `position`, `velocity`, `speed`, `age`, `confidence`로 정리한다.
- [ ] 실제 바닥 좌표를 Unreal 월드 좌표와 floor UV 좌표로 변환한다.
- [ ] 관람객 위치를 Niagara Data Channels 또는 User Parameter로 전달한다.
- [ ] 다중 관람객 상황을 위한 spawn cap과 LOD 규칙을 둔다.
- [ ] Scene 01-04별 밀도, 속도, 잔상 감쇠값을 조절한다.

## 6. 목업 / 공유용 업데이트

- [ ] `ZB_Mockup_GridTravelerStyle` 레벨을 만든다.
- [ ] Room View, Wide Output, Floor Debug, Wall Render 뷰를 구성한다.
- [ ] 각 Scene phase별 still을 캡처한다.
- [ ] 30초 실시간 preview 영상을 캡처한다.
- [ ] 모든 공유용 산출물 파일명에 `2026_YanjiMediaArt_ZoneB` prefix를 유지한다.

## 7. 후반 협의 항목

- [ ] 설치팀과 최종 벽면 해상도 및 프로젝션/LED 포맷을 확인한다.
- [ ] 미디어서버와 nDisplay 중 어느 쪽이 최종 출력 책임을 갖는지 정한다.
- [ ] 센서 종류와 설치 높이를 확인한다.
- [ ] 사운드 타임라인과 sync 방식을 확인한다.
- [ ] `The Luminous Path` 명칭 확정 여부를 확인한다.
