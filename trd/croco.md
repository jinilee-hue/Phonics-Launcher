---
id: croco
title: Croco Phonics
title_ko: 크로코 파닉스
tagline: 악어 이빨을 번갈아 누르고, 튀어나온 그림 단어를 따라 말해요
players: 2인
skill: 레벨 음가 + 단어 듣기 → 단어 따라 말하기(phonics-api 판정), FPR K Lesson 1–10
scope: FPR K Lesson 1–10 · 레슨팩 L1–L10 목표 소리 단어(그림·단어 음성·음가 모두 콘스텔라 레슨팩)
stack: Vanilla JS + three.js r186(IIFE, 빌드 없음)
repo: https://github.com/jinilee-hue/Croco-Phonics
url: https://jinilee-hue.github.io/Croco-Phonics/
updated: 2026-12-11
---

# Croco Phonics TRD

## 1. 개요
- 목적: "악어 이빨" 장난감 규칙에 파닉스를 얹은 2인 보드게임. 안전한 이빨을 누를 때마다 그림카드가 나오고, 아이가 그 단어를 소리 내어 말해야 카드를 가진다.
- 대상: 5~7세 한국 유치원생. 콘텐츠·화면 글자는 영어, 튜터 대사(음성)만 EN/한 선택.
- 학습 목표: 레벨(=교재 Lesson) 음가와 단어 듣기, 공개된 단어 따라 말하기. 이빨을 고르는 행동 자체에는 파닉스 판단이 없다(이빨 10개에 같은 글자).
- 플레이 인원: 2인(한 기기 번갈아). 1인·학급 모드 없음.
- 한 판 시간: 약 1~2분(추정 — 1단계는 함정 위치가 무작위라 평균 5.5번 누름(안전 4.5), 안전 이빨 한 번에 10초 안팎으로 계산, 실측 아님). 2·3단계는 함정 이빨이 늘어 더 짧다. 1단계에서 함정이 첫 이빨이면(10%) 말하기 없이 끝난다. 튜터 설명은 별도, 매 방문 자동 재생(Skip 가능).

## 2. 게임 흐름
1. 로딩 → 타이틀 등장(로고 낙하, 악어가 돌며 커짐, 그림카드, 레벨 글자 10개가 악어 둘레를 돎, START — Eye Catch의 START GAME 그림, 빛이 지나감, 2026-12-09).
2. 약 3.8초 뒤 악어 튜터 설명(`runTutorial`, tut1–tut8). 목소리로만 설명하고 말풍선은 화면에 없다(2026-12-02). 설명의 함정 단어는 지금 레벨 단어 중 하나이고 첫 판도 그 단어로 한다. START 대신 Skip. 끝나거나 Skip → 타이틀 + "Press start to play!".
3. START → 마이크 권한 요청(기기 안 인식기는 첫 터치 때부터 로드), 카메라가 올라가 이빨 10개가 보이는 게임 화면, BGM이 긴장감 있는 게임 루프로 바뀜.
4. 라운드 시작(`startRound`): 지시(함정) 단어 카드가 크게 나와 규칙 대사 + 음가 + 단어 → 경고 덥석 → 2·3단계면 "조심해! 함정 이빨이 두/세 개야!" → 화면 위로 이동.
5. 차례(`setTurn`): 그 플레이어 아바타 위에 "Your turn!" 말풍선. 5.2초 무입력 → 장갑 손이 빈 이빨을 톡톡.
6. 안전 이빨(`safe`): 카드가 튀어나와 누른 사람 쪽으로 → 음가 + 단어 → "Now say the word." → 듣기·판정(`sayIt`) → 맞으면 ✓·별·효과음(칭찬 대사는 중요한 순간에만, 5절) → 카드 더미로 → 상대 차례. 못 말하면(JUMP·틀림 2번·조용함·판정 불가) 카드는 그 자리에서 작아지며 사라진다.
7. 함정 이빨(`chomp`): 이빨 보라색 + 경고음 → 덥석 → 입에서 큰 카드 → 물린 사람 카드 2장 잃음 → 걸린 단어 음가 + 단어 한 번 더 → 결과.
8. 결과(`showResult`): Play Again(같은 단계, 두 번 연속 어려운 판이면 한 단계 아래) / 잘한 판에만 Next Level(`planNext` — 다음 단계는 `stepUp`, 다음 레슨은 `levelUp`: 입 닫고 이빨 글자 교체, "Level N!" 배너, 새 음가). 다음 판은 물린 사람이 먼저.
9. 나가기: 게임·결과 → 타이틀, 타이틀 → 이전 페이지(뒤로 가기 → 창 닫기 → 새로고침 순).

