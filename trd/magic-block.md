---
id: magic-block
title: Magic Block
title_ko: 매직 블록
tagline: 친구와 번갈아 레슨 소리 블록을 빼고 그 단어를 소리 내어 읽는 3D 젠가
players: 2인
skill: 레슨 소리 단어 고르기(같은 운의 다른 단어와 구별) + 튜터를 따라 단어 말하기 — m부터 d까지
scope: FPR K Lesson 1–10(m a s t p n i c f d) · 레슨팩 L1–L10 목표 소리 단어 + 그 소리가 없는 단어 26개
stack: Vite + TypeScript + three.js + cannon-es (기기 안 인식 transformers.js whisper-tiny.en)
repo: https://github.com/jinilee-hue/Magic-Block
url: https://jinilee-hue.github.io/Magic-Block/
updated: 2026-12-11
---

# Magic Block TRD

## 1. 개요
- **목적**: FPR K Lesson 1–10(m · short a · s · t · p · n · short i · c · f · d)의 레슨 소리 단어로 소리 찾기와 소리 내어 읽기를 2인 대전 젠가로 연습한다. 처음엔 Lesson 1(Mm)만 있었고, 2026-12-09에 Lesson 1–10으로 넓혔다.
- **대상 연령**: 5~7세(유치원). README는 "FPR K · 5세"라고 적고 있다.
- **학습 목표**
  - 탑에 쓰인 단어 중 레슨 소리가 있는 블럭(이하 목표 블럭)을 고른다. 자음 레슨은 그 글자로 시작하는 단어, 단모음 레슨(2 a, 7 i)은 그 소리가 들어 있는 단어다. 다른 단어에는 그 레슨 글자가 하나도 없다(레슨 1 2026-11-22, 레슨 2–10 2026-12-09 — c 레슨은 k도 없음).
  - 블럭을 빼면 여우가 "Now say the word."와 함께 단어를 먼저 읽어 주고, 아이가 따라 읽는다. 혼자 해독하는 읽기가 아니라 따라 말하기다.
- **플레이 인원**: 2인 고정이며 한 기기에서 번갈아 한다. 1인 모드는 없다.
- **한 판 시간**: 6~10분(추정). 목표 블럭 11~17개(레벨·레슨에 따라 다름)마다 읽기 차례가 있고, 잘못 고른 횟수에 따라 달라진다.

## 2. 게임 흐름
1. (선택) 인트로 영상: `public/intro.mp4`가 있을 때만 재생된다. 현재는 파일이 없어 바로 타이틀로 간다.
2. 타이틀: 11층 탑 위에 로고와 START가 있다. 탑에는 다음 판 레슨의 단어가 큰 끝 글자로 쓰여 있다. 첫 터치에 배경음악과 여우 인사가 나온다.
3. 캐릭터 고르기: P1이 동물 4종(토끼·고양이·강아지·판다) 중 하나를 고르고, 이어서 P2가 고른다. 'Ready?'가 나오면 다시 고르기 또는 시작을 누른다.
4. 게임 안내: 첫 판은 인사 → 번갈아 하기 → 레슨 규칙("Find a block that starts with s!" + /s/ /s/, 단모음 레슨은 "Find a block with this sound!" + /a/ /a/) → 빼서 읽으면 내 것 → 많이 모으면 승리 → 세 번 틀리면 무너짐(실수 한도가 2인 레벨 6은 생략) → 탑 돌리기 안내. 다음 판부터는 인사와 레슨 규칙만 한다. 안내 중에는 SKIP으로 바로 첫 차례로 간다.
5. 한 차례(핵심 루프)
   1. 여우가 "Player N, your turn!"이라고 말하고, 차례인 플레이어 카드에 불이 들어온다. 말풍선은 없다(2026-12-02).
   2. 탑을 드래그로 돌려 보고 블럭을 탭한다.
   3. **목표 블럭을 고른 경우**: 블럭이 빠져 떠오른 뒤 그림 카드로 회전한다. 여우가 "Now say the word."와 단어를 읽고 마이크가 열린다. 맞게 읽었다고 판정되면 카드가 블럭으로 돌아가 플레이어 카드로 날아간다. JUMP, 틀린 시도 2번("Good try!"), 두 번 조용함, 판정 불가이면 블럭은 아무도 못 갖고 그 자리에서 사라진다(2026-11-22). 어느 쪽이든 차례가 넘어간다.
   4. **목표가 아닌 블럭을 고른 경우**: 블럭이 흔들리기만 하고, 여우가 "Uh-oh! dog — It starts with /d/ /d/"라고 말한다. 단모음 레슨에서는 "Uh-oh! bed — It doesn't have this sound." + /a/ /a/라고 말한다. ✕가 하나 붙고 모은 블럭 1개가 빠지며 차례가 넘어간다. 한 번만 더 틀리면 무너지는 상태가 되면 경고 대사가 나온다.
