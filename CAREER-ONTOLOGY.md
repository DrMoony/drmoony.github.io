# Career Ontology
## 김경문(Moony) — 커리어 전체의 온톨로지 표현

> **Version**: 1.0 | 2026-08-22
> **원천**: `kb/data/kb.json` (커리어 SSOT — 9카테고리·50항목, 산문 정본) + `[260822] Ecosystem_Ontology.md` v1.0 + wiki 사상층(`03_doctrine.md` D1~D8 · `04_credo.md` C1~C8 · `05_corpus-values.md` 코퍼스 판정)
> **위상**: 에코시스템 온톨로지의 **상위 그래프**. SOTL 에코시스템 전체가 이 그래프에서는 노드 하나(`eco:ontology`)로 접힌다.
> **동기화 규약**: kb.json이 SSOT — 본 문서는 파생물이다 (§7). 노드 ID 불변.

---

## 0. 왜 커리어 온톨로지인가

kb.json은 사례를 카테고리로 나열한다. 그러나 이 커리어의 본질은 카테고리가 아니라 **사례들을 관통하는 반복 패턴**이다. 본인 채록(C2)이 이를 직접 명시한다:

> "문제의 구조·시스템을 다 내가 재설계하고 (크건 작건) 그게 맞아떨어지는 것 … 그게 가장 큰 재미임. **Molnupiravir(정부 인프라 RWE·처방 기준 변경), Letermovir(10여 년 surveillance→급여 등재), 그리고 이번 에코시스템 — 전부 '구조 재설계가 맞아떨어지는' 같은 유형의 일. 이 판은 일회성이 아니라 세 번째 반복이다.**"

산문은 이 반복을 문장 속에 암묵적으로 담는다. 온톨로지는 그것을 꺼내서:

1. **조회 가능**하게 만든다 — "구조 재설계 패턴의 인스턴스 전부?"
2. **결손 탐지**를 가능하게 한다 — 케이스가 실증하지 않는 역량 축은 어디인가 (comp-04가 실증)
3. **사상 추적**을 가능하게 한다 — 패턴 → 독트린/크레도 → 15년 코퍼스 원문까지 한 경로로
4. **파생을 기계화**한다 — 포트폴리오 1섹션 = 뷰 1개 = 서브그래프 1개

에코시스템 온톨로지가 "판 하나"의 관계망이라면, 이 문서는 "판을 까는 사람"의 관계망이다. 두 그래프는 `case-ecosystem` 노드에서 접합한다.

---

## 1. 클래스 체계 (Class Hierarchy)

```
Thing
├── Person                   본인 (moony) — 그래프의 암묵적 주어
├── Era                      경력 시대 (era-01~04: 전공의 → 진료·응급·팬데믹 → MSD → BI)
├── Case                     주요 사례 (case-lagevrio, case-zerbaxa, case-cmv,
│                            case-ecosystem, case-plenary, case-evidence)
├── Pattern      ★심장 층    사례들을 관통하는 재사용 전략 패턴 (p1~p6, 귀납 도출)
├── Competency               역량 6축 (comp-01~06 — kb 원문 기준)
├── Value                    철학·노트 (val-system, val-deliverable, val-ax)
│                            ↳ 외부 사상층과 교차: doctrine:D1~D8 · credo:C1~C8 · corpus:essay#n
├── Tool                     AX 도구 (tools-01~09)
├── Award                    수상 (awards-01~09)
├── Education                학력·자격·선발 (edu-01~07)
├── Publication              논문·강연 (pub-01~05)
└── Ecosystem                기존 온톨로지 전체의 참조 노드 (eco:ontology, v1.0 ~70노드가 여기 접힘)
```

**네임스페이스**: 접두어 없는 ID = 이 문서 로컬(kb.json id와 1:1). `doctrine:` `credo:` `corpus:` = wiki 사상층 외부 참조. `eco:` = 에코시스템 온톨로지 v1.0 외부 참조.

## 2. 관계(Property) 정의

에코시스템 온톨로지 v1.0과 겹치는 관계는 같은 이름을 그대로 쓴다(♻ 표시).

