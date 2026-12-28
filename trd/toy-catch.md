---
id: toy-catch
title: Toy Catch
title_ko: 토이캐치
tagline: 첫소리를 듣고 그 소리로 시작하는 인형을 집게로 뽑아요
players: 1인
skill: 첫소리 듣고 그 소리로 시작하는 단어(인형) 고르기 — 기본 m·a·s·t, 유닛 링크로 Unit 1 m·a·s·t · Unit 2 i·c·f·d — 말하기 없음
scope: FPR K Unit 1–2 · 기본 m·a·s·t(오답 c·d·f) · Unit 1 링크 m·a·s·t · Unit 2 링크 i·c·f·d(오답 Unit 1 인형) · 게임에 쓰는 동물 인형 12종(puppy는 2026-12-14 뺌)
stack: Vanilla JS + three.js r186(IIFE 번들, 빌드 없음)
repo: https://github.com/jinilee-hue/Toy-Catch
url: https://jinilee-hue.github.io/Toy-Catch/
updated: 2026-12-11
---

# Toy Catch TRD

## 1. 개요
- 목적: 3D 인형뽑기 기계로 첫소리 듣고 찾기를 연습한다. 목표 음가(/m/)를 듣고, 그 소리로 시작하는 인형을 집게로 뽑는다.
- 대상: 5~7세 한국 유치원생. 콘텐츠·화면 글자는 영어, 안내 음성만 EN/한 선택.
- 학습 목표: 첫소리 변별. 기본 주소는 FPR K Unit 1의 m·a·s·t, 유닛 링크는 Unit 1(m·a·s·t)·Unit 2(i·c·f·d)(2026-12-11, Unit 1의 p는 2026-12-14 뺌). 오답 인형으로 다른 첫소리와 구별한다. 아이가 말하는 단계는 없다.
- 플레이 인원: 1인. 2인·학급 모드 없음.
- 한 판 시간: 4라운드, 약 2~4분(추정 — 집게 동작과 정답 연출 시간으로 계산, 실측 아님). 실패가 많으면 코인이 떨어져 더 일찍 끝난다.

## 2. 게임 흐름
1. 로딩 바 → 타이틀(로고, 기계, 떠다니는 글자 동전·음표, START). 첫 터치에 BGM + "Hi, friends! Welcome to Toy Catch! … Press start to play!". (음악 볼륨 0.27, 2026-11-22에 0.11에서 올림)
2. START(`startGame`, `js/game.js:1029`) → 카메라가 투입구로 가서 동전이 들어가고 기계 화면에 `INSERTED! / READY TO PLAY!` → "Ready? Let's play!" → 게임 화면, 코인 8개가 HUD로 들어온다.
3. 라운드(`nextRound`, `:1076`, m/a/s/t 무작위 순서): 목표 글자(Mm) + GO! + "Catch a friend that starts with /m/ … /m/". 1라운드에서 첫 터치 전이면 장갑 손이 조이스틱 → DOWN을 시범(`runHint`, `:1644`).
4. 조준: 조이스틱 드래그 · 기계 안 드래그 · 인형 탭(탭한 자리로) · ←→. 집게가 인형 머리 가운데 위에 오면 빛이 밝아지고 DOWN 버튼이 반짝인다.
5. DOWN(버튼 · Space/Enter/↓, `drop`, `:1111`) → 코인 1개 투입(`insertCoin`, `:1600`) → 집게가 조준한 자리로 그대로 내려감.
6. 판정(`AIM`, `:27`, 머리 가운데와의 거리): ≤0.2 확실히 잡음 · ≤0.4 헐겁게 잡혀 미끄러질 수 있음(35→85%) · ≤0.62 집게발이 머리를 쳐서 빈손 · 그 밖은 빈손.
7. 정답(`correct`, `:1243`): 색종이·불꽃놀이, 다른 인형 환호, 코인 +1 → 배출구 → 경품 통 카메라 → 상품 연출 "/m/ /m/ monkey" → 왼쪽 위 트레이 → 다음 라운드.
8. 오답(`wrong`, `:1391`): "Uh-oh! cat. It starts with /k/" → 인형 제자리 → "Try again! Listen." + 목표 음가. 빈손·미끄러짐은 상황별 대사 후 재시도.
9. 4라운드를 마치거나 코인이 0이면(`outOfCoins`, `:1627`, NO COINS!) 결과(`finish`, `:1436`) → 홈 / PLAY AGAIN.