6. 종료 조건
   - 목표 블럭을 다 빼면 여우가 레슨별 마무리 대사("Wow! All the s blocks are out!")를 하고 탑이 와르르 무너진다. 블럭을 더 많이 모은 사람이 이긴다(동점 있음).
   - 한 사람의 ✕가 3개(레벨 6은 2개)가 되면 탑이 넘어지고 그 사람이 진다.
7. 결과(펼친 책): 레벨이 오르면 LEVEL UP!(새 레슨이면 LESSON n · Aa)이 뜬다. Play Again 또는 Home을 고른다.

## 3. 콘텐츠·데이터
| 구분 | 내용 | 개수 | 출처 |
|---|---|---|---|
| 레슨 | 1 m · 2 short a · 3 s · 4 t · 5 p · 6 n · 7 short i · 8 c · 9 f · 10 d (FP.K.U1L1–U1L5, FP.K.U2L1–U2L5) | 10 | `words.json`의 `lessons`, phonics-kit `tools/lessons.py`(2026-12-09) |
| 목표 단어 | 레슨별 L1 18 · L2 14 · L3 10 · L4 12 · L5 7 · L6 6 · L7 10 · L8 10 · L9 8 · L10 9. 레슨 1: mail man map mask mat match meat mice milk mirror mitt monkey moon mop mouse mouth mug mushroom | 104(겹치는 단어를 빼면 98) | 레슨 1은 `tools/build_words.py`의 `M_WORDS` = 레슨팩 FP.K.U1L1의 m 단어 전부(2026-11-22, mice는 팩에만 있음). 레슨 2–10은 각 레슨팩 단어 중 그림과 공식 녹음이 둘 다 있는 것(`lessons.py`의 targets, 2026-12-09). |
| 다른 단어 | 레슨마다 26개, 그 레슨 글자가 어디에도 없다. 레슨 1: pan van fan cap tap cat hat bat hop pop rug tail turkey spoon sit lid egg doll heart gate fox gift kite ten sun dog | 레슨당 26 | 레슨 1은 `OTHER`: 레슨팩의 m 없는 단어 9개(lid egg doll heart gate fox gift kite ten, `PACK_OTHER`) + m단어와 운이 같은 Unit 1 단어 15개 + sun, dog. 레슨 2–10은 그 레슨팩의 다른 단어 → 10개 레슨팩의 그림·녹음 있는 단어(목표와 운이 맞는 짝 먼저, 그다음 앞 레슨 단어). 첫소리를 낱소리 하나로 말할 수 있는 단어만 쓴다(sh·ch·th 등 제외). |
| 그림 카드 | 목표 단어 전부 | 98 | 레슨팩 그림(대표이미지). |
| 음성 | 단어 136 · 낱소리 20 · 튜터 대사 영어 65 + 한국어 65 | 286 클립 | 단어는 모두 공식 녹음이다: 레슨팩 녹음 135개, rug는 콘스텔라 승인 녹음(`design/constella/rug.mp3`, 2026-12-09). 낱소리는 레슨 소리 10개(m a s t p n i c f d)가 각 레슨팩 음가이고, 나머지 첫소리(b e g h j k l r v w)는 FPR K 공식 녹음이다. 대사는 phonics-api TTS(6절). |

- 데이터 파일
  - `src/data/words.json`: `target: 'm'`, `words`(레슨 1의 44단어), `lessons`(10개: `n`, `tb_id`, `sound`, `label`, `letters`, `kind` consonant|vowel, 레슨 2–10은 자기 `words`). 단어마다 `w`, `m`(= 그 레슨 소리가 있음, 이름만 레슨 1에서 남음), `first`, `ko`, `rivals`(라임 단어), `alts`, 단모음 레슨은 `mark`(끝면에 보일 모음 위치). 레슨 1 단어에는 `pages`, `lessons`도 있다.
  - `cards.json`, `voice.json`, `mouth.json`
  - `phonemes.json`: 판정용 기대 소리열(모든 레슨 단어 + rivals, 337개)
- 한 판 구성: 레벨표(4절)의 층 수 × 3블럭 = 목표 블럭 + 다른 단어. 목표 단어는 레슨별 덱(레슨 1 `pj.mdeck.v1`, 레슨 2–10 `pj.mdeck.v1.L<n>`) 순서대로 다음 것을 쓰고, 덱을 다 쓰면 다시 섞는다.
- 단어가 적은 레슨: 목표 단어 수가 레벨의 목표 블럭 수보다 적으면 한 탑에 같은 단어가 최대 두 번 나온다(목표 블럭 수 = min(레벨의 수, 단어 수×2), 2026-12-09). 사용자: 괜찮음.
- 단모음 레슨(2 a, 7 i): 블럭 끝면과 틀린 블럭 팝업이 첫 글자 대신 모음을 보여 주고(`mark`), 판정의 라임 단어는 모음만 다른 단어다(bag → big, bug).
- **단어를 바꾸거나 레슨을 늘릴 때**: 레슨 2–10 단어는 phonics-kit `tools/lessons.py`(콘스텔라 레슨팩)에서 온다. 다음 순서로 다시 만든다.
  1. `build_words.py`로 단어 목록을 만든다.
  2. `build_voice.py`로 대사와 음성을 다시 만든다(끝에 `pack_voice.py` 실행).
  3. `import_cards.py`로 카드를 가져온다.
  4. `build_phonemes.py`로 기대 소리열을 만든다.
  5. `build_mouth_cues.py`로 입 모양을 만든다.

  11과 이후를 넣으려면 `game/levels.ts`의 `LESSONS`(10)를 늘리고, 자음 레슨이면 `build_voice.py`의 `LESSON_LETTERS`에 글자를 넣어 레슨 대사를 만들어야 한다.