| 관계 | 방향 | 의미 | 특성 |
|---|---|---|---|
| `hosted` | Era → Case | 그 시대가 품은 사례 | 사례는 시대의 산물 — 시대 없이 사례 없음 |
| `succeeds_to` ♻ | Era → Era | 시대 이관 | eco의 medaff→sam과 동일 어휘 (단계 승계) |
| `demonstrates` | Case/Tool → Competency | 역량의 실증 | **이 엣지가 빈 역량 축은 주장일 뿐이다** (결손 탐지용) |
| `instance_of` | Case/Tool → Pattern | 패턴의 인스턴스 | 패턴 층의 존재 근거 — 인스턴스 2개 미만이면 패턴이 아니라 일화 |
| `rooted_in` | Pattern/Value → doctrine:/credo: | 사상적 뿌리 | 패턴은 발명이 아니라 사상의 반복 발현 |
| `evidenced_by` | Value/credo:/doctrine: → corpus: | 15년 코퍼스 원문 근거 | 05_corpus-values의 수렴 판정을 엣지화 |
| `originates_in` | Pattern/Value/Tool → Era | 최초 발생 지점 | 패턴의 계보학 — 어느 시대에 처음 나타났는가 |
| `awarded_for` | Award → Case/Era/Competency | 수상의 근거 | kb meta.anchor를 엣지화 |
| `earned_in` | Education → Era | 취득 시점의 시대 | |
| `grounds` | Education → Case/Pattern | 학위·훈련이 사례를 뒷받침 | MPH ↔ 에코시스템 practicum이 대표 |
| `produces` ♻ | Era/Tool → Publication/Tool | 산출 | eco의 Evidence→산출과 동일 어휘 |
| `enabled_by` ♻ | Case → (조건) | 실행을 가능케 한 조건 | eco의 early-entry enabled_by novo-딜레마와 동일 어휘 |
| `is` | Case → Ecosystem | **동일 실체의 해상도 차이** — case-ecosystem은 eco:ontology 전체 그래프의 상위 투영 | 이 커리어 그래프 → 에코시스템 그래프의 유일한 드릴다운 진입점 |
| `mirrors` | Pattern ↔ eco:(원칙·플레이) | 커리어 패턴과 판 내부 원칙의 동형성 | 두 온톨로지가 같은 사상의 두 해상도임을 표시 |

## 3. 인스턴스 사전

### 3.1 Era (경력 시대) — kb career-01~04

| ID | 시대 | 기간 | 조직 · 역할 | 핵심 사실 (kb 원문) |
|---|---|---|---|---|
| `era-01` | 전공의, 그리고 첫 시스템 | 2014–2019 | 강북삼성병원 · 전공의→의국장·전공의 대표 | 소아 CPR 교육 프로그램으로 QI Award(2017). 병원 이사회 참여·노사 협의 주도·환자안전/의무기록 위원. 전국 20인 National Future Medical Scientist Program — MIT·MGH·LabCentral(보스턴) |
| `era-02` | 진료·응급체계·팬데믹 전략 | 2019–2022 | 화천보건의료원 · 소아과 주치의·응급실장·팬데믹 전략 담당 | "팬데믹 내내 응급실은 한 번도 문을 닫지 않았다." WHO·질병청·존스홉킨스 대시보드 관찰 → 대사질환엔 왜 없는가라는 의문 → K-Health Pulse와 JHU MPH로 이어짐 |
| `era-03` | MSD, 스페셜티 메디컬 어페어즈 | 2022–2025 | MSD Korea · Medical Advisor/Associate Director · 단독 리드(IC) | 신규 계열 항생제 경평면제 확대 첫 급여. CMV 예방요법 자체 보고서로 적응증 확대+급여. 2024 KR AI Tribe Lead — 지사 최초 구조화된 AI 작업 |
| `era-04` | 베링거인겔하임, 비만·MASH | 2025–현재 | BI Korea · Medical Lead 비만·MASH · People Manager · AI Champion | 입사 4개월 W!NN!NG Star, 생태계로 SpUR. ADA ~100시간 뒤 Plenary encore. 학회 전략을 encore 중심으로 전환, MSL 조직을 처음부터, 전사 확산 중인 Medicine AX 리드 |

### 3.2 Case (주요 사례) — kb work-01~06

| ID | 사례 | 컨텍스트 | 핵심 지표 (kb metric) |
|---|---|---|---|
| `case-lagevrio` | 영업조직 없는 런칭 — COVID-19 경구 항바이러스제. 메디컬·access·대관만으로 3방향 시장 개방 (식약처·질병청 직접, 국가 자문위·핵심 전문가, 고위험군 근거 타깃) | MSD · 2022–2023 | 시장 점유율 ~5% → ~50% (1년) |
| `case-zerbaxa` | 신규 계열 항생제 급여 — 15년 만의 신규 계열. 2019 급여 부결 → 2020 경평면제 확대 국면에 임상·공중보건 근거로 심평원 설득 → **경평면제 확대 첫 급여 사례** + 총액제한형 RSA | MSD · 2022 | Reimbursed (임상적 유용성으로) |
| `case-cmv` | 전략적 선택과 집중 — HSCT CMV 예방요법. DOT 55→80% 교정, 시나리오 시뮬레이션 후 시장성 낮은 KT 적응증을 **전략적으로 포기**해 약가 방어 → 2년 뒤 자체 보고서만으로 적응증 확대(2024)+급여 확대(2025) | MSD · 2022–2025 | DOT 55% → 80% |
| `case-ecosystem` | 크로스인더스트리 협업 — 미진단 MASH 겨냥 play-to-win 생태계, "See Obesity, Think Liver"의 한국 실행. 4개 강화 루프 systems analysis → 파트너별 지렛점 매핑(365mc 인지·KMI 스크리닝·Philips 진단). 3 MOU 전부 실동 액션 아이템, 추가 3사 선별 중. 6기능 10인 CFT 리드. JHU MPH 프랙티컴 겸함 | BI · 2025–2026 | 3 MOUs + @ |
| `case-plenary` | 과학적 동료로서 선 Plenary — The Liver Week 2026, ADA ~100시간 뒤 비후원 Plenary encore. satellite symposium 대신 encore 초록 모델화, 올해 6학회 초록 전부 확정, 일부 구두는 교육한 MSL이. **한국 PI 부재가 오히려 이 경로를 가능하게 함** | BI · 2026 | ~100 hrs (ADA→국내 Plenary) |
| `case-evidence` | 없는 근거는 직접 만든다 — impact-driven RWE 설계, 외부 용역 없이. RSV 역학 프로토콜·예측 모델링 참조 설계 직접 작성, 질병청과 RWE를 경쟁품→자사품까지 확장. MASH·IBD·혈액·HIV Phase 2/3 비즈니스 케이스, 다제내성 감시, exit management. BI에서 근거 격차 분석 + ICER 워크숍 | MSD→BI · 2024– | Self-authored |