## 3. 콘텐츠·데이터
| 레벨 | 레슨(레슨팩) | 단어 수 | 단어 |
|---|---|---|---|
| 1 | L1 Mm (FP.K.U1L1) | 18 | mail man map mask mat match meat mice milk mirror mitt monkey moon mop mouse mouth mug mushroom |
| 2 | L2 Short a (FP.K.U1L2) | 14 | ant apple ax bag bat cab can cap cat fan hat jam pan van |
| 3 | L3 Ss (FP.K.U1L3) | 10 | saw seal see sink sip soap sock soup spoon sun |
| 4 | L4 Tt (FP.K.U1L4) | 12 | table tail ten tent tie tiger toast toe toy tub turkey turtle |
| 5 | L5 Pp (FP.K.U1L5) | 7 | paint pat peach pencil pie pop pot |
| 6 | L6 Nn (FP.K.U2L1) | 6 | nail nap nest net nose nut |
| 7 | L7 Short i (FP.K.U2L2) | 10 | big fin fish hit inch ink lip pin sit tip |
| 8 | L8 Cc (FP.K.U2L3) | 10 | cake can cap car cat comb cook cow cup cut |
| 9 | L9 Ff (FP.K.U2L4) | 8 | fan fat feather fin fish fit foot fork |
| 10 | L10 Dd (FP.K.U2L5) | 9 | dad desk dig dip dog doll door dry duck |

- 데이터 파일: `js/words.js`(`window.CROCO_WORDS = {book, source, levels, notYet, needVoice, words}`) — `tools/build_words.py`가 생성. 직접 편집하지 않는다.
- 출처(2026-12-09): 레벨 2–10 = 콘스텔라 레슨팩(`Phonics/공통자료/<tb_id>-lesson-pack/`)을 공통 단어표 phonics-kit `tools/lessons.py`의 `lesson(n).targets` 그대로 — 팩에 그림과 공식 녹음이 둘 다 있고 그 레슨 소리를 가진 단어(자음 레슨: 그 글자로 시작, 짧은 모음 레슨: 그 모음으로 시작하거나 c-a-t처럼 닫힌 한 음절). 레벨 1 = 레슨팩 FP.K.U1L1의 m단어 18개(2026-11-22 그대로, `build_words.py`에 고정). 예전 교재 자료집(`b2_book_FPRK.json`) 기반 단어·Phonics Island 카드는 더 쓰지 않는다.
- 카드 그림: 팩 그림을 `tools/rep_cards.py`의 `cut_white` + `fit_card`로 기존 카드와 같게 맞춤(512×539 WebP, `assets/cards/`) → `tools/card_boxes.py`. 같은 단어는 여러 레슨에서도 같은 그림(cat L2·L8 등). 레벨에서 빠진 단어의 카드는 지운다. 카드 뒷면은 그 레슨 글자(2026-12-09, 예전엔 늘 m). 카드 단어의 굵은 글자 = 첫 글자, 짧은 모음 레슨은 그 모음(C**a**t).
- 판 구성: 이빨 10개 중 단계 수(1–3)만큼 함정 단어, 나머지는 그 레벨의 다른 단어(모자라면 다시 섞어 채움, `startRound`).
- 판정용 기대 소리열: `js/phonemes.js`(`tools/build_phonemes.py`, 서버 G2P). 기기 안 인식(whisper)용 같은 단어 표기(복수형·동음어)는 `js/stt.js` `SAME`(L2–10 단어 추가, 2026-12-09).
- 다른 레슨 추가: `build_words.py`는 `lessons.py`의 과(`lessons.ALL`)를 차례로 레벨로 만든다. 지금 `lessons.py`가 10과까지라 L11 이후는 레벨이 아니다(`notYet`). 다시 만들기: `build_words.py` → `build_phonemes.py` → `build_voice.py` → `card_boxes.py`.