## 4. 레벨·난이도
- 두 축이다: 레슨(1–10)과 그 안의 레벨 1–6(2026-12-09). 레벨은 고르지 않는다. START는 이 기기에 저장된 레슨·레벨(`pj.level.v1`, 두 사람 공용)부터 이어 한다.
  - 탑이 안 무너지고 뽑은 목표 블럭의 70% 이상을 맞게 읽으면 +1. 레벨 6 다음은 다음 레슨의 레벨 1이고, 레슨 10 레벨 6에서는 그대로다.
  - 무너지거나 40% 미만인 '어려운 판'이 두 번 이어지면 −1. 레벨 1 아래로, 앞 레슨으로는 내려가지 않는다(`src/game/levels.ts`, 2026-11-22·12-09).

| 레벨 | 층(×3블럭) | 목표 / 다른 단어 | 블럭 끝면 | 함정 | 실수 |
|---|---|---|---|---|---|
| 1 | 10 | 11 / 19 | 큰 첫 글자 | 없음 | 3 |
| 2 | 10 | 14 / 16 | 큰 첫 글자 | 없음 | 3 |
| 3 | 10 | 14 / 16 | 단어 전체, 첫 글자만 진하게 | 없음 | 3 |
| 4 | 11 | 15 / 18 | 3과 같음 | 운 맞는 단어(man/pan…)를 목표 블럭 옆에 | 3 |
| 5 | 12 | 17 / 19 | 단어 전체, 표시 없음 | 있음 | 3 |
| 6 | 12 | 17 / 19 | 5와 같음 | 있음 | 2 |

- 목표 단어가 적은 레슨은 목표 블럭이 min(표의 수, 단어 수×2)개이고 나머지는 다른 단어로 채운다. 단모음 레슨의 '첫 글자'는 모음이다.
- 게임 화면 로고 아래에 'LEVEL n Aa'(레벨 + 레슨 글자, 보기만). 2026-12-28 'LESSON n'을 뺐다(사용자: "레슨 표시하지마" → "매직블럭에도 레벨과 음가만", Croco의 'Level 1 Mm'처럼; 2026-12-09~27은 두 줄 LESSON n Aa / LEVEL n). 결과 화면에 LEVEL UP!, 새 레슨이면 LESSON n · Aa.
- **레슨 링크** `?lesson=N`(2026-12-10): 레슨마다 하나씩 있는 콘스텔라 콘텐츠 'G-Learning · Magic Block · L<n> <소리>'(usage G-Learning)가 이 주소를 연다. 저장된 레슨이 N이면 그 레벨부터 이어 하고, 다른 레슨이 저장돼 있으면 N레슨 레벨 1부터 한다. 판이 끝나면 평소처럼 저장되고 다음 레슨으로 이어진다. `&step=K`(예전 `?level=K`)는 QA용으로 레벨을 정한다.
- 차례 타이머는 없다. 듣기 창: 처음엔 소리 시작을 7초, 다시 읽어 준 뒤엔 8초 기다리고, 최대 4.5초 듣고, 끝 무음 0.8초에서 멈춘다(처음 0.3초 '딩'은 판정 안 함). 유휴 힌트: 7초 뒤 회전 화살표, 16초 뒤 여우가 "Look for s!"(레슨별)와 함께 화면 가운데에 가까운 목표 블럭에 노란 고리.

## 5. 보상·피드백
| 보상 | 조건 | 용도 |
|---|---|---|
| 블럭(1점) | 맞게 읽었다고 판정된 때만(2026-11-22). JUMP·틀린 시도 2번·두 번 조용함·판정 불가이면 아무도 못 갖는다. | 승패 판정. 얻을 때마다 지갑(`pj.wallet.v1`)에도 1개 — 나중에 ✕로 잃어도 지갑에는 남는다. |
| ✕ | 목표가 아닌 블럭을 고름 — 모은 블럭 1개도 빠짐(−1, 2026-11-22) | 3개(레벨 6은 2개)가 되면 탑이 넘어지고 패배 |
| 별 0~3 | 결과 화면, 플레이어별 블럭 수(0개 0 · 1–2개 1 · 3–4개 2 · 5개 이상 3) | 표시·공통 기록 |