### 3.3 Pattern ★ (귀납 도출 — 이 온톨로지의 심장)

kb 사례 6건 + 도구 9건 + 시대 4건을 정독해 귀납한 재사용 패턴 6개. 명명은 한·영 병기, 각 패턴은 인스턴스 2개 이상과 사상적 뿌리(rooted_in)를 갖는다.

| ID | 패턴 | 정의 | 인스턴스 | 뿌리 |
|---|---|---|---|---|
| `p1` | **구조 재설계** (Structural Redesign) | 문제의 구조·시스템 자체를 재설계하고 그것이 맞아떨어지게 만든다. 본인이 직접 명명한 커리어 관통 패턴 — C2 원문이 Molnupiravir·Letermovir·에코시스템을 "같은 유형의 세 번째 반복"으로 명시 | case-lagevrio · case-cmv · case-ecosystem (원형: era-01 소아 CPR 시스템 — "누가 당직이든 돌아가야 했던") | credo:C2, doctrine:D8, doctrine:D1 |
| `p2` | **없는 근거 직접 생성** (Self-Authored Evidence) | 데이터가 나오길 기다리지 않고 프로토콜·보고서·근거 체계를 외부 용역 없이 직접 짓는다. "근거를 만드는 건 절반, 중요한 건 활용" — 허가·급여·임상 포지셔닝 3축을 읽는 풀스택 설계 | case-evidence (RSV 프로토콜·질병청 RWE 확장) · case-cmv (자체 보고서만으로 적응증+급여) | credo:C8, doctrine:D2(EBM), corpus:essay#47 |
| `p3` | **명분-실리 정렬** (Cause–Interest Alignment) | 공익의 명분과 상업의 실리를 하나의 인과로 정렬해 각 행위자가 스스로 움직이게 한다. 설득이 아니라 동인의 설계 | case-zerbaxa (공중보건 논거→급여+RSA) · case-lagevrio (국가 방역 정책·전문가 지침이 곧 처방 근거) · case-ecosystem (파트너별 driven_by 설계) | doctrine:D1, doctrine:D3, credo:C5-5, corpus:essay#256 |
| `p4` | **전략적 포기** (Strategic Renunciation) | "무엇을 하지 않을 것인가"를 먼저 결정한다 — 부재가 아니라 설계된 부정. 포기가 자원 집중과 방어(약가·신뢰)를 산다 | case-cmv (KT 적응증 포기→약가 방어) · case-plenary (satellite symposium 포기→encore 모델) · case-ecosystem (eco:firewalled_from — 임상시험·유한 CL과의 의도적 단절) | doctrine:D7, credo:C8 |
| `p5` | **공백 선점** (First into the Vacuum) | 남들이 못 본 공백을 먼저 보고, 공백이라는 조건 자체를 실행 경로로 전환한다 | case-plenary (한국 PI 부재 → "PI가 있었다면 더 어려웠을 것") · case-zerbaxa (2020 경평면제 확대의 **첫** 수혜) · case-ecosystem (미진단이라는 체계 공백에 판 선점) · tools-01 (대사질환 대시보드 부재라는 의문 → 직접 구축) | doctrine:D6, credo:C4, corpus:essay#341 |
| `p6` | **워크플로우 도구화** (Workflow Tooling / AX Grafting) | 워크플로우를 해체해 정말 필요한 지점에만 AX를 이식한다 — 큰 재건축이 아니라 섬세한 수술. 기준은 "생산성을 움직였는가" | tools-01~09 (전부) · era-03 AI Tribe · era-04 Medicine AX | val-ax(notes-03), credo:C5-6, credo:C3(딸깍=솔직한 무능) |

### 3.4 Competency (역량 6축) — kb competency-01~06

`comp-01` 통합 메디컬 전략·런칭 / `comp-02` Market Access·Value / `comp-03` 근거 생성 / `comp-04` 임상시험 실행 / `comp-05` People·런칭 리더십 / `comp-06` AI·디지털 전환

### 3.5 Value (철학·노트) — kb notes-01~03, 사상층 교차

