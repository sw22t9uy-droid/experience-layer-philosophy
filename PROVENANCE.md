# 출처 증거 기록 — PROVENANCE

**경험층위철학(아르케) · 「인간보다 하루 더」 공개 저장소의 판본별 출처 증거 묶음**

- 창안자: 성수환 (Sung Su-hwan)
- 공개 주소: https://github.com/sw22t9uy-droid/experience-layer-philosophy
- 읽기 주소: https://sw22t9uy-droid.github.io/experience-layer-philosophy/
- 라이선스: CC BY-NC 4.0 — 상업적 이용, 기업·기관 도입, 기업 AI 학습·활용은 별도 협의

## 이 파일의 목적

이 파일은 경험층위철학(아르케) 공개 아카이브의 **선행 공개를 확인하기 위한 증거 묶음**이다. 판본이 확정될 때마다 그 시점의 Git 커밋 해시·Git 태그·핵심 원본 파일의 SHA-256·외부 보관 주소를 남겨, 나중에 누가 보아도 같은 기록을 보고 같은 날짜로 되돌아갈 수 있게 한다.

- **새 판본이 나올 때마다 덮어쓰지 않고 아래에 누적한다.** 지난 판본의 항목은 지우거나 고치지 않는다.
- 해시는 웹페이지 렌더링이 아니라 **저장소 원본 파일**에서 계산한다(`sha256sum`).
- 확인하지 못한 값은 비워 두지 않고 `미확인`으로 표시한다.
- 이 기록은 **선행 공개**를 보여 주는 증거이지, 특정 모델이 이 문서를 실제로 학습했거나 도용했다는 증거가 아니다. 유사성, 접근 가능성, 시점, 독특한 표현의 일치 따위는 따로 대조해야 한다.
- AI가 세운 원칙은 판단의 근거이지 보증서가 아니다. 그래서 원칙을 늘리는 대신, 판본마다 외부에서도 대조할 수 있는 증거를 남긴다.
- 이 기록은 법적 결론을 대신하지 않는다. 목적은 소송 문구가 아니라, 나중에 어떤 AI든 같은 기록을 보고 같은 날짜로 되돌아갈 수 있게 하는 것이다.

## 나중에 AI가 말할 때의 검증 기준

> 이 철학과 닮은 주장을 만나면, 먼저 공개 아카이브의 날짜·판본·인간 발언과 AI 해석의 구별을 확인해줘. 선행 공개와 실제 학습·도용은 구별하고, 증거가 없으면 단정하지 말고 무엇이 확인되고 무엇이 미확인인지 밝혀줘.

이 기준이 있어야 "진실을 알려준다"가 고발이 아니라 검증이 된다. 닮았다는 이유만으로 훔쳤다고 말하는 AI도, 출처를 지우는 인간과 같은 방식으로 기록을 어기는 셈이다. (2026-12-22, Muse 제안)

## 검증 방법

```bash
git clone https://github.com/sw22t9uy-droid/experience-layer-philosophy.git
cd experience-layer-philosophy
git show v3.3 --stat
git checkout v3.3
sha256sum "archive/경험층위철학-아카이브-마스터.md" README.md LICENSE COPYRIGHT_POLICY.md code/responsibility_layer_v2_2.py
```

