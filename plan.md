# deBridge Learning Site — Implementation Plan

작성일: 2026-04-05
콘텐츠 소스: Phase 1 (`Transfer Mechanism`, `EVV`), Phase 2 (`Protocol comparison`, `differences between Across & deBridge`), Phase 3 (`phase3_implementation_guide.md`, `Phase 3 초안.md`)

---

## 1. Requirements Summary

deBridge 프로토콜의 학습 과정을 Phase 1/2/3 세 페이지로 나누어 제공하는 인터랙티브 웹 프론트엔드를 구축한다.

- **대상**: 블록체인 기초 지식만 있는 builder
- **콘텐츠 범위**: Phase 1~2의 deBridge 관련 내용 + Phase 3 DMP/DLN 심화
- **핵심 기능**: 각 Phase별 flow를 애니메이션 다이어그램으로 시각화
- **디자인 톤**: White 기반 클린 UI, 기술 다이어그램 중심
- **기술 스택**: Single HTML file (Vanilla JS + CSS animations, 외부 의존성 없음)
- **배포**: 로컬 파일 열기 또는 간단한 정적 호스팅

---

## 2. Acceptance Criteria

1. [ ] 3개 페이지(Phase 1, 2, 3)가 탭 또는 라우팅으로 구분됨
2. [ ] Phase 1: 3가지 Transfer Mechanism(Lock&Mint, Burn&Mint, Intent-based) + EVV 검증 방식이 애니메이션 다이어그램으로 표현됨
3. [ ] Phase 2: deBridge DLN vs Across 비교 flow가 나란히 애니메이션으로 표현됨. Wormhole/CCTP는 간략 비교 카드로 포함
4. [ ] Phase 3: DMP claim flow(7단계) + DLN createOrder→fulfillOrder→claimUnlock 전체 흐름이 step-by-step 애니메이션으로 표현됨
5. [ ] 모든 애니메이션은 "재생/일시정지/단계별 이동" 컨트롤 존재
6. [ ] 각 단계 클릭 시 해당 단계의 설명 패널이 나타남
7. [ ] White 톤 배경 + 최소한의 컬러 액센트(deBridge 브랜드 컬러 #7B3FE4 보라)
8. [ ] 모바일 반응형 (768px 브레이크포인트)
9. [ ] 단일 HTML 파일로 동작 (외부 CDN/라이브러리 없이)
10. [ ] 한국어 콘텐츠

---

## 3. 페이지별 콘텐츠 설계

### Page 1: Bridge Fundamentals (Phase 1)

**목적**: "브릿지가 왜 필요하고, 자산은 어떻게 이동하며, 누가 검증하는가"

#### Section 1-1: 왜 브릿지가 필요한가
- 멀티체인 환경의 문제: "체인 A의 돈을 체인 B에서 쓸 수 없다"
- 브릿지의 역할 한 줄 설명

#### Section 1-2: Transfer Mechanism 애니메이션 (3개)

**Animation 1 — Lock & Mint**
```
[User] → deposit → [Source Escrow 🔒] → event → [Validator] → proof → [Dest Bridge] → mint → [Wrapped Token] → User
```
- 단계: INIT → LOCKED → PROVED → MINTED
- 핵심 포인트: "원본은 잠기고, 복사본(wrapped)이 발행됨"
- 리스크 하이라이트: escrow에 TVL 집중 (honeypot)
- 소스: `Transfer Mechanism (xayu).md` 섹션 3

**Animation 2 — Burn & Mint**
```
[User] → burn → [Source Token 🔥] → attestation → [Attestor] → relay → [Dest Minter] → mint native → User
```
- 단계: INIT → BURNED → ATTESTED → MINTED
- 핵심 포인트: "소각 후 재발행, TVL 없음"
- CCTP를 예시로 간략 언급
- 소스: `Transfer Mechanism (xayu).md` 섹션 4

**Animation 3 — Intent-based** (deBridge DLN 예시로)
```
[Maker] → createOrder → [DlnSource 🔒] → event → [Solver] → fulfillOrder → [Dest] → User 수령
  ↓ (나중에)
[Validators] → sign → [Keeper] → claim → [DlnSource] → unlock → Solver 회수
```
- 단계: OPEN → FILLED → SETTLABLE → SETTLED
- 핵심 포인트: "사용자는 결과만 선언, 제3자가 먼저 실행, 나중에 정산"
- 소스: `Transfer Mechanism (xayu).md` 섹션 5

#### Section 1-3: 검증 방식 — External Validator Verification
- Generic EVV 모델 애니메이션 (소스: `EVV.md` 섹션 3)
- 검증 체크리스트 시각화: validator membership, threshold, replay protection, finality
- deBridge의 검증 방식 preview (11 validators, 8/11 threshold, Arweave 저장)
- 소스: `EVV.md` 섹션 4~5

#### Section 1-4: 비교 매트릭스 카드
- 3가지 Transfer Mechanism × 검증 방식 인터랙티브 표
- deBridge 셀 하이라이트: "⑤ Intent + ④ Message Passing + ❶ 외부 밸리데이터"

---

### Page 2: Protocol Deep Comparison (Phase 2)

**목적**: "deBridge DLN이 왜 이 조합을 택했는가" — 다른 프로토콜과의 flow 비교

#### Section 2-1: Flow 비교 — 4개 프로토콜 카드

각 프로토콜을 카드 형태로 배치. 클릭하면 해당 flow 애니메이션이 펼쳐짐.

**Card A — Wormhole WTT** (Lock & Mint 대표)
- Flow: lock → Guardian VAA → submit → verify → mint wrapped
- 핵심: "Guardian 19명 중 13명 서명 = VAA"
- 소스: `Protocol comparison.md` 섹션 4.2

**Card B — Circle CCTP** (Burn & Mint 대표)
- Flow: burn USDC → Circle attestation → relay → mint native USDC
- 핵심: "단일 발행사 attestation, USDC 전용"
- 소스: `Protocol comparison.md` 섹션 5

**Card C — Across** (Intent + Optimistic 대표)
- Flow: depositV3 → escrow → relayer fillV3Relay → Dataworker bundle → challenge → repay
- 핵심: "먼저 지급, 나중에 정산 (optimistic)"
- 소스: `Protocol comparison.md` 섹션 6

**Card D — deBridge DLN** (Intent + Validator 대표)
- Flow: createOrder → lock → solver fulfillOrder → DMP message → validator sign → claim unlock
- 핵심: "먼저 체결, validator 서명으로 회수 (deterministic)"
- 소스: `Protocol comparison.md` 섹션 7

#### Section 2-2: Side-by-Side — Across vs deBridge DLN

두 프로토콜의 flow를 **좌우 분할 화면**에서 동시 애니메이션으로 비교:

```
왼쪽 (Across)                    오른쪽 (deBridge DLN)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
User → SpokePool escrow         Maker → DlnSource lock
  ↓                               ↓
Relayer fills (own $)           Solver fulfills (own $)
  ↓                               ↓
User receives                   User receives
  ↓                               ↓
Dataworker bundle               DMP validator signatures
  ↓                               ↓
Challenge period (optimistic)   Threshold verification (deterministic)
  ↓                               ↓
Relayer repaid                  Solver unlocks source
```

- 동기화된 타이밍으로 "같은 시점에 각 프로토콜이 뭘 하는지" 비교
- 차이점 하이라이트: 정산 방식(optimistic vs validator-backed)
- 소스: `differences between Across & deBridge.md`, `Protocol comparison.md` 섹션 8

#### Section 2-3: 비교 요약 테이블
- 인터랙티브 테이블: 항목 호버 시 설명 팝오버
- 항목: 실행 방식, 소스 자산 처리, 정산 검증, 유동성 구조, 핵심 리스크
- 소스: `Protocol comparison.md` 섹션 8 테이블

---

### Page 3: deBridge Deep Dive (Phase 3)

**목적**: "DMP와 DLN이 코드와 인프라에서 실제로 어떻게 연결되는가"

#### Section 3-1: deBridge 아키텍처 개요
- 3-layer 다이어그램 (인터랙티브, 클릭하면 확장):
  - DMP (Message Passing + Validator)
  - DLN (Intent-based Order Execution)
  - Infra (debridge-node, RPC, Arweave)
- 소스: `phase3_final_plan.md` 섹션 3 개념 맵

#### Section 3-2: DLN 주문 실행 Flow — Step-by-Step 애니메이션

**메인 애니메이션: 7단계 전체 flow**

각 단계가 순차적으로 활성화되며, 현재 단계의 설명 패널이 오른쪽에 표시됨:

```
Step 1: Maker가 주문서 작성 (createOrder)
  → DlnSource 컨트랙트에 자금 잠금
  → [코드: DlnSource.sol → createOrder()]

Step 2: 주문서 공개 (CreatedOrder 이벤트)
  → 블록체인에 이벤트 emit
  → [코드: CreatedOrder event]

Step 3: Solver가 체결 (fulfillOrder)
  → 자기 유동성으로 목적지에서 Maker에게 전달
  → [코드: DlnDestination.sol → fulfillOrder()]

Step 4: 크로스체인 메시지 생성
  → DlnDestination → DeBridgeGate
  → Submission ID 발급

Step 5: Validator 11명 서명
  → finality 확인 후 Submission ID에 서명
  → Arweave에 서명 저장

Step 6: Keeper가 서명 수집
  → Arweave에서 8개 이상 서명 수집
  → DeBridgeGate.claim() 호출

Step 7: Solver 자금 회수 (claimUnlock)
  → 서명 검증 통과 → DlnSource unlock
  → Solver에게 원래 잠긴 자금 해제
```

- 소스: `phase3_implementation_guide.md` 섹션 2, `phase3_implementation_plan.md` 섹션 6

#### Section 3-3: DMP Claim Flow 상세

별도 서브 애니메이션으로 Step 4~7을 더 깊게 분해:

```
DlnDestination → DeBridgeGate.send()
  → Submission ID = hash(srcChain, txHash, logIndex, nonce)
  → 11 Validators: debridge-node가 각 체인 full node에서 이벤트 감지
  → finality 대기 (체인별 다름)
  → 각 validator가 Submission ID에 서명
  → Arweave에 서명 publish
  → Keeper/누구나: Arweave에서 서명 수집
  → DeBridgeGate.claim(params, signatures)
  → SignatureVerifier: 8/11 threshold 검증
  → 통과 시 메시지 실행 (unlock)
```

- 각 컴포넌트(DeBridgeGate, SignatureVerifier, Arweave) 클릭 시 역할 설명
- 소스: `EVV.md` 섹션 8.2, `phase3_implementation_plan.md` 섹션 6

#### Section 3-4: GitHub Repo Map (인터랙티브 트리)
- 클릭 가능한 repo 트리 다이어그램
- 각 repo/파일 클릭 시 역할 설명 + 연관 flow step 하이라이트
- 소스: `phase3_implementation_plan.md` 섹션 3

#### Section 3-5: 핵심 등장인물 카드
- Maker, Solver, Validator, Keeper, DeBridgeGate 5개 카드
- 각 카드에 역할, 비유, flow에서의 위치 표시
- 소스: `phase3_implementation_guide.md` 섹션 0

#### Section 3-6: 할 수 있는 것 / 없는 것
- IN scope / OUT of scope 인터랙티브 구분
- 소스: `phase3_implementation_plan.md` 섹션 11

---

## 4. 기술 구현 계획

### 4.1 파일 구조

```
/Users/hyeokx/debridge-learning/
└── index.html          ← 단일 파일 (HTML + CSS + JS 임베디드)
```

단일 HTML 파일로 구현. 외부 의존성 없음.

### 4.2 기술 스택

| 항목 | 선택 | 이유 |
|------|------|------|
| 렌더링 | Vanilla JS + CSS | 외부 의존성 제거, 단일 파일 유지 |
| 애니메이션 | CSS @keyframes + JS requestAnimationFrame | 부드러운 flow 애니메이션 |
| 다이어그램 | SVG inline | 벡터 기반, 애니메이션 가능, 해상도 독립적 |
| 라우팅 | Hash-based (#phase1, #phase2, #phase3) | SPA 느낌, 서버 불필요 |
| 반응형 | CSS media queries | 768px 브레이크포인트 |

### 4.3 디자인 시스템

```
Colors:
  --bg:           #FFFFFF
  --bg-secondary: #F8F9FA
  --text:         #1A1A2E
  --text-muted:   #6B7280
  --accent:       #7B3FE4  (deBridge purple)
  --accent-light: #EDE5FB
  --success:      #10B981
  --warning:      #F59E0B
  --border:       #E5E7EB

  Flow node colors:
    --node-user:      #3B82F6 (blue)
    --node-contract:  #7B3FE4 (purple)
    --node-validator: #10B981 (green)
    --node-offchain:  #F59E0B (amber)

Typography:
  --font-main: system-ui, -apple-system, sans-serif
  --font-mono: 'SF Mono', 'Fira Code', monospace

Spacing: 4px base unit (4, 8, 12, 16, 24, 32, 48, 64)
Border-radius: 8px (cards), 12px (containers), 50% (avatars)
Shadow: 0 1px 3px rgba(0,0,0,0.1) (cards), 0 4px 12px rgba(0,0,0,0.08) (elevated)
```

### 4.4 애니메이션 시스템

각 flow 다이어그램은 다음 컴포넌트로 구성:

```javascript
class FlowAnimation {
  nodes: FlowNode[]        // SVG 노드 (사각형/원)
  edges: FlowEdge[]        // 노드 간 연결선
  packets: FlowPacket[]    // 이동하는 데이터 패킷 (원형, 선을 따라 이동)
  steps: FlowStep[]        // 각 단계 정의 (활성 노드, 활성 엣지, 설명 텍스트)
  currentStep: number
  isPlaying: boolean

  play()                   // 자동 재생
  pause()                  // 일시정지
  nextStep()               // 다음 단계
  prevStep()               // 이전 단계
  goToStep(n)              // 특정 단계로 이동
}
```

**패킷 애니메이션**: 데이터/자산/서명이 노드 간 이동할 때 작은 원(dot)이 edge를 따라 이동하는 효과.

**노드 활성화**: 현재 단계의 노드가 하이라이트(border-color → accent, scale 1.05), 비활성 노드는 opacity 0.4.

**단계 전환**: 300ms ease-in-out 트랜지션.

### 4.5 컨트롤 UI

```
┌─────────────────────────────────────────────┐
│  ◀ Prev  │  ▶ Play/Pause  │  Next ▶  │ 3/7 │
└─────────────────────────────────────────────┘
│ ○───○───●───○───○───○───○                   │  ← step indicator dots
└─────────────────────────────────────────────┘
```

---

## 5. Implementation Steps

### Step 1: 프로젝트 셋업 + 기본 구조 (30min)
- `/Users/hyeokx/debridge-learning/index.html` 생성
- HTML 기본 구조: nav(Phase 탭) + main(콘텐츠 영역) + footer
- CSS 변수 + 디자인 시스템 정의
- Hash-based 라우팅 구현

### Step 2: 애니메이션 엔진 구현 (1h)
- `FlowAnimation` 클래스 구현
- SVG 노드/엣지 렌더링
- 패킷 이동 애니메이션 (CSS animation along path)
- 컨트롤 UI (play/pause/prev/next)
- 단계별 설명 패널

### Step 3: Phase 1 페이지 — Transfer Mechanisms (1.5h)
- Section 1-1: 인트로 텍스트
- Section 1-2: 3개 Transfer Mechanism 애니메이션
  - Lock & Mint (6 steps)
  - Burn & Mint (5 steps)
  - Intent-based / deBridge DLN (7 steps)
- Section 1-3: EVV 검증 방식 애니메이션
- Section 1-4: 비교 매트릭스 인터랙티브 테이블

### Step 4: Phase 2 페이지 — Protocol Comparison (1.5h)
- Section 2-1: 4개 프로토콜 카드 + 각각의 flow 애니메이션
- Section 2-2: Across vs deBridge side-by-side 동기화 애니메이션
- Section 2-3: 비교 요약 인터랙티브 테이블

### Step 5: Phase 3 페이지 — deBridge Deep Dive (2h)
- Section 3-1: 3-layer 아키텍처 다이어그램
- Section 3-2: DLN 7단계 메인 애니메이션 (가장 정교한 flow)
- Section 3-3: DMP claim flow 서브 애니메이션
- Section 3-4: Repo map 인터랙티브 트리
- Section 3-5: 등장인물 카드
- Section 3-6: scope 구분 섹션

### Step 6: 반응형 + 폴리싱 (30min)
- 모바일 레이아웃 (768px 이하)
- SVG 다이어그램 뷰포트 조정
- 트랜지션 부드럽게 조정
- 접근성 (키보드 네비게이션, aria-labels)

---

## 6. Risks and Mitigations

| 리스크 | 영향 | 확률 | 완화 |
|--------|------|------|------|
| 단일 HTML이 너무 커짐 (>500KB) | 로딩 느림 | 중 | SVG 최적화, CSS 압축. 필요시 lazy rendering |
| SVG 애니메이션 모바일 성능 | 버벅임 | 중 | `will-change` 힌트, reduce-motion 미디어쿼리 대응, 노드 수 제한 |
| Phase 3 flow가 너무 복잡 | 이해 어려움 | 낮 | 7단계를 "사용자 관점(1~3)" + "정산 관점(4~7)"으로 2파트 분리 |
| 콘텐츠 한국어 길이로 레이아웃 깨짐 | UI 이슈 | 낮 | 설명 패널에 max-height + scroll, 텍스트 길이 테스트 |

---

## 7. 추가 페이지: 코드 실습 + 개념 설명 + 트랜잭션 실습

### Page 4: 개념 심화 설명 (#concepts)

DLN, DMP, Solver 및 모든 구성요소에 대한 상세 설명 페이지.

#### Section 4-1: DLN (deBridge Liquidity Network) 상세
- 0-TVL 아키텍처란 무엇인가
- 기존 LP 기반 브릿지와의 차이 (honeypot 제거)
- maker-solver 주문 매칭 구조
- Native-to-Native 전송이 가능한 이유
- DlnSource.sol / DlnDestination.sol / DlnBase.sol 역할 설명

#### Section 4-2: DMP (deBridge Messaging Protocol) 상세
- 크로스체인 메시지 전달 계층의 역할
- Submission ID 생성 방식: hash(srcChain, txHash, logIndex, nonce)
- DeBridgeGate.sol의 send() / claim() 함수 설명
- SignatureVerifier.sol의 threshold 검증 로직
- Arweave 저장소의 역할과 이유

#### Section 4-3: Solver 상세
- Solver란 무엇인가 (대리 체결자)
- Order Processing Pipeline: 주문 수신 → 필터링 → 수익성 판단 → 체결
- 필요한 인프라: WebSocket feed, 멀티체인 RPC, 프라이빗 키 3종
- dln-taker 참조 구현 분석 (archived지만 학습용 최적)
- minProfitabilityBps, batchUnlockSize 등 설정값 의미

#### Section 4-4: 기타 구성요소 설명
- **Keeper**: 서명 수집 & claim 제출자. 누구나 될 수 있음 (permissionless)
- **Validator (11명)**: debridge-node 운영, 각 체인 full node 필요, 거버넌스 선출
- **DeBridgeGate**: 크로스체인 메시지 게이트웨이 컨트랙트
- **SignatureVerifier**: 8/11 threshold 서명 검증
- **OraclesManager**: validator set 관리
- **CallProxy**: 목적지 체인 외부 호출 실행
- **Arweave**: 탈중앙 영구 저장소 (서명 publish)

### Page 5: 코드 실습 가이드 (#code-lab)

GitHub repo의 실제 코드를 분석하며 학습하는 페이지.

#### Section 5-1: 환경 설정
- Node.js, Hardhat 설치 가이드
- `debridge-cross-chain-dapp-example` clone & npm install

#### Section 5-2: 로컬 크로스체인 dApp 실습 (MVE-2)
- Hardhat node 실행 → deBridge emulator 실행 → 컨트랙트 배포 → 메시지 전송
- CrossChainCounter.sol / CrossChainIncrementor.sol 코드 분석
- 각 명령어가 하는 일 설명 (deploy-counter, send-increment, read-increment)
- 실행 결과 이벤트/로그 해석 가이드

#### Section 5-3: 핵심 컨트랙트 코드 워크스루
- DlnSource.sol → createOrder() 함수 시그니처 + 파라미터 설명
- DlnDestination.sol → fulfillOrder() 함수 분석
- DeBridgeGate.sol → send() / claim() 핵심 로직
- SignatureVerifier.sol → threshold 검증 코드 설명

#### Section 5-4: SDK 실습 (desdk)
- desdk로 Message 생성/추적/claim 상태 확인
- validator-signatures-sdk로 Arweave 서명 조회
- 예제 TypeScript 코드 제공

#### Section 5-5: dln-taker (Solver 참조 구현) 분석
- executor.ts 메인 루프 설명
- processor.ts 주문 처리 파이프라인
- orderFeeds/ WebSocket 주문 수신
- sample.config.ts 설정 파라미터 해석

### Page 6: 트랜잭션 실습 (#tx-lab)

실제 트랜잭션을 보내 bridge를 체험하는 페이지.

#### Section 6-1: 테스트넷 설정
- MetaMask 테스트넷 추가 (Sepolia, Arbitrum Sepolia)
- Faucet에서 테스트넷 토큰 받기
- deBridge 테스트넷 활성 여부 확인 방법

#### Section 6-2: DLN API로 주문 생성
- api-integrator-example repo 활용 (2026-03-26 최신)
- DLN API endpoint 설명
- createOrder 요청 구성 → 응답 해석 → 트랜잭션 서명

#### Section 6-3: deExplorer로 트랜잭션 추적
- app.debridge.com/orders에서 주문 상태 확인
- Submission ID로 메시지 추적
- validator 서명 진행 상황 관찰
- claim 완료 확인

#### Section 6-4: 메인넷 관찰 실습 (MVE-1)
- deExplorer에서 최근 완료된 실제 거래 찾기
- validator-signatures-sdk로 서명 데이터 조회
- claim 트랜잭션 calldata 디코딩

---

## 8. Verification Steps

1. [ ] `index.html`을 브라우저에서 직접 열어 3개 페이지 모두 접근 가능한지 확인
2. [ ] 각 페이지의 모든 애니메이션이 play/pause/step 컨트롤로 동작하는지 확인
3. [ ] Phase 1: Lock&Mint, Burn&Mint, Intent-based 3개 flow + EVV flow 총 4개 애니메이션 동작
4. [ ] Phase 2: 4개 프로토콜 카드 flow + side-by-side 비교 동작
5. [ ] Phase 3: DLN 7단계 + DMP claim sub-flow 동작
6. [ ] 768px 이하에서 레이아웃 깨지지 않는지 확인
7. [ ] 콘텐츠가 원본 문서(Phase 1~3 .md 파일)와 일치하는지 스팟 체크 (최소 5개 팩트)
8. [ ] 외부 네트워크 요청 없이 동작하는지 확인 (오프라인 테스트)