## 3. 콘텐츠·데이터
| 구분 | 단어 | 개수 |
|---|---|---|
| 목표 첫소리 | 기본 m · a · s · t | 4 |
| 정답 인형 | monkey, mouse(m) · ant(a) · seal(s) · turkey, turtle(t) | 6 |
| 오답 인형(목표로 안 나옴) | cat, cow(c) · dog, duck(d) · fish(f) | 5 |

유닛 링크(`?unit=N`, 2026-12-11 — 콘스텔라 과별 연결용):

| 주소 | 목표 첫소리 | 정답 인형 | 오답 인형 |
|---|---|---|---|
| `?unit=1` | m · a · s · t(2026-12-14 p를 뺐다, 사용자: "puppy는 빼") | 기본 6마리 | cat, cow, dog, duck, fish |
| `?unit=2` | i · c · f · d(매 판 넷 다) | iguana(i) · cat, cow(c) · fish(f) · dog, duck(d) | Unit 1 인형 6마리 |
| unit 없음 | m · a · s · t | 위 기본 표 | 위 기본 표 |

- Unit 2에 n이 없다: 인형은 동물만 쓰는데(사용자 2026-12-11 "동물로 할건데 nut는 동물이 아니잖아") FPR K에 n으로 시작하는 동물이 없다. 만들었던 nut 인형은 뺐다. Phonics Match의 Unit 2 동물 보드와 같다.

- 데이터 위치: `js/game.js`에 하드코딩(`LETTERS`, `POOL`, `OTHERS`, 유닛별 `UNIT_SET`). 레슨팩·엑셀은 쓰지 않는다.
- 한 판 배치(`setupPlushes`): 6자리(뒷줄 선반 3 + 앞줄 볼풀 3, 지그재그) = 그 판의 목표 소리 4개 각 1마리 + 오답 최소 1마리 + 나머지 1마리.
- 인형 그림: 13종(`assets/img/friends/*.webp`, `js/friends-art.js`) — 사용자 제공 11종 + puppy·iguana(2026-12-11). iguana는 사용자가 준 6방향 캐릭터 시트로 다시 만들고 시그니처 포즈를 붙였다. 옷·모자에 첫 글자가 크게 찍혀 있다(예: monkey의 M).
- p 라운드는 없다. 기본 주소는 예전에 p 그림이 없어 뺐고(사용자 결정), `?unit=1`의 puppy(p)도 2026-12-14 뺐다(사용자: "puppy는 빼").
- 다른 유닛 추가: 인형마다 그림 → 3D·회전 장면·포즈 파이프라인(9절)과 `UNIT_SET`, `build_voice.py` `WORDS` 수정이 필요해 비용이 크다. 화면에서 레슨·유닛을 고르는 기능은 없고, 주소(`?unit=N`)로만 정한다.
- 콘스텔라(2026-12-11): 'GL_Toy Catch'(사용자 등록, In Class, 1~5과, 주소에 unit 없음 = m·a·s·t — 시연용이라 그대로 둔다) · 'GL_Toy Catch Unit 2'(In Class, 6~10과, `?unit=2`).

## 4. 레벨·난이도
- 레벨은 고르지 않는다. START는 이 기기에 저장된 레벨부터 이어 한다. 별 2개 이상이면 다음 판 +1, 아니면 같은 레벨, 두 판 연속이면 −1(`claw-level`, 2026-11-22).

| 레벨 | 집게 속도 | 오답 친구 | 코인 | 공 속 친구 움직임 | 빗맞으면 미끄러짐 |
|---|---|---|---|---|---|
| 1 | ×1.00 | 1 | 8 | 없음 | 없음 |
| 2 | ×1.15 | 2 | 8 | 없음 | 없음 |
| 3 | ×1.30 | 2 | 7 | 없음 | 없음 |
| 4 | ×1.30 | 2 | 7 | ±0.30 | 없음 |
| 5 | ×1.40 | 2 | 6 | ±0.40 | 있음 |
| 6 | ×1.50 | 2 | 5 | ±0.50 | 있음 |