| ID | 가치 | 사상층 교차 | 코퍼스 원전 |
|---|---|---|---|
| `val-system` | "개인이 아니라 시스템을 바꾼다." — 무너졌을 때 바꿔야 할 것은 그 아래 시스템. 소아 CPR 교육 과정에서 시작 | doctrine:D8 (구조가 행동을 이긴다) | corpus:essay#309 ("의사들이 악해서가 아니라 환경에 적응한 결과") |
| `val-deliverable` | "말이 아니라 결과물로." — 실제로 나온 결과물을 보여주면 된다 | credo:C2 (증명), credo:C3 (척과 위선이 최악) | corpus:essay#92 ("철학은 주장이 아니라 증명"), corpus:formal#18 ("Show & Prove", 2022) |
| `val-ax` | "AX를 보는 관점" — 측정 가능해야 하고, 재건축이 아니라 수술. 함정은 "뭐라도 만들었다"는 도취 | credo:C3 (딸깍·근자감) | corpus:essay#10·#16 (도메인·체온·딸깍 담론) |

외부 사상층 노드(참조 전용): `doctrine:D1~D8`, `credo:C1~C8`, `corpus:essay#47 #48 #92 #256 #309 #341 #10 #16 #553`, `corpus:formal#18`. 정본은 wiki 03·04·05.

### 3.6 Tool (AX 도구) — kb tools-01~09

| ID | 도구 | 역할 (kb 원문 수치) |
|---|---|---|
| `tools-01` | K-Health Pulse | 국가 보건데이터 30여 개 파이프라인 통합, 250개 시군구 공간·인과추론 |
| `tools-02` | CT-Galaxy | 임상시험 지형·알림 |
| `tools-03` | Congress-Orbit | 학회 인텔리전스 |
| `tools-04` | Paper Pulsar | 문헌 대규모 분석 |
| `tools-05` | K-HealthMap Dashboard | 8개 질환 통합 대시보드 · 풀스택(FE/BE/DB/ETL/CI) 협업 — 공개 데모가 K-Health Pulse |
| `tools-06` | KEE / KOL Atlas | 4개 공개 데이터 → 영향력 그래프, 한국 논문 7,700여 편, 8개 치료영역 설계, 수 시간→수 분 |
| `tools-07` | PV & Reg Automation | 원시자료 디코딩 실무 배포, 단일 글로벌 의존 제거 |
| `tools-08` | Publication Summarizer | 문헌 검색·요약·초안 + human-in-the-loop 검토 게이트 |
| `tools-09` | Budget Intelligence | 유일한 수익성 축 — 숫자마다 쓰임을 붙여 "우선순위 낮은 활동 하나를 덜어내는" 판단 |

### 3.7 Award — kb awards-01~09 (anchor를 엣지로)

| ID | 상 | 연도 · 수여 | awarded_for |
|---|---|---|---|
| `awards-01` | SpUR Award | 2026 · BI | case-ecosystem |
| `awards-02` | Best Oral Presentation Award | 2025 · SICOM 2025 | case-plenary(encore 모델) |
| `awards-03` | One-Star W!NN!NG Star Award | 2025 · BI | era-04 (입사 4개월) |
| `awards-04` | AP One Team Award, Digital Project | 2024 · MSD | comp-06 (AI Tribe) |
| `awards-05` | One Team Award | 2024 · MSD Korea | case-evidence (RSV 런칭 리드) |
| `awards-06` | AP GMSA Impact Award, Regional | 2023 · MSD | case-lagevrio |
| `awards-07` | One Team Award | 2022 · MSD Korea | case-zerbaxa |
| `awards-08` | Asia-Pacific Field Medical Award | 2022 · MSD | case-lagevrio |
| `awards-09` | Quality Improvement (QI) Award | 2017.05 · 강북삼성 | era-01 (소아 CPR 프로그램) |

### 3.8 Education — kb education-01~07

`edu-01` JHU MPH 보건정책관리(+공중보건경제학) 2024–2026, 졸업논문: 첩약 급여화 비용효용분석 / `edu-02` M.D. 단국대 2008–2014 / `edu-03` 소아청소년과 전문의·소아응급 세부전문의 (PALS·KALS·NRP) / `edu-04` Azure AI Fundamentals 2024 / `edu-05` 의학유전상담 자격 교육과정 2024 / `edu-06` National Future Medical Scientist Program 전국 20인 (MIT/MGH/LabCentral) / `edu-07` 식약처 AI 소위원회 산업 패널 2025–현재

### 3.9 Publication — kb pub-01~05

`pub-01` Propranolol/Hemangioma (제1저자, Clin Pediatr Hematol-Oncol 2016) / `pub-02` Recurrent wheeze (BMJ Open 2017) / `pub-03` EBV Gastritis·Splenic Infarction (PGHN 2018) / `pub-04` Breastfeeding·Pyelonephritis (JKMS 2020) / `pub-05` "Multinational Biopharma in Korea RWE" (카카오헬스케어 RWE Summit 2026, 강연)

### 3.10 Ecosystem (하위 그래프 참조)