## 4. 레벨·난이도
- 학습 레벨 10개(Lesson 1–10, 레벨마다 음가·단어·이빨 글자). 레슨마다 난이도 3단계, 다음 레슨은 1단계부터(2026-11-22).

| 단계 | 함정 이빨(10개 중) | 첫 이빨 | 함정까지 평균 안전한 누름 |
|---|---|---|---|
| 1 | 1 | 함정일 수 있음 | 약 4.5 |
| 2 | 2 | 안 물림 | 약 3.3 |
| 3 | 3 | 안 물림 | 약 2.5 |

- 레벨은 고르지 않는다. START는 이 기기에 저장된 레벨(공통 기록 `phonics.progress`, 열린 범위 안)과 그 레슨의 단계(`croco.step.v1`)부터 이어 한다. 레벨 고르기 메뉴 코드(`levelMenu`)는 남아 있지만 여는 버튼이 없다(타이틀 레벨 칩 `#lvPick`은 CSS로 숨김).
- **레슨 링크 `?lesson=N`**(2026-12-10, 콘스텔라 과별 콘텐츠 'G-Learning · Croco · L<n> <소리>' 10개, 용도 G-Learning): 저장된 레벨·잠금과 상관없이 레벨 N(= Lesson N)에서 시작한다(10보다 크면 10). 단계는 `croco.step.v1`이 N의 기록이면 하던 단계(와 어려운 판 횟수)부터, 마지막으로 한 레슨이 다르면 1단계부터 — 단계 기록은 기기에 마지막 레슨 하나만 남는다. 설명도 N의 단어로 한다. 링크로 들어와도 3단계를 잘하면 Next Level로 다음 레슨에 넘어가고, 그 뒤 링크를 다시 열면 N의 1단계부터다. `?level=N`도 같고(둘 다 있으면 `level`), `&step=K`는 QA용 단계 지정. 이 처리는 2026-12-09 커밋(`e3b529f`) 그대로이고 12-10 커밋은 없다. 판이 시작되면 N이 공통 기록의 레벨로 저장된다.
- **잘한 판** = 두 사람이 합쳐 3단어 이상 맞게 말하고 놓친 단어 1개 이하(틀림 2번·무응답·JUMP가 놓침, 판정 불가는 제외). 잘한 판만 결과 화면에 Next Level이 나온다 — 1·2단계면 다음 단계, 3단계면 다음 레슨 1단계(레벨 10의 3단계는 Next Level 없음). 그 밖에는 Play Again만.
- **어려운 판** = 맞게 말한 단어 1개 이하. 두 판 연속이면 한 단계 아래(1단계 밑, 이전 레슨으로는 안 내려감).
- 단계는 화면에 표시하지 않고, 2·3단계 판 시작에 크로코가 "조심해! 함정 이빨이 두/세 개야!"라고 알린다(2026-11-23).
- 게임 화면 왼쪽 위(로고 아래) 레벨 표시 `#lvTag`: 초록 'Level N' + 레슨 이름(Mm, Short a, Ss …). 보기만(누를 수 없음), 타이틀·결과에서는 숨김. 타이머 없음.
- 말하기 판정: 틀린 시도 2번이면 "Good try!"(한국어 "괜찮아, 다음엔 잘할 수 있어!", 2026-12-02) 하고 카드 없이 넘어간다. 조용하면 음가 + 단어를 한 번 더 읽고 다시 기다리고, 또 조용하면(약 20초) 넘어간다. '먼 소리'(옆 사람 말)는 시도로 치지 않고 다시 읽어 준다.

## 5. 보상·피드백
| 보상 | 획득 | 용도 | 저장 |
|---|---|---|---|
| 모은 카드 | 단어를 맞게 말하면 +1, 함정을 누르면 −2(가진 만큼만, 2026-11-22) | 점수 — 판 끝에 카드가 많은 쪽이 이김, 같으면 무승부(둘 다 승리 칩 +1) | 안 됨(판마다 비움) |
| 지갑 카드 | 맞게 말해 얻은 카드마다 +1(함정으로 잃는 카드는 지갑과 무관) | 타이틀 CHARACTERS에서 캐릭터 구입(Frog 3 · Tiger 6 · Bunny 9 · Lion 12장, Girl·Bear 무료) — 플레이어마다 골라 게임·결과에 나온다 | `croco.wallet.v1`(산·고른 캐릭터는 10절) |
| 레벨별 승리 칩 | 판을 이긴 쪽 +1(무승부면 둘 다) | 이름표 옆 왕관·승수(지금 레벨 강조, 0승 흐리게, `renderWins`) | 안 됨(새로고침하면 0) |