- 한 판 4라운드(m·a·s·t). 기계 화면에 실제 레벨이 나오고(`LEVEL n`), 오르면 결과 화면에 LEVEL UP! 스티커.
- 코인: 한 번 내릴 때마다 −1, 정답이면 +1. `?sec=N`이면 예전 라운드 시계(테스트용).
- 한 라운드에서 연속 2번 놓치면 다음 헐거운 잡기는 미끄러지지 않는다.
- 소리 순서는 고를 수 없다. URL `?order=m,a,s,t`, `?kinds=…`로만 고정(테스트용).

## 5. 보상·피드백
| 보상 | 획득 | 용도 | 저장 |
|---|---|---|---|
| 코인 | 시작 8, 정답 +1, 내릴 때마다 −1 | 기회 수. 결과 화면 큰 숫자 = 남은 코인(0이면 숨김) | 안 됨 |
| 잡은 친구 | 정답 인형 | 상단 트레이, 결과 화면 목록 | 안 됨 |
| 별 0~3 | 4마리 → 3, 2마리 이상 → 2, 1마리 → 1(`:1445`) | 결과 표시 | 안 됨 |

- 결과 화면: 하늘색 유리 카드, 제목(PERFECT! / GREAT JOB! / NICE TRY!, 젤리 글자), 금화 별 3자리, 남은 코인 카운트업, 잡은 친구와 단어(첫 글자 색 강조), 홈 · PLAY AGAIN(`index.html:216-217`). 정확도·시도 수 요약은 없다.
- 연출: 동전 투입·환불 금화 비행, 정답 색종이·불꽃·환호, 경품 통 카메라 샷, 상품 회전과 햇살, 인형 시그니처 포즈(`js/poses.js`), 결과 팡파르.

## 6. 튜터·음성·발음 판정
- 튜터: 화면에 보이는 튜터 캐릭터는 없다. 안내는 음성과 장갑 손 힌트로 한다. 인형들이 반응(환호, 고개 젓기, 포즈)한다.
- 안내 음성: `tools/build_voice.py` 기본 엔진 phonics-api TTS — 영어는 Azure en-US-AvaMultilingualNeural을 'aiden' 목소리에 맞춰 조정(2026-11-20 통일), 한국어는 ko-KR-SunHi HD 목소리(+5%, 2026-12-02 — Ava가 한국어를 영어 억양으로 읽어서 바꿈, 전부 Whisper로 되읽어 확인). 공용 대사는 Magic Block·Croco에서 가져온다. 예전 회사 TTS는 `--engine qwen`.
- 칭찬은 중요한 순간에만(2026-12-02, 사용자 "게임 중간에 독려를 너무 많이 하는것도 학습에 방해"): 첫 성공과 연속 3번째 성공마다(1·3·6·9…). 놓치면 다시 센다. 다른 성공은 효과음·단어 음성·연출만.
- 단어·음가 음성: 공식 FPR K 녹음(Phonics Match에서 다듬은 것). monkey·mouse는 레슨팩 `FP.K.U1L1`, turkey는 Phonics Island의 L4 파일.
- 발음 판정: 없다. 마이크·음성 인식을 쓰지 않는다. phonics-api는 대사 음성을 만들 때만 쓴다.
- 목표 음가 다시 듣기: 상단 스피커 버튼(`#tgSnd`, `index.html:104`).