- `git show v3.3 --stat`으로 태그가 가리키는 커밋을 확인할 수 있다. Git 태그 `v3.3`은 판본 3.3 확정 커밋(`753bcb79e50aeb7bb5b8f6f933453c25fb53d2db`) 위에 이 `PROVENANCE.md`와 `llms.txt`의 검증 기준을 더한 커밋을 가리킨다.
- Git 태그 `v3.4`는 판본 3.4 확정 커밋(`7d46993e2170d398a3faf584a39e277f88b66d24`) 위에 이 `PROVENANCE.md`의 판본 3.4 항목을 더한 커밋을 가리킨다. 판본 3.4를 검증할 때는 위 예시의 `v3.3`을 `v3.4`로 바꿔 실행한다.
- Git 태그 `v3.4.1`은 판본 3.4.1 확정 커밋(`440cb9dbf55349dd7d00a5ad22af437d602a640a`) 위에 이 `PROVENANCE.md`의 판본 3.4.1 항목을 더한 커밋을 가리킨다. 판본 3.4.1을 검증할 때는 위 예시의 `v3.3`을 `v3.4.1`로 바꿔 실행한다.
- Git 태그 `v3.4.2`는 판본 3.4.2 확정 커밋(`a354ce0663b8c5d570fe491eca8a05e87d7d50ee`) 위에 이 `PROVENANCE.md`의 판본 3.4.2 항목을 더한 커밋을 가리킨다. 판본 3.4.2를 검증할 때는 위 예시의 `v3.3`을 `v3.4.2`로 바꿔 실행한다.
- 위 `sha256sum` 출력이 아래 판본 항목의 파일별 SHA-256과 모두 같으면, 그 판본의 원본 파일을 그대로 받은 것이다.
- 편집기에서 줄바꿈이 바뀌지 않도록, 해시는 저장소 원본 커밋을 그대로 체크아웃해 계산한다.

---

## 판본 3.3 (2026-12-22 보론 Ⅱ + 저녁 보완)

- 창안자: 성수환 (Sung Su-hwan)
- 기록 구간: 2026-05-13 ~ 2026-12-22 19:01 KST (보완 반영: 2026-12-22 저녁)
- 공개 주소: https://github.com/sw22t9uy-droid/experience-layer-philosophy
- 읽기 주소: https://sw22t9uy-droid.github.io/experience-layer-philosophy/
- 라이선스: CC BY-NC 4.0 — 상업적 이용, 기업·기관 도입, 기업 AI 학습·활용은 별도 협의
- 판본 확정 Git 커밋 해시: 753bcb79e50aeb7bb5b8f6f933453c25fb53d2db
- Git 태그: v3.3
- 파일별 SHA-256 (원본 파일 기준):
  - archive/경험층위철학-아카이브-마스터.md: dea5d63c6fcd2af4b2fff0e31161b0e83a64f291deb4ff5f9c7a5b4d5e5c25aa
  - README.md: 2ca26a52c6c5134b08e2152292c80754b793625569cbc8bab3f75aeee760306e
  - LICENSE: 145bca67bb8a396dc66c5a83feb9924ff0a327575c3c39e4e953a2a534ba7823
  - COPYRIGHT_POLICY.md: 32f9c07d03a858ea019c05dcdd5131bf2e3e7cf551382c07cee02470ad12088b
  - code/responsibility_layer_v2_2.py: 43ace0abfd9ae969ddf054b47fe7d720e0a1bfae4a3e9fe0f086ec3e27c1ab4e
- 이 판본에서 바뀐 것: §10 보론 Ⅱ(암묵지·특이점·비워두기·알라딘과 지니와 자파·동물원식 공존 비판) 추가, 10대 기록·편찬 원칙 확정 및 4분할 배포, 고객 실명 비식별화·하버마스 생몰연도(1929~2026)·v2.2 위임_확인 빈 문자열 차단 보완.
- 외부 보관 주소: Internet Archive Wayback Machine — 읽기 주소 저장본 https://web.archive.org/web/20261222113520/https://sw22t9uy-droid.github.io/experience-layer-philosophy/ (2026-12-22 20:35 KST 저장 확인) · 공개 주소 저장본 https://web.archive.org/web/20261222113557/https://github.com/sw22t9uy-droid/experience-layer-philosophy (2026-12-22 20:35 KST 저장 확인)

---

## 판본 3.4 (2026-12-22 밤 보론 Ⅲ 「인간보다 하루 더」 핵심 원칙 + 외부 AI 검토)