- 결과 화면: 입체 리본 "Player N Wins!"(미리 구운 이미지, 두 언어 모두 영어), 무승부는 "It's a Tie!"(글자), 왕관 쓴 승자 아바타, 승리 칩 +1 팝, Play Again(다시하기 화살표만 있는 주황 원형 버튼, 2026-12-09) + 잘한 판에만 Next Level.
- 칭찬 대사(great2/great3)는 중요한 순간에만(2026-12-02, 사용자 "게임 중간에 독려를 너무 많이 하는것도 학습에 방해"): 플레이어마다 그 판 첫 성공과 연속 성공 3번째마다(1·3·6·9…, `praiseOk`). 놓친 단어(틀림 2번·무응답·JUMP)는 연속을 끊고 판정 불가는 그대로 둔다. 다른 성공도 효과음·✓·별·카드 쌓기는 그대로, 판 끝 승리 대사도 그대로.
- 연출: 안전 이빨 반짝이·별, 덥석 때 화면 흔들림·보라 폭발, 결과 팡파르·색종이 비. 판이 진행될수록 BGM이 최대 7% 빨라지고 절반부터 심장 박동이 들어간다. 음악 볼륨은 0.25(2026-11-22, 0.1에서 올림 — 게임 중 가장 작았음, 들리는 크기 약 -32.6 LUFS).

## 6. 튜터·음성·발음 판정
- 튜터: 3D 악어(`js/croc.js`, SDF 클레이 모델). 음성만으로 설명한다 — 설명 말풍선은 화면에서 숨기고 글은 화면 읽기 도구용으로만 남김(2026-12-02, `css/style.css`의 `#bubble` 규칙), 말하는 동안 윗턱이 움직인다. 표정(안전 ^^ / 함정 놀람), 콧김·발가락 움직임. 2026-11-20 "기존 튜터 유지" 결정에 해당한다.
- 튜터 음성: `tools/build_voice.py` 기본 엔진 phonics-api TTS(phonics-kit `tts_voice`).
  - 영어: Azure en-US-AvaMultilingualNeural을 예전 'aiden' 목소리에 맞춰 음높이·빠르기 조정(×1.109/×1.035).
  - 한국어(2026-12-02): ko-KR-SunHi HD(+5%, SSML) — Ava가 한국어를 영어 억양으로 읽어 사용자가 다섯 목소리 중 골랐다. 대사를 부드러운 말투로 바꿨다(tut3·5·7·8·jump). 함정 대사는 '앗! 함정 단어야~'로 읽힌다('함정'이 '한정'으로 들려서). 한국어 '앗!'(uhoh) 클립 뒤 잡음을 잘라냈다(2026-12-09).
  - 새로 만든 대사는 Whisper로 다시 받아 적어 확인한다. 공용 대사(차례·말해 봐·칭찬·승리 등)는 Magic Block 녹음을 그대로 쓴다(한국어 great1 제외). 예전 회사 TTS는 `--engine qwen`.
- 단어 음성·음가: 전부 레슨팩 공식 녹음(2026-12-09) — 레벨 1은 FP.K.U1L1, 레벨 2–10은 각 과 콘스텔라 팩의 `words/<w>.mp3`·`phonemes/<글자>.mp3`. Magic Block·Phonics Island·TTS는 녹음이 없는 단어용 예비 경로로만 남아 있다(지금 98단어 모두 팩 녹음).
- 발음 판정(`judgeWord`):