## 7. 화면·UI 요구사항
- 기준: 16:9 시안 기준. HUD 단위 `--u = min(1vh, 100vw/177.78)`, 기계 주변 단위 `--mu`(기계 화면 폭에서 계산, `layout` `:814`). 카메라가 기계 높이·폭에 맞춰 거리를 정하므로 4:3에서도 기계 전체가 보인다. 4:3·세로 전용 레이아웃과 iPad 크기 QA 스크립트는 없다.
- 상단 바: 왼쪽 코인 + 잡은 친구 트레이, 가운데 목표 글자 + 스피커, 오른쪽 EN/한 · 소리 · 나가기. 상자 높이 하나(`--hb` = 7.6u) — 1024×768에서 약 44 px(계산값). 2026-11-20 UI 표준의 기준 게임이다.
- 언어 토글: 타이틀에만 있고, 처음엔 한국어. 튜터 음성과 말풍선만 바뀌고 화면 글자는 두 언어 모두 영어(파닉스 공통 규칙).
- 조작: DOWN은 패널 위 3D 버튼에 투명 HTML 버튼을 겹친 것(`#drop`). 조이스틱 판정 영역 `#joyHit`. 인형 탭은 그림의 불투명 부분만 인정(64px 알파 격자).
- 예외 상태: 첫 터치 전에는 소리가 나지 않는다(브라우저 정책). 마이크·네트워크를 쓰지 않아 해당 예외가 없다. 움직임 줄이기 설정이면 금화 비행 없이 숫자만 바뀐다.
- 나가기(`:972-975`): 게임·결과 → 타이틀, 타이틀 → 뒤로 가기(기록이 없으면 무반응).
- 휴대폰 가로(높이 500px 이하 터치 화면, 2026-11-26~27, 배치는 PC와 같고 버튼만 확대): 집게 내리기(DOWN) 누르는 곳 128×88, 타깃 듣기 64, PLAY AGAIN·홈 64, 상단 44. START는 147×52(LEVEL 화면과 조이스틱 사이가 그만큼), 기계는 5% 작게. 버튼은 화면 가장자리에서 12px(아래 14px), 서로 8px 이상 떨어짐. 휴대폰을 세로로 들면 "Turn your phone sideways" 안내 (화면 짧은 변이 500px를 넘는 기기 — 태블릿 분할 화면 포함 — 에서는 안 뜸). 태블릿·PC 화면은 그대로(전후 위치 비교로 확인).

## 8. 기술 구성
- 스택: Vanilla HTML/CSS/JS, 빌드 없음. three.js r186 + RoomEnvironment·RoundedBoxGeometry·TextGeometry 등을 rolldown으로 묶은 `vendor/three.iife.js`(`tools/three-entry.js`). 글꼴 Baloo 2(`css/font.css` 내장). 기계 텍스처는 캔버스로 그리고 그림·음성·BGM은 base64라 `file://`로 열어도 동작한다.

| 파일 | 역할 |
|---|---|
| `index.html` | 화면 마크업, HUD·결과 SVG(코인·별·시계) |
| `js/game.js` | 진행·조준·집게 판정·코인·결과·힌트·START 버튼 그리기 |
| `js/machine.js` | 기계(유리장·볼풀·선반·배출구·경품 통·집게·패널) |
| `js/stage.js` | 렌더러·조명·카메라 맞춤·트윈·투영·피킹 |
| `js/friends.js` · `friends-spin.js` · `friends-3d.js` · `friends-art.js` | 인형 표시 / 360° 회전 장면 아틀라스 / 3D 형상 / 그림(뒤 셋은 생성물) |
| `js/poses.js` · `js/rig.js` · `js/eyes.js` | 시그니처 포즈 / 관절 스프링 / 3D 눈 |
| `js/mats.js` · `js/fx.js` | 재질·캔버스 텍스처 / 2D 효과(색종이·불꽃·별) |
| `js/audio.js` · `voice.js` · `voice-data.js` · `bgm-data.js` | 음성·합성 효과음·BGM(뒤 셋은 생성물) |
| `js/font3d.js` | 3D 글자용 Baloo 2 서체 |
| `dev/friends3d.html` · `dev/eyes.html` | 인형·눈 확인용 |