- **축하 연출**
  - 블럭을 뺄 때 금빛 별
  - 카드가 나올 때 사탕 줄기·도는 별·반짝이(`game/cheer.ts`)
  - 읽기 성공 시 confetti와 여우 환호(칭찬 대사는 중요한 순간에만, 6절)
  - 결과 화면의 confetti 대포와 승자 왕관
- **결과 화면**(`ui/hud.ts` `showResult`)
  - 플레이어별 동물, 'Player N', 블럭 수, 별, ✕ 표시
  - 모은 단어를 실제 블럭 모양으로 그린 그림(`ui/blockshot.ts`, 탭하면 다시 들려줌)
  - 오른 때만 LEVEL UP! / LESSON n · Aa
  - Play Again / Home 버튼
- **동물 상점**(2026-11-22): 타이틀 ANIMALS에서 지갑의 블럭으로 동물을 산다(코알라 5 · 펭귄 10 · 햄스터 15 · 사자 20). 산 동물은 캐릭터 고르기에 나온다.
- 판이 끝나면 공통 기록(`phonics.progress`)에 읽은 단어 수·잃은 블럭·못 읽은 단어 수·실수·승자·별·레벨·레슨·시간을 남긴다(2026-11-22, 레슨은 2026-12-09부터). 중간에 나간 판은 남기지 않는다.

## 6. 튜터·음성·발음 판정
- **튜터**: 여우. 사용자 시트 `jenga_tutor.png`에서 4포즈(teach·read·jump·great)를 잘라 썼다.
  - 움직임: WebGL 메시와 뼈대(`ui/fox.ts`)로 숨쉬기·귀·꼬리를 움직이고, 위아래로 뛰지는 않는다.
  - 립싱크: Rhubarb 입모양 시간표(`data/mouth.json`)를 쓴다.
  - 말풍선은 없다(2026-12-02, `ui/foxsay.ts` 삭제). 안내는 목소리로만 하고, 차례는 불 들어온 플레이어 카드가 보여 준다.
- **튜터 음성**: 대사 영어 65줄과 한국어 65줄 = 기본 40줄 + 레슨 대사 25줄(2026-12-09: 자음 레슨 s t p n c f d마다 rule·look·allout, 단모음 레슨 공통 3줄, 틀린 블럭 이유 nothave). 규칙(rule)·찾기(look) 대사 뒤에는 그 레슨의 음가를 붙인다.
  - 영어: phonics-api TTS `en-US-AvaMultilingualNeural`, 예전 'aiden' 높이·빠르기로 보정(높이 ×1.109, 속도 ×1.035). `voice.json`의 `engine`·`voice`·`shape`에 적혀 있다.
  - 한국어(2026-12-02): `ko-KR-SunHi:DragonHDLatestNeural` +5%(SSML). Ava가 한국어를 영어 억양으로 읽어 사용자가 다섯 목소리 중 골랐다. 설정은 phonics-kit `tools/tts_voice.py`(`KO_VOICE`)에 있고, `voice.json`의 `shape.ko`는 쓰지 않는 예전 값이다.
  - 모든 대사는 만들 때 Whisper로 되읽어 확인하고, 다르게 들리면 표현을 바꿔 다시 만든다(phonics-kit `tutor_takes.py`). 한국어 '앗!'(uhoh)은 HD 목소리가 끝에 붙인 잡음 때문에 앞 0.6초만 쓴다(2026-12-09).
  - 한국어 대사를 부드러운 말투로 바꿨다(2026-12-02, 블럭 → 블록). "Good try!"의 한국어는 칭찬처럼 들리던 "좋아, 잘했어!" 대신 "괜찮아, 다음엔 잘할 수 있어!"다.
- **칭찬은 중요한 순간에만**(2026-12-02, 사용자 "게임 중간에 독려를 너무 많이 하는것도 학습에 방해"): 플레이어별 첫 성공과 연속 3번째 성공마다(1·3·6·9…) 칭찬 대사("Perfect! Pull it out!", "Great reading!" 등)를 한다(`game/praise.ts`). 목표 블럭 고르기와 맞게 읽기가 각각 성공 1번이다. 틀린 블럭·틀린 시도·JUMP·침묵이면 다시 센다. 다른 성공은 효과음·단어 음성·연출만 나오고, 판 끝 대사는 그대로다.
- **배경음악**: `tools/make_bgm.py`로 만든 128 BPM, 30초 루프다. 아이가 읽는 동안은 꺼진다.
- **발음 판정 순서**
  1. 기기에 키가 있으면 phonics-api `/v1/speech/analyze`(사내 Wav2Vec2, 녹음은 저장하지 않음)로 보낸다. 판정은 `PhonicsAPI.judge`가 들은 소리열을 단어 및 라임 단어와 비교한다(`core/apiCheck.ts`).
     - b로 시작하는 라임 단어는 m·p 단어일 때만 빼고 본다(입술소리, 2026-12-09 — dig/big처럼 다른 레슨에서는 진짜 잘못 읽은 것).
     - 너그러운 판정(2026-12-09, 사용자 "판정 너무 까다롭게 하지마"): 아이·한국어 화자에게 흔한 f~s · f~p · f~th · v~b · v~dh · b~dh · s~th · z~s를 가까운 소리로 친다(`vendor/phonics-api.js`). 서버가 'o'만 돌려주면(comb, toe) ow로 본다.
  2. 키가 없거나 오프라인·혼잡·6초 초과면 기기 안의 whisper-tiny.en(transformers.js, 웹워커)이 판정한다. 방식은 자유 받아쓰기와 강제 디코딩 점수 비교이고, 기준값은 RULE gap 8 / rgap 2 / minT −10 / maxNo 0.5다(`core/sttCheck.ts`). b 라임 단어를 빼는 것도 m·p 단어일 때만이다.
  3. 둘 다 판정할 수 없으면(whisper가 로딩 중이면 최대 8초 기다림) 블럭 없이 넘어간다. 소리만 났다고 통과시키지 않는다(2026-11-22).