| 조건 | 동작 |
|---|---|
| 기기에 phonics-api 키 있음 + 서버 사용 가능 | 들은 소리를 16 kHz WAV로 `/v1/speech/analyze` 전송 → `PhonicsAPI.judge`로 그 레벨의 다른 단어와 비교. ok → 통과, 틀림·가까움 → "Try again! Listen." + 다시 들려줌(시도 1회), 먼 소리 → 다시 들려줌(시도 아님) |
| 키 없음 / 서버 실패 | 기기 안 whisper tiny.en(`js/stt.js` + `js/stt-worker.js`, `stt/` 약 55 MB, 첫 터치·START 뒤 백그라운드 로드)이 판정: 단어 자체(복수형·동음어 `SAME`)가 들려야 통과, 레벨의 다른 단어·다른 말이면 틀림, 아무 글자도 없으면 시도 아님. 녹음은 기기 밖으로 나가지 않는다 |
| 판정 불가: 마이크 없음·거부, 또는 서버도 인식기도 못 씀(인식기 실패·`file://`·8초 넘게 로딩 중) | 말하기를 건너뛰고 카드 없이 넘어간다. 아무 소리나 통과시키지 않는다 |
| 마이크 허용 대기 | 최대 약 20초 기다림, 그동안 JUMP 가능 |

- 너그러운 판정(2026-12-09, 사용자 "판정 너무 까다롭게 하지마"): 공통 판정의 가까운 소리에 아이 발음 f~s, f~p, f~th, v~b, v/b~dh, s~th, z~s를 더했다(`js/phonics-api.js` `NEAR`). 서버의 단독 'o'는 ow로 읽는다(comb·toe).
- 서버 호출 제한 시간 6초. 5xx 응답 뒤 15초, 시간 초과·네트워크 오류 뒤 60초 동안 서버를 건너뛰고 기기가 판정한다(`js/phonics-api.js`). `?debug`이면 판정 결과를 화면에 표시한다.
- API 키 값은 문서·저장소에 적지 않는다.

## 7. 화면·UI 요구사항
- 기준: 화면 비율에 맞춰 크기를 조정한다(`--u = min(1vh, .62vw)`, 세로 화면은 `.95vw`). 16:9, 4:3(1024×768), 세로(820×1180)를 QA한다. 4:3·세로에서는 배경을 1.12~1.3배 확대한다(`fitRoom`).
- 상단 바: 왼쪽 로고(게임 중 그 아래 레벨 표시), 가운데 지시 단어 카드(움직이는 덥석 배지 + 다시 듣기), 오른쪽 EN|한 · 소리 · 나가기. 타이틀 왼쪽 위에 phonics-api 키 버튼(점 초록 = 서버가 판정)과 CHARACTERS 버튼(게임·설명 중 숨김).
- 언어 토글: 타이틀에만 있고, 처음엔 한국어. 튜터 음성만 바뀌고 화면 글자는 두 언어 모두 영어(파닉스 공통 규칙).
- 버튼 크기: 상단 버튼은 UI 표준(7.6tu, 가장자리 3tu, 가로 화면) — 1024×768에서 44 px, 가장자리 17 px(Toy-Catch와 같은 자리). 이빨은 3D 레이캐스트로 고르고, 이빨에 안 맞으면 더 큰 투명 판정 영역으로 고른다(`js/stage.js` `S.pick`).
- 하단 양쪽 구석: 플레이어 아바타 + 카드 더미 + 승리 칩. 결과 버튼은 세로 화면에서 위아래로 쌓인다. 말하기 마이크는 화면 가운데 악어 아래턱에 겹친다.
- 예외 상태: 마이크 거부·없음 → 말하기 건너뜀(카드 없음). 키 없음·오프라인 → 기기 안 whisper가 판정(`file://`에서는 인식기가 없어 키가 없으면 말하기 건너뜀). 첫 터치 전 소리 잠김 → 설명은 줄마다 읽을 시간만큼 기다리며 진행하고, 첫 터치에 지금 줄부터 소리 낸다.
- 휴대폰 가로(높이 500px 이하 터치 화면, 2026-11-26~27, 배치는 PC와 같고 버튼만 확대): 카드 스피커 64(인트로 80), JUMP 64, START 183×64(Eye Catch 폰과 같음, 2026-12-09), Play Again(원형)·Next Level 53, 상단 43. 첫 화면 악어·로고를 조금 줄여 START가 앞니 글자를 가리지 않음. 이빨(3D 24~42)과 마이크 52는 그대로(키우면 악어·글자를 가림). 버튼은 화면 가장자리에서 12px(아래 14px), 서로 8px 이상 떨어짐. 휴대폰을 세로로 들면 "Turn your phone sideways" 안내 (화면 짧은 변이 500px를 넘는 기기 — 태블릿 분할 화면 포함 — 에서는 안 뜸). 태블릿·PC 화면은 그대로(전후 위치 비교로 확인).