- 실행: `python3 tools/serve.py 5231`(no-cache 서버) → http://127.0.0.1:5231/, 또는 `index.html` 직접 열기. `실행.command`는 없다.
- 배포: 공개 저장소, GitHub Pages(main `/`). push가 곧 배포. `design/sheets`·`art`·`turntable` 등 원본은 git에서 뺀다.
- URL 옵션: `?unit=1|2`(유닛 링크, 3절) · `?sec=N` `?order=` `?kinds=` `?nohint` `?joyhint=` `?nospin` `?flat` `?puff` `?sat=` `?pr=1` 등(비교·테스트용).

## 9. 에셋·생성 파이프라인
| 에셋 | 스크립트 | 실행 |
|---|---|---|
| 배경·로고·인형 그림·음표 | `tools/import_art.py` | `uv run --with pillow --with numpy --with scipy python tools/import_art.py [--friends --only <kind>] [--notes]`(다운로드 폴더에서 이름으로만) |
| 그림 없는 인형(오리) | `tools/sheet_front.py` | 캐릭터 시트 정면 → 로컬 Real-ESRGAN ×4 → 배경 제거 |
| 6방향 시트로 만든 인형(iguana, 2026-12-11) | `tools/sheet_views.py` | 시트의 앞·옆·뒤를 잘라 회전 장면 4방향 + 게임 그림 → `make_3d.py` |
| 3D 형상 | `tools/make_3d.py`(+ `tsg_mesh.py` TripoSG, `mv_views.py` MV-Adapter, 모두 로컬) | `~/dev/tools/TripoSR/.venv/bin/python tools/make_3d.py --only <kind>` |
| 360° 회전 장면·포즈 프레임 | `tools/spin_frames.py`, `gif3d.py`, `turntable_parts.py`, `turntable_limb.py`(SAM 2.1 로컬) | 사용자 GIF·모션 그림(`design/`, git 제외)에서 생성 |
| 관절·부위·눈 | `tools/rig.py`, `parts_sam.py`, `eyes.py` | 3D 형상을 다시 만든 뒤 실행 |
| 음성 | `tools/build_voice.py` | `uv run --with numpy python tools/build_voice.py`(Magic Block·Croco를 먼저 빌드) |
| 음성 확인 | `tools/voice_check.py` | video-vision venv의 Whisper로 받아쓰기 대조 |
| BGM | `tools/make_bgm.py`(2026-11-22 8비트 아케이드 E 150 BPM, phonics-kit `bgm_engine.py`) | `uv run --with numpy --with scipy python tools/make_bgm.py` |

## 10. 저장 데이터
| 키 | 저장소 | 내용 |
|---|---|---|
| `claw-lang` | localStorage | 안내 음성 언어 `en`/`ko` |
| `claw-muted` | localStorage | 음소거 `1`/`0` |
| `claw-level` | localStorage | 게임 레벨 `{level 1–6, poor}` |
| `claw-friends` | localStorage | MY FRIENDS — 잡은 인형 수·최고 별 |

- 판 결과(별·맞힌 친구·라운드·코인·시간)는 공통 기록(`phonics.progress`)에 남긴다(2026-11-22). 코인 누적은 없다. phonics-api 키는 쓰지 않는다.

## 11. QA
- headless Playwright + 실제 Chrome(Metal). 훅: `window.__claw`(상태), `window.__clawApi`(startGame/drop/finish), `Stage.frozen` + `Stage.step(dt)`로 프레임 고정. 이 문서를 쓰면서는 실행하지 않았다.

| 스크립트 | 검사 내용 / 통과 기준 |
|---|---|
| `tools/qa/flow.py <base> <out> [WxH]` | 타이틀 → START → 오답(cat) → 정답(monkey) → 2라운드, 스틸 13장(기본 1600×900, `?kinds`·`?order`·`?nohint` 고정) |
| `tools/qa/grab.py <base> <out> <kind>` | 프레임 고정으로 한 번 집는 순간 스틸 |
| `tools/qa/shot.py` | 스크린샷 + 콘솔 오류 출력 |
| `tools/qa/sheet.py` | 스틸 모음 시트 |
| push 전 통합 실행(스킬 규칙) | 타이틀 → START → 빈손 → 정답 → 결과 → PLAY AGAIN 한 스크립트, 콘솔 오류·400 이상 응답 없음 |
| 배포 후 | 공개 URL에서 `__ready`, START 동작, 콘솔 오류·400 이상 응답 없음 |