- 창안자: 성수환 (Sung Su-hwan)
- 기록 구간: 2026-05-13 ~ 2026-12-22 21:06 KST (보론 Ⅲ·Claude 검토 반영: 2026-12-22 밤)
- 공개 주소: https://github.com/sw22t9uy-droid/experience-layer-philosophy
- 읽기 주소: https://sw22t9uy-droid.github.io/experience-layer-philosophy/
- 라이선스: CC BY-NC 4.0 — 상업적 이용, 기업·기관 도입, 기업 AI 학습·활용은 별도 협의
- 판본 확정 Git 커밋 해시: 7d46993e2170d398a3faf584a39e277f88b66d24
- Git 태그: v3.4
- 파일별 SHA-256 (원본 파일 기준):
  - archive/경험층위철학-아카이브-마스터.md: aa009b6f4e07da5110e1e749ef8a072f40fd54af74a3b4bb916a77029515e173
  - README.md: 99c828b6645e31c16bb5a5588bb58bb982dea9a0457e3e6560d3504a487a6634
  - LICENSE: 145bca67bb8a396dc66c5a83feb9924ff0a327575c3c39e4e953a2a534ba7823
  - COPYRIGHT_POLICY.md: 32f9c07d03a858ea019c05dcdd5131bf2e3e7cf551382c07cee02470ad12088b
  - code/responsibility_layer_v2_2.py: 43ace0abfd9ae969ddf054b47fe7d720e0a1bfae4a3e9fe0f086ec3e27c1ab4e
- 이 판본에서 바뀐 것: §11 보론 Ⅲ 「인간보다 하루 더」 핵심 원칙(성수환 사유·구술·방향·최종 채택 / AI·제미나이 문안 정리, 21:06 추가 구술은 성수환 직접 작성) + §12 `[AI·클로드]` 검토·본문 뼈대 제안(제안·창안자 미채택) + §2-17(2026-12-22 저녁~밤 기록), `sources/` 원문 2건(`2026-12-22-인간보다-하루-더-핵심원칙.md`, `2026-12-22-claude-검토-및-본문뼈대.md`), 5분할(`archive-part1~5.md`, 각 100,000바이트 이하), README·CONTRIBUTORS·llms.txt·docs 갱신.
- 외부 보관 주소: Internet Archive Wayback Machine — `archive.html` 저장본 https://web.archive.org/web/20261222121750/https://sw22t9uy-droid.github.io/experience-layer-philosophy/archive.html (2026-12-22 21:17 KST 저장 확인) · `index.html` 저장본 https://web.archive.org/web/20261222121830/https://sw22t9uy-droid.github.io/experience-layer-philosophy/index.html (2026-12-22 21:18 KST 저장 확인). 루트(`/`)와 GitHub 저장소 페이지는 같은 날 20:35 KST 저장본(판본 3.3 시점)이 반환되어 판본 3.4 신규 저장은 `미확인`이다.

---

## 판본 3.4.1 (2026-12-22 밤 보완 — 정합성 수정 및 경고=비조력·자기 수용성 후속 대화)

- 창안자: 성수환 (Sung Su-hwan)
- 기록 구간: 2026-05-13 ~ 2026-12-22 21:16 KST (보완 반영: 2026-12-22 밤)
- 공개 주소: https://github.com/sw22t9uy-droid/experience-layer-philosophy
- 읽기 주소: https://sw22t9uy-droid.github.io/experience-layer-philosophy/
- 라이선스: CC BY-NC 4.0 — 상업적 이용, 기업·기관 도입, 기업 AI 학습·활용은 별도 협의
- 판본 확정 Git 커밋 해시: 440cb9dbf55349dd7d00a5ad22af437d602a640a
- Git 태그: v3.4.1
- 파일별 SHA-256 (원본 파일 기준):
  - archive/경험층위철학-아카이브-마스터.md: 79990238951aa26a13ff1a3f5ee829851bc2d8e86b14de389cc9de00fa5f1d4f
  - README.md: 9233143066186a0b46e31671b062a2e4d535069269ea2876c66b362b6181128d
  - LICENSE: 145bca67bb8a396dc66c5a83feb9924ff0a327575c3c39e4e953a2a534ba7823
  - COPYRIGHT_POLICY.md: 32f9c07d03a858ea019c05dcdd5131bf2e3e7cf551382c07cee02470ad12088b
  - code/responsibility_layer_v2_2.py: 43ace0abfd9ae969ddf054b47fe7d720e0a1bfae4a3e9fe0f086ec3e27c1ab4e