## 8. 기술 구성
- 스택: Vanilla HTML/CSS/JS, 빌드 없음. three.js r186 IIFE(`vendor/three.iife.js`). 글꼴 Baloo 2(`css/font.css`에 데이터 URL), Jua 부분 글꼴(`css/font-ko.css`, 2026-12-02 다시 자름). `file://`로 열어도 동작한다(음성·글꼴 내장) — 단 기기 안 인식기는 http(s)에서만.

| 파일 | 역할 |
|---|---|
| `index.html` | 화면 마크업(타이틀·게임·결과·상단 바) |
| `js/game.js` | 진행·턴·말하기·결과·레벨·단계·튜터 설명·EN/한·CHARACTERS |
| `js/croc.js` | 3D 악어(SDF 클레이, 턱·이빨·눈·표정, AO 굽기) |
| `js/sdf.js` · `js/stage.js` | SDF + Surface Nets 메셔 / 카메라·조명·그림자·피킹 |
| `js/audio.js` | 음성·효과음·BGM·긴장도, 마이크(`Mic.listen`) |
| `js/phonics-api.js` · `js/phonics-progress.js` | phonics-kit에서 복사(키 대화상자, analyze, judge, `?debug` / 공통 기록) — kit에서 고친 뒤 다시 복사 |
| `js/stt.js` · `js/stt-worker.js` · `stt/` | 기기 안 whisper tiny.en 인식기(Eye Catch 복사) |
| `js/fx.js` | 반짝이·별·색종이·보라 폭발 |
| `js/words.js` · `js/phonemes.js` | 생성물: 레벨 단어 / 기대 소리열 |
| `js/voice.js` · `voice-data.js` · `bgm-data.js` · `bgm-game-data.js` | 생성물: 음성 목록·base64 음성·BGM |
| `js/card-boxes.js` · `js/rb-text.js` | 생성물: 카드 그림 영역 / 결과 리본 글자 |
| `dev/croc.html` | 악어 모델 확인용 |

- 실행: `실행.command` 더블클릭 → `tools/serve.py 5211`(no-cache 서버) → http://127.0.0.1:5211/. 또는 `index.html` 직접 열기.
- 배포: 공개 저장소, GitHub Pages(main `/` 레거시 빌드, `.nojekyll`). push가 곧 배포(약 30초). push 전에 경로 대소문자와 TTS 환경값 노출을 점검한다(스킬 규칙). 2026-12-11 확인: 배포본 = `404f764`.

## 9. 에셋·생성 파이프라인
| 에셋 | 스크립트 | 실행 |
|---|---|---|
| 레벨 단어 + 카드 그림 | `tools/build_words.py`(팩 그림을 `rep_cards.py` `cut_white` + `fit_card`로 맞춤) → `tools/card_boxes.py` | `uv run --with pillow --with numpy --with scipy python tools/build_words.py` → `uv run --with pillow --with numpy python tools/card_boxes.py` |
| 기대 소리열 | `tools/build_phonemes.py` | `python3 tools/build_phonemes.py` |
| 음성 | `tools/build_voice.py`(단어·음가는 레슨팩 녹음, 대사는 phonics-api TTS) | `uv run --with numpy python tools/build_voice.py`(예전 목소리 `--engine qwen`) |
| 타이틀 BGM / 게임 BGM | `tools/make_bgm.py`(2026-11-22 정글 그루브 D 126 BPM) / `tools/make_bgm_game.py`(A단조 150 BPM) | `uv run --with numpy … python tools/make_bgm*.py` |
| 로고·배경 | `tools/import_art.py` | `uv run --with pillow python tools/import_art.py --bg <파일> / --logo <파일>`(다운로드 폴더에서 이름으로만) |
| 덥석 배지 · 결과 리본 글자 · 도는 글자 · 아바타 | `make_bite_badge.py` · `make_banner_text.py` · `make_orbit_letters.py` · `crop_avatars.py` | 악어 얼굴·문구·색을 바꾼 뒤 다시 실행 |
| 글꼴 | `tools/embed_font.py` · `tools/make_ko_font.py` | 한국어 문구를 바꾼 뒤 다시 실행 |

- START 그림 `assets/img/start.webp`는 Eye Catch의 START GAME 그림이다(생성 스크립트 없음, 2026-12-09).