- **규칙**
  - 무음은 통과하지 않는다.
  - 틀린 시도 2번이면 "Good try!" 후 블럭 없음. 조용하면 "I can't hear you. Say it loud!"와 함께 한 번 더 읽어 주고, 또 조용하면(약 20초) 블럭 없이 넘어간다. 판마다 첫 조용한 차례에 손이 JUMP 버튼을 두 번 톡 치며 "Want to skip? Tap the jump button!"이라고 안내한다.
  - `echoCancellation`은 끈다. 여우가 말하는 동안은 듣지 않는다.
- **키 관리**: 타이틀 왼쪽 위 열쇠 버튼(`PhonicsAPI.keyDialog`)으로 교사가 기기마다 한 번 입력한다. 코드와 repo에는 넣지 않는다. 점 색은 초록 = 서버, 회색 = 기기 안 판정이다. `?debug`를 붙이면 시도별 결과가 화면에 표시된다.

## 7. 화면·UI 요구사항
- **기준 단위**: 16:9 `--u = min(1vh, .5625vw)`, 4:3 이하 `--u = min(.82vh, .75vw)`(`style.css:4,603`). 가로·세로 모두 지원한다.
- **상단 바**: Toy-Catch 기준으로 버튼 7.6tu이고, 4:3보다 넓은 화면에 적용된다.
  - 오른쪽: EN|한 토글(타이틀만) · 소리 버튼(누르면 세로 볼륨 막대) · 나가기
  - 왼쪽: 열쇠 버튼(타이틀만)
- **나가기**: 타이틀에서는 `history.back`, 안 되면 `window.close`, 그래도 안 되면 새로고침한다. 게임·결과 화면에서는 한 번 탭하면 타이틀로 간다(`corner.ts:49-57`).
- **언어**: 타이틀에서만 바꿀 수 있고, 처음 들어오면 한국어다(고른 언어는 `pj.lang.v1`에 저장). 바뀌는 것은 여우 목소리뿐이다. 버튼·이름·결과 같은 화면 글(`data-i18n`)과 단어·소리는 두 언어 모두 영어다. 한글 글꼴은 Jua 서브셋이다(`tools/make_ko_font.py`, 대사를 바꾸면 다시 자름 — 2026-12-02·12-09).
- **차례 표시**: 차례인 플레이어 카드에 불이 들어온다. 여우 말풍선은 없다(2026-12-02).
- **레벨 표시**: 게임 화면 로고 아래 'LEVEL n Aa' 한 줄(2026-12-28, 'LESSON n' 없음).
- **터치 크기**
  - 코너 버튼 7.8u: 1024×768에서 약 44px(CSS 계산)
  - 마이크 16u, 다시 듣기 11u
  - 3D 블럭의 탭 크기는 측정하지 않았다.
- **조작**: 하단 가운데 원위치 버튼 하나. 드래그로 회전·기울이기, 두 손가락 또는 휠로 확대한다.
- **예외 상태**
  - 마이크 거부·미지원·권한 창 15초 무응답: 판정을 못 하므로 블럭 없이 넘어간다. "I said it" 버튼은 JUMP와 겹쳐 없앴다(2026-11-22).
  - 오프라인·키 없음: whisper가 판정한다. 모델 55MB가 `public/stt`에 들어 있다.
  - whisper 로딩 중: 최대 8초 기다렸다가 판정한다. 그래도 준비가 안 됐거나 오류면 블럭 없이 넘어간다(목소리만으로 통과하지 않음).
- 휴대폰 가로(높이 500px 이하 터치 화면, 2026-11-26~27, 배치는 PC와 같고 버튼만 확대): START 190×92, 마이크 72, 듣기·점프 62, 고르기·결과 버튼 높이 59~64, 상단 44. 되돌리기 46(키우면 블록 탑을 가림), 플레이어 카드 옆 단어 칩은 그대로. 버튼은 화면 가장자리에서 12px(아래 14px), 서로 8px 이상 떨어짐. 휴대폰을 세로로 들면 "Turn your phone sideways" 안내 (화면 짧은 변이 500px를 넘는 기기 — 태블릿 분할 화면 포함 — 에서는 안 뜸). 태블릿·PC 화면은 그대로(전후 위치 비교로 확인).