`eco:ontology` — See Obesity, Think Liver 에코시스템 온톨로지 v1.0 전체(클래스 15·관계 22·노드 ~70·트리플 ~90)를 접은 단일 노드. `case-ecosystem`이 이 커리어 그래프에서 그리로 내려가는 유일한 진입점이다.

---

## 4. 트리플 셋 (전량)

### 4.1 타임라인 (Era 승계·사례 소속)
```
era-01 succeeds_to era-02        | era-02 succeeds_to era-03      | era-03 succeeds_to era-04
era-03 hosted case-lagevrio      | era-03 hosted case-zerbaxa     | era-03 hosted case-cmv
era-03 hosted case-evidence [2024–, 시작]
era-04 hosted case-evidence [연속 — MSD→BI 걸침]
era-04 hosted case-ecosystem     | era-04 hosted case-plenary
```

### 4.2 역량 실증 (demonstrates — 빈 축 탐지 엣지)
```
case-lagevrio  demonstrates comp-01, comp-02
case-zerbaxa   demonstrates comp-02
case-cmv       demonstrates comp-02, comp-03
case-ecosystem demonstrates comp-01, comp-05   [6기능 10인 CFT + MSL·AI/AX 팀]
case-plenary   demonstrates comp-01, comp-05   [MSL 교육→구두 발표 위임]
case-evidence  demonstrates comp-03, comp-04   [질병청 real-world outcome study 확장]
tools-01~09    demonstrates comp-06            [9건 일괄]
※ comp-04(임상시험 실행)는 전용 케이스가 없다 — kb의 실증 결손 지점 (§6 Q7)
```

### 4.3 패턴 인스턴스 (instance_of — 심장)
```
case-lagevrio  instance_of p1   [C2 원문의 Molnupiravir]
case-cmv       instance_of p1   [C2 원문의 Letermovir]
case-ecosystem instance_of p1   [C2 원문의 "세 번째 반복"]
case-evidence  instance_of p2   | case-cmv      instance_of p2
case-zerbaxa   instance_of p3   | case-lagevrio instance_of p3   | case-ecosystem instance_of p3
case-cmv       instance_of p4   | case-plenary  instance_of p4   | case-ecosystem instance_of p4
case-plenary   instance_of p5   | case-zerbaxa  instance_of p5
case-ecosystem instance_of p5   | tools-01      instance_of p5
tools-01~09    instance_of p6   [9건 일괄]
p1 originates_in era-01   [소아 CPR — "첫 시스템"]
p5 originates_in era-02   [대시보드 부재의 의문]
p6 originates_in era-03   [AI Tribe — 지사 최초 구조화된 AI 작업]
```

### 4.4 사상 뿌리 (rooted_in — 패턴 → 독트린/크레도)
```
p1 rooted_in credo:C2        | p1 rooted_in doctrine:D8   | p1 rooted_in doctrine:D1
p2 rooted_in credo:C8        | p2 rooted_in doctrine:D2
p3 rooted_in doctrine:D1     | p3 rooted_in doctrine:D3   | p3 rooted_in credo:C5-5
p4 rooted_in doctrine:D7     | p4 rooted_in credo:C8
p5 rooted_in doctrine:D6     | p5 rooted_in credo:C4
p6 rooted_in val-ax          | p6 rooted_in credo:C5-6    | p6 rooted_in credo:C3
```

### 4.5 가치 층 (Value ↔ 사상 ↔ 코퍼스)
```
val-system      rooted_in doctrine:D8      | val-system      originates_in era-01
val-deliverable rooted_in credo:C2         | val-ax          rooted_in credo:C3
val-system      evidenced_by corpus:essay#309
val-deliverable evidenced_by corpus:essay#92, corpus:formal#18
val-ax          evidenced_by corpus:essay#10, corpus:essay#16
p2              evidenced_by corpus:essay#47   [검증 이전의 확신 불신]
p3              evidenced_by corpus:essay#256  [명분과 실리의 합치 = 이끄는 자의 역할]
p5              evidenced_by corpus:essay#341  [세상은 나보다 조금 더 느리니까]
doctrine:D3     evidenced_by corpus:essay#48   [치료제 없으면 진단도 안 이루어진다 — 인터뷰 5개월 전 원문]
doctrine:D7     evidenced_by corpus:essay#553  [직업윤리 vs 사명감 — 2019.12 전환점]
```

### 4.6 수상 (awarded_for)
```
awards-01 awarded_for case-ecosystem   | awards-02 awarded_for case-plenary
awards-03 awarded_for era-04           | awards-04 awarded_for comp-06
awards-05 awarded_for case-evidence    | awards-06 awarded_for case-lagevrio
awards-07 awarded_for case-zerbaxa     | awards-08 awarded_for case-lagevrio
awards-09 awarded_for era-01
```