## 10. 저장 데이터
| 키 | 저장소 | 내용 |
|---|---|---|
| `croco.lang.v1` | localStorage | 언어 `en`/`ko` |
| `croco-muted` | localStorage | 음소거 `1`/`0` |
| `phonics_api_key` | localStorage | 기기별 phonics-api 키(값은 문서·저장소에 적지 않음) |
| `croco.step.v1` | localStorage | 마지막 레슨의 난이도 `{lesson, step 1–3, poor}` — 판 시작과 판 끝에 저장 |
| `croco.wallet.v1` | localStorage | 지갑 `{earned, spent}`(CHARACTERS 상점) |
| `croco.owned.v1` · `croco.pick.v1` | localStorage | 산 캐릭터 / 플레이어별 고른 캐릭터 `[1P, 2P]` |
| `croco.album.v1` | localStorage | 예전 MY CARDS 앨범 — 지갑이 없을 때 한 번 읽어 지갑으로 옮김 |
| `croco.howto.v1` | localStorage | 예전 "설명 1회" 표시 — 지금은 시작할 때 지운다 |

- 공통 기록(`phonics.progress`의 `croco`): 판 시작마다 레벨(`setLevel`), 판 끝에 결과(`played`: level·lesson·step·승자·무승부·두 사람 카드 수·잃은 카드·물린 사람·누른 안전 이빨·맞게 말한 단어·놓친 단어·JUMP·건너뜀·시간). 다시 열면 저장된 레벨로 이어진다(2026-11-22). 레벨별 승리 칩은 저장 안 됨.

## 11. QA
- headless Playwright + 실제 Chrome(Metal). 사용자 브라우저는 쓰지 않는다. `window.__ready && window.__intro`를 기다린 뒤 START. 훅: `window.__test`, `window.__croco`. 이 문서를 쓰면서는 실행하지 않았다.

| 스크립트 | 검사 내용 / 통과 기준 |
|---|---|
| `tools/qa/qa_flow.py` | 실제 클릭으로 한 판 → 결과 화면 도달 |
| `tools/qa/qa_sizes.py` | 1024×768 · 1180×820 · 1920×1080 · 820×1180, 마이크 없음 → 말하기 건너뜀(카드 없음), 대기 손 |
| `tools/qa/qa_sayit.py` | 말하기 규칙: JUMP·맞음·틀림 2번("Good try!")·조용함(점프 안내)·판정 불가·마이크 없음·키 없음·서버 실패 모두 카드 없음(아무 소리 통과 없음), 실시간 조용함 약 20초 뒤 넘어감 |
| `tools/qa/qa_say_api.py [api\|device]` | phonics-api 판정: 맞음·다른 단어·옆 사람 말·틀림 2번. device = 키 없이 기기 안 인식기 |
| `tools/qa/qa_levels.py` | 레벨마다 음성·카드·이빨 글자, 다음 레벨·다시 하기·마지막 레벨 |
| `tools/qa/qa_wins.py` | 덥석 뒤 다시 읽기 순서, 승리 칩 개수, 3사이즈에서 겹침 없음 |
| `tools/qa/qa_tutor.py` · `qa_tutor_voice.py` | 설명 → 타이틀 → 게임, Skip, EN/한, 말풍선(화면 읽기용) 글자와 음성 일치 |
| `qa_again` · `qa_file` · `qa_cards` · `qa_intro_letters` · `qa_turn` · `console` | 다시 하기·홈, `file://`, 카드 비행, 도는 글자, 말풍선 꼬리, SDF 경고 |
| 배포 후 | 카드·음성 파일 전부 200, 콘솔 오류·실패 요청 없음, 한 판 진행 |