## 8. 기술 구성
- **스택**: Vite 7, TypeScript 5.9, three 0.186(탑·조명·그림자), cannon-es 0.20(붕괴 물리), @huggingface/transformers 4.3(whisper)

| 파일 | 역할 |
|---|---|
| `src/main.ts` | 부팅, 화면 전환, 첫 터치 소리, `?lesson`·`&step` 처리, 테스트 훅 `window.__pj` |
| `src/game/game.ts` | 차례·판정·실수·종료 흐름, 레슨별 단어 덱·대사(`lessonLines`) |
| `src/game/levels.ts` · `praise.ts` | 레슨·레벨 저장과 이동 / 칭찬 대사 시점 |
| `src/game/tower.ts` · `stage.ts` · `collapse.ts` | 탑 생성·블럭 아틀라스 / 카메라·조명·배경 / 붕괴 물리 |
| `src/game/cheer.ts` · `hintring.ts` · `spinhint.ts` | 정답 연출 / 힌트 고리 / 회전 안내 |
| `src/ui/hud.ts` · `picker.ts` · `title.ts` · `corner.ts` | 플레이어 카드·그림 카드·결과 / 캐릭터 고르기 / 타이틀 / 상단 바 |
| `src/ui/rewards.ts` · `shop.ts` · `animals.ts` | 지갑·별 / 동물 상점 / 동물 목록·가격 |
| `src/ui/fox.ts` | 여우 리그·립싱크(말풍선 `foxsay.ts`는 2026-12-02 삭제) |
| `src/core/mic.ts` · `stt.ts` · `sttWorker.ts` · `sttCheck.ts` · `apiCheck.ts` | 마이크·VAD / whisper 워커 / 판정 규칙 / phonics-api |
| `src/core/audio.ts` · `speech.ts` · `lang.ts` | 음악·효과음·볼륨 / 대사 재생 / 언어 |
| `src/vendor/phonics-api.js` · `phonics-progress.js` | phonics-kit 복사본(키 창·analyze·judge·가까운 소리) / 공통 기록 |

- **실행**: `npm install` 후 `npm run dev`(포트 5195 strictPort, `vite.config.ts`).
- **빌드**: `npm run build`(`tsc --noEmit && vite build`, base `./`).
- **배포**: main에 push하면 `.github/workflows/deploy.yml`(Node 22, `npm ci`, build)이 GitHub Pages에 올린다. `public/` 파일은 10분 캐시된다.
- **URL 옵션**: `?lesson=N`(레슨 링크, 4절) `&step=K`(= `?level=K`) · 테스트용 `?nointro` `?seed=` `?fake=1` `?nopick` `?m=map,mug` `?bh=` `?layers=` `?debug`

## 9. 에셋·생성 파이프라인
| 스크립트 | 산출물 | 실행 |
|---|---|---|
| `tools/build_words.py` | 레슨 1(교재 장부 + 레슨팩 FP.K.U1L1)과 레슨 2–10(phonics-kit `tools/lessons.py`)의 단어·rivals → `src/data/words.json` | `python3 tools/build_words.py` |
| `tools/build_phonemes.py` | 모든 레슨 단어와 rivals의 기대 소리열(서버 G2P) → `phonemes.json` | `python3 tools/build_phonemes.py` |
| `tools/build_voice.py` | 튜터 대사(영어 Ava, 한국어 SunHi HD — phonics-kit `tts_voice.py`·`tutor_takes.py`)·낱소리 → `public/voice/`, `voice.json`(끝에 `pack_voice.py` 실행) | `uv run --with numpy python tools/build_voice.py` |
| `tools/pack_voice.py` | 10개 레슨팩의 단어 음성·음가와 `design/constella/*.mp3`(rug)로 덮어쓰기 | 단독 실행 가능, 이어서 `build_mouth_cues.py` |
| `tools/build_mouth_cues.py` | Rhubarb 입모양 → `mouth.json` | 음성 변경 뒤 |
| `tools/import_cards.py` · `fit_cards.py` | 레슨 1–10 목표 단어 그림 카드 → `public/cards/`, `cards.json` | `uv run --with pillow --with numpy python tools/import_cards.py` |
| `tools/build_tutor*.py` · `tutor_eyes.py` | 여우 포즈·가중치·눈꺼풀·입 자리 → `public/fox/` | 그림 변경 시 |
| `tools/make_animals.py` · `make_key_btn.py` | 동물 배지 · 열쇠 버튼 webp | 그림 변경 시 |
| `tools/make_ko_font.py` | Jua 서브셋 → `public/fonts/Jua-ko.woff2` | 한국어 글 변경 시 |
| `tools/make_bgm.py` | 배경음악 → `public/bgm.mp3` | |
| `tools/find_sparkles.py` | 배경 반짝이 위치 → `sparkles.json` | 배경 변경 시 |
| `tools/word_sources.py` | 단어 출처 표 → `docs/word_sources.xlsx`(내부용, git 제외) | |

