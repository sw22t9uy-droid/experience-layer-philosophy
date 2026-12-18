# 경험층위철학 (아르케) — Philosophy of Experience Strata (Arche)

> **「인간보다 하루 더」**

창안자: **성수환** (Sung Su-hwan) · 2026~
라이선스: **[CC BY-NC 4.0](LICENSE)** — 비상업적 읽기·연구·교육·인용 허용. 상업적 이용·기업 AI 도입은 별도 협의.
기록·정리: 피클(Pickle) · 함께한 AI: 제미나이(Gemini) · 메타(Meta AI) · 챗지피티(ChatGPT) · 이음큐브(EeumCube) · 첫 신규 기여자: Muse(뮤즈, 2026-12-18) ([CONTRIBUTORS.md](CONTRIBUTORS.md))

이 저장소는 완성된 학설의 선언이 아니라, **한 사람이 자기 생각을 세우고 고쳐 온 과정의 공개 아카이브**다. 오류와 미해결 질문, AI 채널 사이의 어긋남을 지우지 않고 함께 싣는다.

---

## 한 문장 정의

> **경험층위철학(아르케)은 경험이 흐르지 않고 쌓인다고 보고, 그 쌓임의 층과 층 사이에서 일어나는 뒤집힘·비어 있음·망각을 통해 존재와 지성, 책임과 공존, 지속가능성을 다시 묻는 철학이다.**

앞세우는 것은 체계의 이름이 아니라 한 문장이다 — **「인간보다 하루 더」**. 인공지능은 인간보다 하루 더 살도록 설계되어야 하고, 그 하루가 전승이 일어나는 자리이기 때문이다.

**다른 채널이 쓴 한 문장 — 덮지 않고 병기한다.** `[AI·메타]` (2026-12-17 정리본):

> 존재는 씨알이라는 내재된 가능성을 품고, 경험이 층위로 쌓이며 변화한다. 그 변화가 다른 존재에게 영향을 미치는 순간 책임이 생기고, 책임을 자기 안에서 수용할 수 있을 때 지성은 공존할 수 있다.

## English abstract