## 12. 알려진 이슈·보완 필요
- [반영] 안내 SKIP(2026-11-22): 첫 판 안내 음성·손 시범 동안 오른쪽 아래 흰 반투명 SKIP.
- [높음] 인형 옷·모자에 첫 글자가 크게 찍혀 있어, 소리를 듣지 않고 글자 모양만 맞춰도 풀린다.
- [높음] 말하기 단계가 없다. 다른 파닉스 게임과 달리 phonics-api 발음 판정을 쓰지 않는다.
- [높음] 1라운드에서 코인 8개를 다 쓰면 a·s·t를 보지 못하고 끝난다. 결과를 좌우하는 것이 소리 판단보다 조준(운동 기술)이다.
- [중간] 정답 인형이 빠지면서 라운드가 갈수록 쉬워진다(6마리 → 3마리).
- [중간] 별은 뽑은 개수만 본다. 7번 이하로 놓치면 누구나 별 3개라 정확도가 드러나지 않는다.
- [반영] 유닛 링크(2026-12-11): `?unit=1` m·a·s·t(처음엔 m·a·s·t·p, puppy를 2026-12-14 뺌), `?unit=2` i·c·f·d(동물 인형만, n 없음). 주소에 unit이 없으면 m·a·s·t 그대로. 새 유닛을 넣으려면 여전히 인형마다 3D 파이프라인을 거쳐야 한다.
- [낮음] 떠다니는 타이틀 글자 동전은 유닛과 상관없이 m·a·s·t를 보여 준다.
- [반영] 손을 놓으면 매 라운드 8초 뒤 목표 소리와 장갑 손 안내가 다시 나온다(15초마다, 2026-11-22).
- [낮음] 오답 횟수 `G.tries`는 세기만 하고 쓰지 않는다(`:1413`).
- [반영] README와 `game.js` 머리 주석을 코드에 맞췄다(2026-11-22): 코인 규칙, 배너, 8비트 BGM, 매 라운드 안내, 언어 토글.
- [반영] 언어 토글 공통 규칙(2026-11-22).
- [반영] 보상(2026-11-22): 타이틀 MY FRIENDS — 잡은 인형 ×N, 못 잡은 인형은 실루엣, 최고 별(`claw-friends`).
- [반영] 첫 판 설명 시범(2026-11-22): START 뒤 손이 조이스틱으로 집게를 목표 소리 친구 위로 옮기고 DOWN을 눌러 실제로 잡아 보인다 → "Now you try!". 코인·친구·기록 없음, SKIP 있음, 같은 방문의 다음 판부터 생략.
- [반영] 게임 레벨(2026-11-22): 고르지 않고 자동 6단계 — 집게가 빨라지고, 오답 친구가 늘고, 코인이 줄고, 4단계부터 공 속 친구가 움직이고, 5단계부터 빗맞으면 미끄러진다.
- [반영] 이구아나 꼬리(2026-12-14, 사용자: "정말 세밀하게 동일하게" → "꼬리가 여전히 너무 이어지지 않고 이질적"): 6방향 시트의 옆 그림으로 꼬리를 새로 만들어(`tools/tail_tube.py`) 길게 들리고 주황 가시가 서게 했다. 몸통에서 끊기지 않게 옛 뿌리를 서서히 지우고, 리그에서 꼬리를 자르지 않고 부드럽게 휘게 했으며, 꼬리 색을 게임 그림에 맞췄다. 이구아나만 삼각형 26,000개. 시트의 뒤·위 그림은 앞·옆과 꼬리 방향이 달라 앞·옆을 따랐다.
- [반영] `?unit=1`에서 puppy(p)를 뺐다(2026-12-14, 사용자: "puppy는 빼"): Unit 1도 m·a·s·t.
- [낮음] 4:3·iPad 크기 QA 스크립트가 없다.
- [낮음] 단독 탭에서 타이틀의 나가기 버튼이 반응하지 않는다(Croco는 창 닫기 → 새로고침으로 처리).
