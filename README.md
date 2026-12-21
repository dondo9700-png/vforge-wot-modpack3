# VFORGE WoT 모드팩

월드 오브 탱크(World of Tanks) **2.4.2.2**용 모드 20종 모음입니다. PC용 **VFORGE WoT 모드 매니저**가 이 저장소의 `manifest.json`을 읽어서 고른 모드만 내려받아 설치합니다.

- 모드 매니저 다운로드: https://github.com/dondo9700-png/vforge-wot-modpack3/releases
- 받는 주소: `manifest.json` → `mods/2.4.2.2/*.wotmod` (토큰 없이 내려받기 가능, 합계 65.1 MB)

## 들어 있는 모드


### 보이스·자막

| 모드 | 버전 | 용량 | 설명 |
|---|---|---|---|
| GuP 보이스 셀렉터 — 베이스 | 3.1.1.0 | 6.3 MB | 걸즈 und Panzer 보이스팩(3.1.4)의 음성·대사를 차고 설정에서 골라 쓰는 선택기 베이스. |
| GuP 다국어 보이스 자막 | 1.2.3 | 19.4 MB | 걸판 보이스에 맞춰 나오는 전투 자막 30,602개 항목 (다국어). |

### 스킨·초상화

| 모드 | 버전 | 용량 | 설명 |
|---|---|---|---|
| VFORGE 걸판 승무원 초상화 | 1.0.0 | 12.6 MB | 11개국 승무원 초상화 636장을 걸판 캐릭터로 교체. big 158×118 / small·barracks 100×60. 외형 전용. |

### 조준선·HUD

| 모드 | 버전 | 용량 | 설명 |
|---|---|---|---|
| VFORGE 걸판 조준선 | 3.2.0 | 6.1 MB | 걸판 전차소녀 조준선(아케이드·저격·전략). 10레이어 애니메이션 30fps, 480프레임. 외형 전용. |
| 에리카 비주얼 노벨 HUD | 1.0.1 | 2.2 MB | 걸판 에리카 이츠미가 전투 동반자 HUD로: 표정 변화·립싱크·눈깜빡임 반응. |
| 커스텀 육감 (Sixth Sense) | 1.1.07 | 0.4 MB | 육감 아이콘을 바꾸고 차고에서 설정·드래그 배치. |
| 거리 마커 (Distance Marker) | 2.2.5 | 0.1 MB | 조준 중인 전차의 거리를 마커로 표시. |
| 반응형 조준선 (Responsive Reticle) | 1.0.12 | 0.0 MB | 조준선 갱신 주기를 수십 배 올려 부드럽게 움직이게 함. |

### 전투정보·통계

| 모드 | 버전 | 용량 | 설명 |
|---|---|---|---|
| 전투 통계 (Player Statistics) | 1.6.3 | 1.9 MB | 전투 중 플레이어 통계를 보여 줌. |
| Battle Hits — 명중 기록 | 2.4.3 | 10.7 MB | 전투에서 주고받은 명중·피격을 차고에서 3D로 분석. |
| 리플레이 매니저 | 3.9.2 | 0.8 MB | 리플레이 보기·결과 확인·재생·wotreplays 업로드. |
| Gunmarks — 마크(MoE) 표시 | 1.0.5 | 1.8 MB | 차고와 전투 중에 Marks of Excellence 진행률과 이력을 표시. (OpenWG Gameface 필요) |
| AP 계산기 (관통력 계산기) | 2.3.0 | 0.8 MB | 조준 중인 적 장갑을 계산해 주는 오버레이. (OpenWG Gameface 필요) |

### 기반·필수모듈

| 모드 | 버전 | 용량 | 설명 |
|---|---|---|---|
| OpenWG Gameface (필수 의존성) | 1.2.2 | 0.0 MB | 게임 안에 웹(HTML) UI 모드를 띄우는 기반 모듈. AP 계산기·Gunmarks·모드 설정 메뉴가 필요로 함. |
| 모드 설정 메뉴 (Mods settings+) | 2.1.22 | 1.5 MB | 차고에서 여러 모드 설정을 한 창에 모아 보여 줌. OpenWG Gameface 1.1.6 이상 필요. |
| 모드 설정 API (modsSettingsApi) | 1.7.1 | 0.2 MB | 설치된 모드의 설정을 쉽게 바꾸는 설정 API. 모드 설정 브리지가 필요로 함. |
| 모드 설정 브리지 (Settings Bridge) | 1.0.3 | 0.0 MB | 구 modsSettingsApi용 모드를 새 '모드 설정+' 메뉴에 연결. (modsSettingsApi 필요) |
| 모드 목록 (Mods List API) | 1.8.0 | 0.2 MB | 설치된 모드 목록과 실행·설정·알림을 관리. |
| OpenWG 전투결과 캐시 수정 | 1.9.0 | 0.0 MB | 전투 결과 화면의 캐시 오류를 고쳐 주는 OpenWG 수정 모듈. |
| OpenWG 전투결과·리플레이 수정 | 1.1.0 | 0.0 MB | 전투 결과·리플레이 표시 오류를 고쳐 주는 OpenWG 수정 모듈. |

## 파일 구조

```
manifest.json                  모드 목록 · 용량 · SHA-256 · 다운로드 주소
mods/2.4.2.2/*.wotmod       모드 파일 20종
mods/2.4.2.2/readme.txt     월탱 기본 readme
LICENSE-openwg-gameface.txt    OpenWG Gameface (MIT) 라이선스 고지
```

## 직접 설치할 때

`mods/2.4.2.2/` 의 `.wotmod` 파일을 월탱 설치 폴더의 `mods\2.4.2.2\` 에 넣으면 됩니다. `.wotmod` 는 압축을 풀지 말고 그대로 두세요.

AP 계산기 · Gunmarks · 모드 설정 메뉴는 **OpenWG Gameface** 가 함께 있어야 동작하므로 `net.openwg.gameface_*.wotmod` 도 같이 넣으세요.

## 다시 만들기 (VFORGE 내부용)

```bash
python3 work/wot-mod/allinone_prepare.py
python3 work/wot-mod/build_allinone.py
python3 work/wot-mod/publish_github.py
```

## 후원

If this modpack saved your day, you can buy VFORGE a coffee ☕

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/X6W62CTCMD)