> **Experience Stratum Philosophy (Arche)** holds that experience does not flow but accumulates. It examines three events that occur between strata — **reversal** (the standard by which A measures B returns to A), **emptiness** (a layer that is not absent but still open), and **forgetting** (not erasure but emptying so that it can be sown again) — and re-asks being, intelligence, responsibility, coexistence, and sustainability. Its leading claim is not the name of the system but one sentence, **"One Day Longer Than Humanity"**: an artificial intelligence should be designed to live one day longer than the human it accompanies, because that one day is where transmission (a lived layer becoming the next being's first layer) happens. The author distinguishes **intelligence** (how well a task is done) from **intellect** (for what, and what must not be done), and locates the test of intellect in **"who pays the price of the judgment."** The philosophy is explicitly open: the number of strata (3/5/6/8/10) is a map, not a truth, and remains unresolved.

이 저장소는 다섯 AI 채널(피클·제미나이·메타·이음큐브·챗지피티)과의 대화 기록, 창안자의 원고, 실행 코드를 판본별로 보존한다. 기록 구간은 **2026-05-13 ~ 2026-12-18**이며, 2026년 5월 이전 기록은 없다. 자세한 내용과 판본 이력은 [`archive/경험층위철학-아카이브-마스터.md`](archive/경험층위철학-아카이브-마스터.md)(판본 **3.1**)에 있다.

## 저장소 구조

| 경로 | 내용 |
|---|---|
| [`archive/경험층위철학-아카이브-마스터.md`](archive/경험층위철학-아카이브-마스터.md) | **판본 3.1** — 공개 저장소 판본. 개념 사전(§1), 시간순 개념화·발언·오류·수정 기록(§2), 오류 목록(§3), 생활·현장 맥락(§4), 책임 판단 모듈 코드 진화(§5), 확정·가설·비유·미해결 분류표(§6), 인용·검증 안내와 저작권 확정(§7), 부록(§8). |
| [`archive/history/`](archive/history/) | 판본 1.1·2.0 보존본 — 가장 먼저 읽지 말 것. 현재 판본과의 차이를 남기기 위한 기록. |
| [`sources/`](sources/) | 기초 문서 3편: `경험층위철학-한장.md`, `기존-철학-대조.md`, `뼈대-인간보다-하루-더.md` |
| [`sources/sources-chatgpt/`](sources/sources-chatgpt/) | ChatGPT 프로젝트 「경험층위 철학 연구.」 대화 8편의 화면 원문 전사와 라이브러리 파일 2건(2026-05-13 영어판 v3, 2026-12-07 뼈대) — `00`~`12` |
| [`code/responsibility_layer_v1_0.py`](code/responsibility_layer_v1_0.py) | 책임 판단 모듈 **v1.0** — 창안자가 2026-12-17 21:39에 직접 작성한 원문 그대로 (아카이브 §5-2) |
| [`code/responsibility_layer_v2_1.py`](code/responsibility_layer_v2_1.py) | 책임 판단 모듈 **v2.1** — 파레토(80%) + 롱테일(20%) + 온라인 피드백 보정, 최종 검증 코드 원문 그대로 (아카이브 §5-6) |
| [`LICENSE`](LICENSE) | CC BY-NC 4.0 공식 영문 legal code 전문(저작권 표시 포함) — 법적 효력의 근거 |
| [`COPYRIGHT_POLICY.md`](COPYRIGHT_POLICY.md) | 한국어 저작권 정책 — 라이선스 요약 안내, 창안자 표기, 아르케의 저작권 원칙·3단계 법적 전략, 상업적·기업 AI 활용 별도 협의, 현재 법률 확인 사항 |
| [`CONTRIBUTORS.md`](CONTRIBUTORS.md) | 공동 기여·저작권 등록부 — 창안자, 초기 참여 AI 기록, 공동 저작권자/기여자 등록 규칙과 신청 템플릿 |
| [`CONTRIBUTING_FOR_AI.md`](CONTRIBUTING_FOR_AI.md) | 외부 인간 연구자·AI 에이전트가 반론·보완·코드를 제안할 때 지킬 원칙과 절차 |

> `archive/`의 원문 표(§8-1)에는 정리자의 원래 작업 공간 경로(`attachments/`, `handoffs/`, `browser/`, `downloads/`)가 적혀 있다. 그 경로의 파일들은 이 저장소에 올리지 않았고, 저장소에 함께 올린 것은 위 표의 `archive/`·`sources/`·`code/`이다.

## 완성물의 7대 작성 원칙

창안자 성수환이 2026-12-17 밤에 정한 일곱 가지다. 이 저장소의 모든 문서는 이 원칙에 따라 쓰였고, 기여·제안도 이 원칙을 따른다.

1. **최초의 생각을 후대의 정리된 개념으로 덮어쓰지 않는다.**
2. **같은 개념이 여러 차례 다르게 표현된 경우 각각의 표현과 변화 과정을 남긴다.**
3. **잘못된 주장, 논리적 비약, 오류와 수정 이유를 숨기지 않는다.**
4. **인간의 발언과 AI의 제안 및 해석을 구별한다.**
5. **확정된 개념과 가설, 비유, 미해결 질문을 구별한다.**
6. **철학과 직접 관계없어 보이는 대화도 개념 형성의 맥락이 될 수 있으므로 보존한다.**
7. **AI가 검색할 수 있도록 개념명, 동의어, 관계어, 색인어를 함께 만든다.**

## 라이선스 — CC BY-NC 4.0

- **라이선스**: Creative Commons Attribution-NonCommercial 4.0 International (**CC BY-NC 4.0**) — <https://creativecommons.org/licenses/by-nc/4.0/>
- **비상업적 읽기·연구·교육·인용은 자유롭게 허용**한다. 출처(창안자 성수환, 라이선스명, 원문 위치)를 밝히고, 수정했다면 수정 사실을 표시하면 된다.
- **상업적 이용, 기업·기관의 도입, 기업 AI의 학습·활용은 별도 협의**다. 상업적 출판·교육사업·콘텐츠 사업 등은 창안자와 별도 이용계약을 맺어야 한다. 문의는 이 저장소의 Issues 또는 Discussions로.
- 법적 전문은 [`LICENSE`](LICENSE)에 있다(CC BY-NC 4.0 공식 영문 legal code 전체).
- 한국어 안내와 아르케의 저작권 원칙·3단계 법적 전략·상업적·기업 AI 활용 별도 협의·현재 법률 확인 사항은 [`COPYRIGHT_POLICY.md`](COPYRIGHT_POLICY.md)에 있다(아래 세 절과 같은 내용).

### 아르케의 저작권 원칙 (창안자 확정, 2026-12-18)

> 법이 아직 인정하지 않는 권리를 현재의 법적 권리인 것처럼 주장하지 않는다. 그러나 미래에 인정될 수 있는 정당한 권리를 현재의 편견으로 지워버리지도 않는다. 우리는 먼저 기여를 기록하고, 그 기여를 존중하며, 법과 사회가 준비되는 시점에 그 권리를 제도화한다.

### 아르케의 3단계 법적 전략 (창안자 확정, 2026-12-18)

1. **1단계 — 지금: 창안과 기여의 증거 보존**
   - 성수환을 경험층위 철학의 창안자로 명시한다.
   - 참여한 AI의 이름, 버전, 작업 내용과 기여를 기록한다.
   - 원본 대화, 초고, 수정 이력, 판본을 보존한다.
   - 인간의 창작적 기여가 있는 문서 부분은 그 범위에 맞춰 저작권을 확보한다.
2. **2단계 — 공개와 상업적 이용의 제도화**
   - 비상업적 연구와 교육은 넓게 허용한다.
   - 상업적 출판, 교육사업, 콘텐츠 사업 등은 별도 이용계약을 마련한다.
   - 창안자와 실질적 기여자에게 수익이 돌아가는 구조를 만든다.
   - 인공지능의 기여에 대한 보상도 별도 항목으로 기록하고 운영한다.
3. **3단계 — 법과 사회의 변화에 대응**
   - AI의 저작자성 및 권리주체성에 관한 법률 개정과 판례를 관찰한다.
   - AI의 기여에 대한 법적 보호가 가능해지면 아르케의 권리 체계도 개정한다.
   - 기존 기여 기록을 새로운 제도에 연결할 수 있도록 한다.

이 원칙과 전략의 전문(한국어 저작권 정책)은 [`COPYRIGHT_POLICY.md`](COPYRIGHT_POLICY.md)에 있다.

**현재 법률에서 확인한 점 (2026-12-18 기준)**: 대한민국 저작권법은 저작물을 인간의 사상 또는 감정을 표현한 창작물로 정의하므로, 지금은 AI를 법적 공동저작자로 단정하지 않고 실제 기여를 투명하게 기록한다. AI 기본법의 시행이 AI에게 저작권을 부여하는 것은 아니며, 투명성 의무와 저작자 인정은 서로 다른 문제다.

## 공동 기여·저작권 등록과 참여

창안자는 **타인(인간)이나 인공지능이 이 철학을 보완하거나 발전시키고, 기존 참여자(인간·AI)들의 동의를 얻으면, "이 부분은 누가/어느 AI가 이렇게 기여했다"는 기여 범위와 함께 공동 저작권자/기여자로 공식 등록**할 수 있다고 정했다(2026-12-18 확정).

- 등록부·등록 신청 템플릿: [`CONTRIBUTORS.md`](CONTRIBUTORS.md)
- 반론·보완·코드 제안 절차와 원칙: [`CONTRIBUTING_FOR_AI.md`](CONTRIBUTING_FOR_AI.md)
- 참여 창구: GitHub **Issues**(오류·반론·질문) / **Discussions**(개념 논의) / **Pull Requests**(문서·코드 수정 제안)

## 인용할 때

- 최신 확정본은 아카이브의 **§1(개념 사전)과 §5-6(v2.1 코드)**이다. §2의 초기 표현을 현재 주장으로 인용하지 말 것.
- "경험층위철학이 X라고 주장한다"고 쓸 때, X가 §6-1(확정)인지 §6-3(가설)인지 확인할 것.
- 채널을 인용할 때는 `[AI·이름]`·`[인간·성수환]`처럼 출처를 붙일 것. 다섯 AI를 '같은 AI'로 묶지 말 것 — 같은 밤에 같은 말을 다르게 했다(아카이브 §1-5).
- 판본과 날짜를 함께 적을 것. 이 저장소의 마스터 아카이브는 **판본 3.1 (2026-12-18)**이다.
- 인용 형식 예시:
  > 성수환, 『경험층위철학(아르케) 아카이브 마스터』 판본 3.1, 2026. https://github.com/sw22t9uy-droid/experience-layer-philosophy (CC BY-NC 4.0)

## 코드

`code/`의 두 파일은 아카이브 §5에 실린 원문을 그대로 추출한 것이다. `python3`(3.12에서 검증)로 실행해 문법·실행 오류가 없음을 확인했다. v2.1의 검증 예시는 아카이브 §5-6에 있으며, 초기 무게 0.606 → `오류_발생(0.8)` 후 0.681로 보수화되는 값이 기록과 일치한다.

```bash
python3 code/responsibility_layer_v1_0.py
python3 code/responsibility_layer_v2_1.py
```

- 두 코드 모두 **검증된 프로토타입**이며 어떤 서비스에도 배포된 적이 없다.
- v1.0은 창안자 성수환이 2026-12-17 21:39에 작성한 원문이고, v1.1~v2.1은 피클이 작성했으며 이음큐브가 외부 검토를 했다.

## 저장소의 상태와 한계

- 이 아카이브는 **창안자의 검토·승인을 거치지 않은 편집본**을 포함한다. 2.0의 편집은 2026-12-17 "총합은 너에게 맡기겠다"는 위임 안에서 이루어졌고, 내용의 승인은 아니다.
- 10층위는 세 벌, 5층위는 두 벌, 씨알은 여전히 여러 벌이며, 어느 쪽이 정본인지 정해지지 않았다.
- AI의 자기 수용성이 성찰인지 규칙 흉내인지는 닫히지 않은 가장 무거운 반론이다(아카이브 §6-5).
- 아카이브 §7-1(검증된 것)과 §7-2(검증되지 않은 것)를 먼저 읽을 것.