## 10. 저장 데이터
| localStorage 키 | 내용 | 위치 |
|---|---|---|
| `pj.mdeck.v1` · `pj.mdeck.v1.L<n>` | 아직 안 나온 목표 단어 순서(JSON 배열). 레슨 1은 앞 키, 레슨 2–10은 레슨별 키(2026-12-09) | `game/game.ts:50` |
| `pj.lang.v1` | `'en'` / `'ko'`(없으면 한국어) | `core/lang.ts:9` |
| `pj-settings-v1` | `{volume, music, sfx}` | `core/audio.ts:17` |
| `phonics_api_key` | phonics-api 키(교사가 입력, 값은 문서에 적지 않음) | `vendor/phonics-api.js` |
| `pj.level.v1` | `{lesson 1–10, level 1–6, poor}`(두 사람 공용). lesson이 없는 예전 저장은 레슨 1의 그 레벨로 이어 한다(2026-12-09). 저장이 없으면 공통 기록의 레벨과 마지막 판의 레슨을 쓴다. | `game/levels.ts:51` |
| `pj.wallet.v1` · `pj.animals.v1` | 모은 블럭 · 산 동물 | `ui/rewards.ts` |

- 판 결과는 공통 기록에 남긴다(2026-11-22). 기기 단위 저장이라 아이별 프로필은 없다.

## 11. QA
| 스크립트 | 검사 내용 | 통과 기준 |
|---|---|---|
| `npx tsc --noEmit -p .` + `npm run build` | 타입·빌드 | 오류 0 |
| `tools/qa/boot.py` | 헤드리스로 열어 콘솔 오류·멈춘 곳 확인 | 콘솔 오류 없음 |
| `tools/qa/sizes.py` | 6개 크기(1280×800, 1024×768, 1180×820, 1920×1080, 1366×1024, 820×1180)에서 플레이어 카드·상단 바 겹침, 여우·탑 겹침(말풍선 검사는 2026-12-02 뺌) | 겹침 없음 |
| `tools/qa/shot.py` · `sheet.py` · `thick.py` | 화면 캡처·비교 시트 | 눈으로 확인 |
| `tools/qa/flow.py ending` / `stt` | 마지막 블럭→붕괴→결과 / 실제 whisper에 틀린 단어→맞는 단어 | 결과 화면 도달 / 틀린 단어 거절·맞는 단어 통과 |
| `tools/qa/readflow.py [api\|device]` | 실제 게임에서 음성 클립으로 읽기 차례 진행 | 맞는 단어 통과 |
| `tools/qa/stt_set.py` · `stt_eval.ts` · `stt_grid.py` · `stt_rules.py` | 인식 규칙 튜닝(28단어 × 7목소리 × 4방) | `sttCheck.ts` 기준 정답 89%, 첫소리만 다른 단어 11~13%, 음악 0% |
| `tools/qa/voice_check.ts` · `ko_check.py` | 음성 파일을 다시 들어 단어 확인 / 한국어 글 넘침 | 단어로 들림 / 넘침 없음 |
| 스킬 `scripts/qa_strikes.py` · `qa_collapse_mc.py` | ✕3 흐름 / 붕괴 반복 실험 | 세 번째 실수에 탑이 넘어짐 |

- 배포 뒤에는 라이브 URL에서 바뀐 부분을 다시 확인한다(스킬 Finish 절차).