### 4.7 학력·자격 (earned_in / grounds)
```
edu-02 earned_in era-01 [선행 2008–2014]  | edu-03 earned_in era-01
edu-06 earned_in era-01                   | edu-04 earned_in era-03
edu-05 earned_in era-03                   | edu-07 earned_in era-04
edu-01 earned_in era-03 → era-04 [2024–2026 걸침]
edu-01 grounds case-ecosystem   [전략 블루프린트 = MPH 프랙티컴 겸함]
edu-01 grounds case-evidence    [풀스택 RWE 감각의 원천 중 하나 — kb 원문]
edu-01 grounds p2               [doctrine:D2 — MPH = 블루프린트의 모어]
era-02 enabled_by → edu-01      [대시보드 의문이 MPH 진학으로 — kb career-02]
```

### 4.8 산출 (produces)
```
era-01 produces pub-01, pub-02, pub-03    | era-02 produces pub-04
era-04 produces pub-05 [강연]
tools-05 produces tools-01                 [공개 데모 = K-Health Pulse]
era-02 produces → tools-01 [계보: 의문 → 도구]
```

### 4.9 에코시스템 접합 (두 온톨로지의 봉합선)
```
case-ecosystem is eco:ontology            [해상도 차이의 동일 실체 — 유일한 드릴다운 진입점]
case-ecosystem enabled_by edu-01          [practicum]
p1 mirrors eco:system-4loop               [구조 재설계의 판 내부 실체 = 4루프 진단·재설계]
p3 mirrors eco:mutual-drivers             [명분-실리 정렬의 판 내부 원칙 = 상호 동인]
p4 mirrors eco:firewalled_from            [전략적 포기의 판 내부 관계어 = 설계된 부정 엣지]
p5 mirrors eco:early-entry                [공백 선점의 판 내부 플레이]
```

---

## 5. 뷰 (View = 서브그래프 = 포트폴리오 섹션 후보)

### V1. 커리어 타임라인 뷰 (Era → Case → Award)
```mermaid
graph LR
  E1["era-01<br/>강북삼성 2014–19<br/>전공의→의국장"] --> E2["era-02<br/>화천 2019–22<br/>응급·팬데믹"]
  E2 --> E3["era-03<br/>MSD 2022–25<br/>MA · IC"]
  E3 --> E4["era-04<br/>BI 2025–<br/>Medical Lead"]
  E1 -.QI Award '17.-> A9[awards-09]
  E3 --> C1[case-lagevrio<br/>~5%→~50%]
  E3 --> C2[case-zerbaxa<br/>경평면제 첫 급여]
  E3 --> C3[case-cmv<br/>DOT 55→80%]
  E3 --> C6[case-evidence<br/>Self-authored]
  E4 --> C6
  E4 --> C4[case-ecosystem<br/>3 MOUs+@]
  E4 --> C5[case-plenary<br/>~100 hrs]
  C4 ==is==> ECO(("eco:ontology<br/>~70노드 전체"))
```

### V2. 패턴-케이스 뷰 (심장 층 — C2의 "세 번째 반복"이 p1 열)
```mermaid
graph TD
  P1["p1 구조 재설계<br/>Structural Redesign"] --- L[case-lagevrio]
  P1 --- M[case-cmv]
  P1 --- E[case-ecosystem]
  P2["p2 없는 근거 직접 생성<br/>Self-Authored Evidence"] --- V[case-evidence]
  P2 --- M
  P3["p3 명분-실리 정렬<br/>Cause–Interest Alignment"] --- Z[case-zerbaxa]
  P3 --- L
  P3 --- E
  P4["p4 전략적 포기<br/>Strategic Renunciation"] --- M
  P4 --- PL[case-plenary]
  P4 --- E
  P5["p5 공백 선점<br/>First into the Vacuum"] --- PL
  P5 --- Z
  P5 --- E
  P5 --- T1[tools-01 K-Health Pulse]
  P6["p6 워크플로우 도구화<br/>AX Grafting"] --- T[tools-01~09]
  ERA1[era-01 소아 CPR] -.originates.-> P1
  ERA2[era-02 대시보드 의문] -.originates.-> P5
```

### V3. 가치-사상 교차 뷰 (kb Notes ↔ Doctrine/Credo ↔ 15년 코퍼스)
```mermaid
graph LR
  subgraph kb [kb.json Notes]
    VS[val-system<br/>시스템을 바꾼다]
    VD[val-deliverable<br/>결과물로]
    VA[val-ax<br/>수술로서의 AX]
  end
  subgraph wiki [Doctrine · Credo]
    D8[doctrine:D8 구조>행동]
    D1[doctrine:D1 동인의 설계]
    C2[credo:C2 재설계의 재미]
    C3[credo:C3 척과 위선 최악]
    C8[credo:C8 확신 없는 것 안 탄다]
  end
  subgraph corpus [코퍼스 원전]
    E309["essay#309 환경 적응"]
    E92["essay#92 주장 아닌 증명"]
    E47["essay#47 검증 이전의 확신"]
    E256["essay#256 명분·실리 합치"]
  end
  VS --> D8 --> E309
  VD --> C2 --> E92
  VA --> C3
  C8 --> E47
  D1 --> E256
  C2 -.인스턴스 명시.-> P1CASES[p1: lagevrio·cmv·ecosystem]
```

---