## 12. 알려진 이슈·보완 필요
- [반영] 말하기 JUMP(2026-11-22): 카드 윗모서리 초록 JUMP, 누르면 카드는 아무도 안 가짐. 첫 조용한 차례에 장갑·음성 안내.
- [반영] 무한 반복 해결(2026-11-22): 틀림 2번 → "Good try!", 침묵은 한 번 다시 읽고 약 20초 뒤 카드 없이 넘어간다.
- [높음] 이빨 고르기에 파닉스 판단이 없다(이빨 10개에 같은 글자).
- [반영] 진도·레벨(2026-11-22): 레벨은 고르지 않고 이어 하기만 — START는 저장된 레벨부터, 판이 끝나면 Next Level로 Lesson 1 → 2 → 3 …. 게임 화면 왼쪽 위 Level 표시는 보기만. 승리 기록은 아직 저장 안 됨.
- [반영] 판정 불가 규칙(2026-11-22): 아무 소리 통과 삭제. 키가 없거나 서버가 실패하면 기기 안 whisper가 판정하고, 마이크가 없거나 인식기도 못 쓰면 카드 없이 넘어간다. 공통 판정에 모음·첫소리 규칙.
- [중간] 1단계에서 함정이 첫 이빨이면(10%) 말하기 0회로 판이 끝난다(2단계부터는 첫 이빨이 안 물림).
- [중간] 1인 모드·학급 모드가 없다. 마이크 하나를 같이 써서 누가 말했는지 구분하지 못한다.
- [낮음] Lesson 11 이후 레벨이 없다(phonics-kit `lessons.py`가 10과까지, 레슨팩 없음).
- [반영] 상단 버튼 = UI 표준(1024×768 44 px, 1920×1080 82 px).
- [반영] 레벨 1 = 레슨팩 m단어 18개(2026-11-22).
- [반영] 보상(2026-11-22): 말해서 얻은 카드가 지갑(`croco.wallet.v1`)에 쌓이고, 타이틀 CHARACTERS에서 캐릭터를 산다(3 · 6 · 9 · 12장) — 플레이어마다 골라 게임·결과에 나온다. 함정으로 잃는 카드는 지갑과 무관.
- [반영] 게임 레벨(2026-11-22): 레슨마다 난이도 3단계 — 함정 이빨 1 → 2 → 3, 2단계부터 첫 이빨은 안 물림. 잘한 판만 다음 단계, 3단계를 잘하면 다음 레슨.
- [반영] 단계 표시 정리(2026-11-23): 결과 화면 'LEVEL UP! ★★☆' 라벨과 레벨 옆 별을 뺐다 — 잘한 판은 언제나 Next Level, 함정 이빨 수는 판 시작에 말로만 알린다.
- [반영] 레벨 배지를 로고에서 띄웠다(2026-12-28, 사용자: "로고와 너무 붙어있는거 아닌지" → "다 맞추고"): PC 4px·폰 2px이던 간격을 PC 8px(720 높이 기준, 화면에 비례)·폰 가로 6px로. Magic Block·Eye Catch도 같은 간격.
- [낮음] 튜터 설명이 매 방문 자동 재생된다(Skip 가능). 반복 플레이 때 시작이 늦다.
- [반영] README·주석을 코드에 맞췄다(2026-12-11): README 배경음악(타이틀 = 정글 그루브 D장조 126 BPM 30.5초, `bgm_engine`, 음량)·음성 절(phonics-api TTS — 영어 Ava를 aiden 높이·빠르기로, 한국어 SunHi HD +5 %, Whisper 다시 받아쓰기, `--engine qwen`은 예전 목소리), 너그러운 판정(f~s 등, 맨 'o' = ow)·카드 뒷면 레슨 글자·`?lesson=N`(저장된 단계가 그 레슨 것이면 이어서, 아니면 1단계, `&step=K`)·승리 칩(왕관+수) 문장; `make_bgm_game.py`·`build_voice.py`·`audio.js`·`game.js` 머리 주석.
- [반영] 레벨 2–10 = 콘스텔라 레슨팩(2026-12-09): 단어·카드 그림·단어 녹음·음가 모두 팩, 공통 단어표 phonics-kit `lessons.py`. 카드 뒷면에 레슨 글자.
- [반영] 한국어 목소리 SunHi HD, 칭찬은 중요한 순간에만, 부드러운 한국어 대사, 설명 말풍선 숨김(2026-12-02).
- [반영] 너그러운 발음 판정(2026-12-09): 아이 발음 f~s 등 마찰음을 가까운 소리로.
- [반영] START = Eye Catch START GAME 그림, Play Again = 원형 아이콘(2026-12-09).
- [반영] 레슨 링크 `?lesson=N`(2026-12-10): 콘스텔라에 과별 10개 등록. 그 레슨에서 시작하고, 마지막으로 한 레슨이 N이면 하던 단계부터, 아니면 1단계부터(4절).