## 12. 알려진 이슈·보완 필요
- [반영] 설명 SKIP(2026-11-22): 첫 판 설명 음성 동안 아래 가운데 흰 반투명 SKIP.
- [반영] 말하기 JUMP(2026-11-22): 마이크 오른쪽 초록 JUMP, 누르면 블럭은 아무도 안 가짐. 첫 조용한 차례에 손 안내 + "Want to skip? Tap the jump button!"(한국어는 2026-12-02부터 "어려우면 점프 버튼을 눌러서 넘어가도 돼!").
- [반영] 무음 무한 반복 해결(2026-11-22): 한 번 다시 읽어 주고 약 20초 뒤 블럭 없이 넘어간다. 틀림 2번이면 "Good try!" 후 블럭 없음.
- [반영] 판정할 수 없으면 통과 없음(2026-11-22): whisper가 로딩 중이면 최대 8초 기다리고, 그래도 판정할 수 없으면 블럭 없이 넘어간다. 목소리만 들려서 통과하는 일은 없다.
- [반영] 블럭은 맞게 읽은 때만(2026-11-22): "Good try!"(틀린 시도 2번)는 블럭을 주지 않는다. 정답과 같은 1점이던 문제가 없어졌다.
- **[중간]** 1인 모드가 없어 혼자서는 할 수 없다.
- [반영] 레슨 1–10(2026-12-09): 콘스텔라 레슨팩(phonics-kit `tools/lessons.py`)에서 목표 단어·그림·공식 녹음·음가를 가져오고, 레슨별 대사(영어·한국어)와 단모음 레슨 대사를 넣었다. m 고정·레슨팩 로더 없음 문제가 풀렸다. 11과 이후는 3절 순서대로 다시 만들어야 한다.
- [반영] 👍 자가 확인을 없앴다(2026-11-22): JUMP로 바꿨고 블럭은 없다. 마이크가 없으면 블럭 없이 넘어간다.
- [반영] 끝면 첫 글자 모양만 보고 찾는 문제(2026-11-22): 레벨 3부터 첫 글자 표시가 줄고 레벨 5부터 사라진다. 레벨 1–2에는 큰 첫 글자가 남아 있다.
- [반영] README를 코드에 맞췄다(2026-11-22): 언어 토글, 나가기 한 번, 튜터 목소리 Ava Multilingual, 말하기 공통 규칙, 판정 순서, 단어 구성.
- [반영] m단어를 레슨팩 18개로 맞춰 모든 m단어에 레슨팩 그림·음성이 있다(2026-11-22). mitten·my·mailbox는 빠졌다.
- [반영] m 없는 단어에 레슨팩 단어 9개를 넣었다(2026-11-22). 음성도 레슨팩 녹음.
- [반영] 보상(2026-11-22): 결과 화면에 플레이어별 별 0~3(블럭 수). 읽어서 얻은 블럭이 지갑(`pj.wallet.v1`)에 쌓이고, 타이틀 ANIMALS에서 동물을 산다(코알라 5 · 펭귄 10 · 햄스터 15 · 사자 20) — 게임 전 동물 고르기에 나온다.
- [반영] 게임 레벨(2026-11-22): 고르지 않고 자동 6단계 — 탑이 10층에서 12층으로 높아지고(1단계는 m블럭 11개만, 나머지는 다른 레슨 단어), 블럭 끝 큰 첫 글자가 3단계부터 줄고 5단계에서 사라지고, 4단계부터 운 맞는 함정 단어, 6단계는 실수 2번.
- [반영] 탑은 원래 10층(30블럭) 밑으로 줄지 않는다(2026-11-23) — 1단계는 m블럭 11개, 나머지 19개는 Unit 1 다른 레슨 단어(예습).
- [반영] 한국어 목소리 SunHi HD, 부드러운 한국어 대사(블럭 → 블록), 칭찬은 중요한 순간에만, 여우 말풍선 없앰(2026-12-02).
- [반영] rug를 콘스텔라 승인 녹음으로 바꿔 모든 단어가 공식 녹음이다. 너그러운 발음 판정(2026-12-09).
- [반영] 레슨 링크 `?lesson=N`(2026-12-10) — 콘스텔라에 레슨별 콘텐츠 10개를 등록했다.
- [반영] 레슨 1의 한국어 규칙·마무리 대사(rule, allout)도 "블록"으로 다시 녹음했다(2026-12-11, SunHi HD, Whisper 되읽기 통과).
- [반영] README를 코드에 맞췄다(2026-12-11): 한국어 목소리 SunHi HD +5 %(영어는 Ava), 대사 영어·한국어 각 65줄(기본 40 + 레슨 25), 말풍선 설명 삭제(차례는 불 켜진 플레이어 카드), 한 판 = 레벨의 층수×3 중 레슨 소리 단어 11–17개(단어가 적은 레슨은 한 단어 최대 두 번, 레슨별 덱), 칭찬은 중요한 순간에만, 너그러운 판정(가까운 소리·'o' = ow), rug는 Constella 녹음(TTS 단어 없음), `?lesson=N`·`&step=K` 링크, 틀린 블럭 −1·레벨 6 실수 2번, 동물 8종·상점. 코드 주석의 말풍선·Ava 한국어·"3번 시도 후 통과" 같은 옛 설명도 고쳤다.
- [반영] 로고 아래 배지를 'LEVEL n Aa' 한 줄로(2026-12-28, 사용자: "레슨 표시하지마" → "크로크 파닉스 유지하고 매직블럭에도 레벨과 음가만"). 'LESSON n'을 뺐다. Eye Catch도 같은 날 'LEVEL n · Aa'로 맞췄다.
- [반영] 배지를 로고에서 띄웠다(2026-12-28, 사용자: "로고와 너무 붙어있는거 아닌지" → "다 맞추고"): 로고와 2–3px로 붙어 보이던 것을 PC 8px(1280×720 기준, 화면 크기에 비례)·폰 가로 6px로. Croco Phonics·Eye Catch도 같은 간격.
- **[낮음]** 인트로 영상과 동물별 에셋은 아직 없다(README).
- **[낮음]** 3D 블럭(특히 끝면)의 실제 탭 크기를 측정하지 않았다. 5세 손가락 기준으로 확인이 필요하다.