## 6. 온톨로지가 답하는 질문 (쿼리 예시)

| 질문 | 답 (그래프 순회) |
|---|---|
| Q1. 구조 재설계 패턴의 인스턴스 전부? | `instance_of(X, p1)` → case-lagevrio, case-cmv, case-ecosystem (+원형 era-01 CPR) — C2 채록과 정확히 일치 |
| Q2. D7과 연결된 케이스는? | `rooted_in(p4, doctrine:D7)` → p4의 인스턴스 case-cmv(KT 포기), case-plenary(satellite 포기), case-ecosystem(firewall) |
| Q3. SpUR Award의 근거 사슬? | awards-01 →`awarded_for`→ case-ecosystem →`instance_of`→ p1·p3·p4·p5 →`rooted_in`→ C2·D1·D3·D6·D7 — 상 하나가 사상 다섯에 닿는다 |
| Q4. 에코시스템 온톨로지로 내려가는 문? | `is(case-ecosystem, eco:ontology)` — 유일한 진입점. 거기서부터는 eco v1.0의 ~90트리플 |
| Q5. 한 케이스가 가장 많은 패턴을 실증하는 곳? | case-ecosystem: p1+p3+p4+p5 (4개) — "커리어 패턴의 총화"라는 해석이 그래프로 검증됨 |
| Q6. 코퍼스 원문까지 내려가는 가장 긴 경로? | case-cmv → p1 → credo:C2 → corpus:essay#92("증명") / case-ecosystem → p3 → doctrine:D3 → corpus:essay#48(2026.2.5 — 인터뷰보다 5개월 앞선 원문) |
| Q7. 실증 결손 축은? | `demonstrates(X, comp-04)` = case-evidence 1건(간접) — 임상시험 실행은 kb에 전용 케이스가 없다. kb 증보 후보 |
| Q8. 시대를 관통해 살아남은 가장 오래된 엣지? | p1 originates_in era-01(2014–) → case-ecosystem(2026) — 12년에 걸친 동일 패턴의 3회 반복 |

---

## 7. 동기화 규약

1. **kb.json이 SSOT다.** 이 문서는 파생물 — 사실·수치·문안이 충돌하면 언제나 kb.json이 이긴다.
2. **노드 ID 불변.** kb id(work-01 등)와 이 문서의 별칭(case-lagevrio 등)의 대응은 부록 YAML `aliases`에 고정. 라벨만 개정 가능.
3. **kb 항목 추가/개정 시**: 새 Case는 반드시 ①`hosted` ②`demonstrates` ③`instance_of` 3종 엣지를 부여해 편입. 어떤 패턴에도 들어가지 않으면 새 패턴 후보로 §3.3에 제안(인스턴스 2개 규칙 적용).
4. **사상층(wiki 03·04·05) 버전업 시**: `rooted_in`·`evidenced_by` 엣지만 재검토. 패턴 정의 자체는 kb 사례에서 귀납된 것이므로 사상층 변경만으로 바꾸지 않는다.
5. **에코시스템 온톨로지 버전업 시**: `eco:` 참조와 `mirrors` 4건만 점검. 두 그래프는 `case-ecosystem` 한 점에서만 접합하므로 그 외 전파는 없다.
6. **파생물(포트폴리오 섹션·덱·그래프 시각화)은 뷰(V1~V3) 단위로 추출.**

---

## 부록. 기계가독 블록 (YAML — 에코시스템 온톨로지 부록과 동일 스키마)