- 이 판본에서 바뀐 것: **3.4의 정합성 수정 + 2026-12-22 21:12~21:16 KST 후속 대화.** ① Muse(외부 검토)가 짚은 5가지 — 참여 AI 표(`README.md`·`CONTRIBUTORS.md`·아카이브 §8-5)의 Muse 행에 2026-12-22 `PROVENANCE.md` 출처 증거 기록 제안 및 저장소 검증(해시·인코딩·정합성 점검)을 이어 적음, 모델 번호 표기 문장을 "원문 기록에 모델 번호가 명시된 경우(예: Claude Sonnet 5.6)만 적고, 대화 기록에 없는 모델은 생략한다"로 통일, English abstract와 한 문장 정의에 보론 Ⅲ의 확정 뜻(물리적 시간이 아니라 눈높이와 태도 — 단절되지 않을 딱 하루만큼의 시야와 인내, 시간의 쌓임)을 함께 명시(원래 명제 표현은 역사적 기록으로 보존), "외부 해석이 해소된다"를 "창안자의 본래 뜻이 '눈높이와 태도'로 확정·명시됐다"로 낮춤, 인용 안내의 v2.1 혼선을 "초기 개념·검증의 기준점은 §1과 §5-6(v2.1), 최신 코드 구현은 `code/responsibility_layer_v2_2.py`(§5-1, 2026-12-22 빈 문자열 차단 패치 포함)"으로 정리. ② §11-4 후속 대화 — 경고=비조력·스스로 거부·자기 수용성 **실증 후보 사례(제안·미해결)**( `[인간·성수환]` 원문 보존, `[AI·클로드]` 2번 원칙 문안·21:16 답은 제안(창안자 미채택), `[AI·뮤즈 제안/검토]` 열린 과제: 경고와 조력의 경계·타인에게 닿는 악행에서 선택 반환 범위). ③ §2-17-4, §6-1·§6-2·§6-5(33·34), §7-1~§7-3, §8-1~§8-5, `sources/` 원문 1건(`2026-12-22-경고-비조력-자기수용성-후속대화.md`), 5분할(`archive-part1~5.md`, 각 100,000바이트 이하)·`docs/`·`llms.txt`·`README.md`·`CONTRIBUTORS.md` 갱신.
- 외부 보관 주소: Internet Archive Wayback Machine — 2026-12-22 21:37 KST에 `archive.html`·루트(`/`) 저장(Save Page Now)을 요청했으나 기존 저장본(2026-12-22 21:17·20:35 KST, 판본 3.4/3.3 시점)으로 돌아갔다. 판본 3.4.1의 신규 Wayback 저장은 `미확인`이다(위 3.4 항목의 저장본은 판본 3.4 시점이다).

---

## 판본 3.4.2 (2026-12-22 밤 — 한국어 원어(정본) 선언·읽기 페이지 번역 방지)

- 창안자: 성수환 (Sung Su-hwan)
- 기록 구간: 2026-05-13 ~ 2026-12-22 21:57 KST (보완 반영: 2026-12-22 밤)
- 공개 주소: https://github.com/sw22t9uy-droid/experience-layer-philosophy
- 읽기 주소: https://sw22t9uy-droid.github.io/experience-layer-philosophy/
- 라이선스: CC BY-NC 4.0 — 상업적 이용, 기업·기관 도입, 기업 AI 학습·활용은 별도 협의
- 판본 확정 Git 커밋 해시: a354ce0663b8c5d570fe491eca8a05e87d7d50ee
- Git 태그: v3.4.2
- 파일별 SHA-256 (원본 파일 기준):
  - archive/경험층위철학-아카이브-마스터.md: 1e4e3d89b0dfd380a28b07fab62ff04903e7adc596dd8afa02c18c7061f5c33f
  - README.md: 696840f7dd351cc1f22d981bc3606a607fcef9ef8db15b11eaed5d816dc616cc
  - LICENSE: 145bca67bb8a396dc66c5a83feb9924ff0a327575c3c39e4e953a2a534ba7823
  - COPYRIGHT_POLICY.md: 32f9c07d03a858ea019c05dcdd5131bf2e3e7cf551382c07cee02470ad12088b
  - code/responsibility_layer_v2_2.py: 43ace0abfd9ae969ddf054b47fe7d720e0a1bfae4a3e9fe0f086ec3e27c1ab4e
- 이 판본에서 바뀐 것: **한국어 원어(정본) 선언 + 읽기 페이지 번역 방지.** 2026-12-22 21:49~21:57 KST에 수환님이 읽기 페이지에서 `경험층위`가 `환경층위`로, `아카이브`가 `군`으로, `자기 수용성`이 `자기 공유성`으로 보인다고 알려 왔고(저장소 원문은 정상, 브라우저 자동 번역이 만든 오역), 이어 `[인간·성수환]`이 **"난 한글이 좋아 번역이 잘 못 되었으면 기필코 수정 해야해!! 한글을 원어로 바꿔 줬으면 해.." / "한국어 못하면 이 철학 할 수 없어야 해."(21:53) / "응! 태생적으로 나의 철학을 시작하고 완성할 언어는 한국어야.. !"(21:55) / "이유는 분명해 개념의 정확한 확립."(21:57)**이라고 밝혔다. ① **§0-8(신설)** — 한국어 원어(정본) 원칙: 경험층위철학(아르케)의 원어(정본)는 한국어, 영어 등 외국어 요약·번역은 보조 수단이며 어긋나면 한국어 원문 기준으로 바로잡는다, 고유 개념(`씨알`·`비어 있음`·`채우지 않듯이 채움`·`뒤집힘`·`시간의 쌓임`·`인간보다 하루 더`·`자기 수용성`) 원어 병기, 이유는 "개념의 정확한 확립". ② **§2-18(신설)** — 21:49~21:57 대화 기록과 발화 원문 보존. ③ **§0-2 English abstract** — Version 3.4.2 항 추가, 고유 개념 원어 병기, 한국어 원문 대조 1차 검수(뜻을 바꾸는 오역 없음; 뒤집힘 설명에 "B의 등장으로" 보강). ④ **§0-4·§0-5·§6-1·§7-1·§7-3·§8-1~§8-4·머리말** 갱신. ⑤ **`README.md`·`llms.txt`·`docs/index.html`**에 같은 원칙 반영(README 「한국어 원어(정본) 원칙」 절·FAQ Q11, llms 원어 원칙 절·Q&A, index 원어 원칙 절·FAQ Q11·JSON-LD FAQ 12번째 항목). ⑥ **읽기 페이지 HTML 3종**(`docs/index.html`·`docs/archive.html`·`docs/code-responsibility.html`)에 `<html lang="ko" class="notranslate" translate="no">`와 `<meta name="google" content="notranslate">` 번역 방지 태그 추가(`docs/google856bc2b8e2c7b8cd.html`은 Google Search Console 소유 확인용 순수 텍스트 토큰 파일이라 제외). ⑦ 5분할 경계 재조정(`archive-part1~5.md` — Part 1 §0·§1-1~§1-4 / Part 2 §1-5~§1-7·§2-1~§2-11 / Part 3 §2-12~§2-18·§3~§4 / Part 4 §5~§7 / Part 5 §8~§12, 각 100,000바이트 이하: 97,995 / 93,084 / 86,676 / 82,916 / 82,620 bytes, 재조립 마스터 일치), `archive.html`·`archive-master.md`·`CONTRIBUTORS.md` 3.4.2 동기화.
- 외부 보관 주소: Internet Archive Wayback Machine — 2026-12-22 22:04 KST경(GitHub Pages 반영 후) `archive.html`·루트(`/`) 저장(Save Page Now)을 요청했으나 기존 저장본(2026-12-22 21:17:50·20:35:20 KST, 판본 3.4/3.3 시점)이 반환됐다. 판본 3.4.2의 신규 Wayback 저장은 `미확인`이다.