```yaml
meta: {version: 1.0, source: "kb.json (SSOT) + Ecosystem_Ontology v1.0 + wiki 03/04/05", date: 2026-08-22}
aliases:  # kb.json id ↔ 본 문서 노드 ID
  case-lagevrio: work-01
  case-zerbaxa: work-02
  case-cmv: work-03
  case-ecosystem: work-04
  case-plenary: work-05
  case-evidence: work-06
  era-01: career-01
  era-02: career-02
  era-03: career-03
  era-04: career-04
nodes:
  person: [moony]
  eras: [era-01, era-02, era-03, era-04]
  cases: [case-lagevrio, case-zerbaxa, case-cmv, case-ecosystem, case-plenary, case-evidence]
  patterns: [p1-structural-redesign, p2-self-authored-evidence, p3-cause-interest-alignment,
             p4-strategic-renunciation, p5-first-into-vacuum, p6-ax-grafting]
  competencies: [comp-01, comp-02, comp-03, comp-04, comp-05, comp-06]
  values: [val-system, val-deliverable, val-ax]
  tools: [tools-01, tools-02, tools-03, tools-04, tools-05, tools-06, tools-07, tools-08, tools-09]
  awards: [awards-01, awards-02, awards-03, awards-04, awards-05, awards-06, awards-07, awards-08, awards-09]
  education: [edu-01, edu-02, edu-03, edu-04, edu-05, edu-06, edu-07]
  publications: [pub-01, pub-02, pub-03, pub-04, pub-05]
  ecosystem: [eco:ontology]
  external: # 참조 전용 — 정본은 wiki
    doctrine: [D1, D2, D3, D4, D5, D6, D7, D8]
    credo: [C1, C2, C3, C4, C5-1, C5-4, C5-5, C5-6, C6, C7, C8]
    corpus: ["essay#10", "essay#16", "essay#47", "essay#48", "essay#92", "essay#256",
             "essay#309", "essay#341", "essay#553", "formal#18"]
edges:
  # timeline
  - [era-01, succeeds_to, era-02]
  - [era-02, succeeds_to, era-03]
  - [era-03, succeeds_to, era-04]
  - [era-03, hosted, case-lagevrio]
  - [era-03, hosted, case-zerbaxa]
  - [era-03, hosted, case-cmv]
  - [era-03, hosted, case-evidence, {from: 2024}]
  - [era-04, hosted, case-evidence, {continued: true}]
  - [era-04, hosted, case-ecosystem]
  - [era-04, hosted, case-plenary]
  # demonstrates
  - [case-lagevrio, demonstrates, "comp-01|comp-02"]
  - [case-zerbaxa, demonstrates, comp-02]
  - [case-cmv, demonstrates, "comp-02|comp-03"]
  - [case-ecosystem, demonstrates, "comp-01|comp-05"]
  - [case-plenary, demonstrates, "comp-01|comp-05"]
  - [case-evidence, demonstrates, "comp-03|comp-04"]
  - [tools-all, demonstrates, comp-06, {count: 9}]
  # instance_of (pattern core)
  - [case-lagevrio, instance_of, "p1|p3"]
  - [case-zerbaxa, instance_of, "p3|p5"]
  - [case-cmv, instance_of, "p1|p2|p4"]
  - [case-ecosystem, instance_of, "p1|p3|p4|p5"]
  - [case-plenary, instance_of, "p4|p5"]
  - [case-evidence, instance_of, p2]
  - [tools-01, instance_of, "p5|p6"]
  - [tools-all, instance_of, p6, {count: 9}]
  - [p1, originates_in, era-01]
  - [p5, originates_in, era-02]
  - [p6, originates_in, era-03]
  # rooted_in / evidenced_by
  - [p1, rooted_in, "credo:C2|doctrine:D8|doctrine:D1"]
  - [p2, rooted_in, "credo:C8|doctrine:D2"]
  - [p3, rooted_in, "doctrine:D1|doctrine:D3|credo:C5-5"]
  - [p4, rooted_in, "doctrine:D7|credo:C8"]
  - [p5, rooted_in, "doctrine:D6|credo:C4"]
  - [p6, rooted_in, "val-ax|credo:C5-6|credo:C3"]
  - [val-system, rooted_in, "doctrine:D8"]
  - [val-system, originates_in, era-01]
  - [val-deliverable, rooted_in, "credo:C2"]
  - [val-ax, rooted_in, "credo:C3"]
  - [val-system, evidenced_by, "corpus:essay#309"]
  - [val-deliverable, evidenced_by, "corpus:essay#92|corpus:formal#18"]
  - [val-ax, evidenced_by, "corpus:essay#10|corpus:essay#16"]
  - [p2, evidenced_by, "corpus:essay#47"]
  - [p3, evidenced_by, "corpus:essay#256"]
  - [p5, evidenced_by, "corpus:essay#341"]
  - ["doctrine:D3", evidenced_by, "corpus:essay#48"]
  - ["doctrine:D7", evidenced_by, "corpus:essay#553"]
  # awards
  - [awards-01, awarded_for, case-ecosystem]
  - [awards-02, awarded_for, case-plenary]
  - [awards-03, awarded_for, era-04]
  - [awards-04, awarded_for, comp-06]
  - [awards-05, awarded_for, case-evidence]
  - [awards-06, awarded_for, case-lagevrio]
  - [awards-07, awarded_for, case-zerbaxa]
  - [awards-08, awarded_for, case-lagevrio]
  - [awards-09, awarded_for, era-01]
  # education
  - [edu-02, earned_in, era-01, {precedes: true}]
  - [edu-03, earned_in, era-01]
  - [edu-06, earned_in, era-01]
  - [edu-04, earned_in, era-03]
  - [edu-05, earned_in, era-03]
  - [edu-01, earned_in, "era-03|era-04", {span: "2024-2026"}]
  - [edu-07, earned_in, era-04]
  - [edu-01, grounds, "case-ecosystem|case-evidence|p2"]
  # productions
  - [era-01, produces, "pub-01|pub-02|pub-03"]
  - [era-02, produces, pub-04]
  - [era-04, produces, pub-05]
  - [era-02, produces, tools-01, {mode: "의문→도구 계보"}]
  - [tools-05, produces, tools-01, {mode: "public demo"}]
  # ecosystem junction
  - [case-ecosystem, is, "eco:ontology"]
  - [case-ecosystem, enabled_by, edu-01, {as: practicum}]
  - [p1, mirrors, "eco:system-4loop"]
  - [p3, mirrors, "eco:mutual-drivers"]
  - [p4, mirrors, "eco:firewalled_from"]
  - [p5, mirrors, "eco:early-entry"]
```
