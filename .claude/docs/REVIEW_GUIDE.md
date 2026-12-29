# go-wemix 코드 리뷰 상세 가이드

> 이 문서는 스킬·커맨드 프롬프트에서 분리된 상세 참조 자료입니다.
> 필요 시 `Read .claude/docs/REVIEW_GUIDE.md`로 로드합니다.

## Wemix 고유 코드 맵

geth 원본에 없는 Wemix 전용 코드.

### 핵심 패키지 (Wemix 전용)

| 패키지 | 역할 | 주요 파일 |
|--------|------|-----------|
| `wemix/` | wemixAdmin: 거버넌스 조회, etcd 토큰, 보상 분배 | `admin.go` (45KB), `etcdutil.go` (26KB), `sync.go` (14KB), `miner_limit.go`, `spinlock.go`, `state_caller.go` |
| `wemix/api/` | WemixMinerStatus 이벤트 API | `api.go` |
| `wemix/bind/` | abigen 산출 거버넌스 Go 바인딩 (수동 편집 금지) | `gen_*_abi.go`, `const.go`, `structs.go` |
| `wemix/metclient/` | 트랜잭션 헬퍼 | `tx_params.go`, `util.go` |
| `wemix/miner/` | 표준 miner ↔ wemix 정책의 함수 변수 IoC 경계 | `miner.go` |
| `wemix/rewards/` | `ethash.Finalize` ↔ wemix 보상 계산의 함수 변수 IoC 경계 | `rewards.go` |
| `cmd/gwemix/` | Wemix 메인 클라이언트 | `main.go`, `wemixcmd.go`, `governancedeploy.go`, ... 12개 |
| `cmd/logrot/` | 로그 로테이션 진입점 (본체는 외부 모듈 `github.com/charlanxcc/logrot`) | `main.go` (1개) |
| `wemix/governance-contract/` | Solidity 거버넌스 컨트랙트 (빌드 비참여, 런타임 ABI는 `wemix/bind/`에 임베드) | `Registry.sol`, `GovImp.sol`, `StakingImp.sol`, `storage/EnvStorageImp.sol`, `storage/BallotStorageImp.sol`, `NCPExitImp.sol`, `mock/GovImp*.sol`, ... |

### 기존 패키지 내 Wemix 고유 파일

| 파일 | 역할 |
|------|------|
| `core/wemix_genesis.go` | Wemix Mainnet/Testnet 제네시스 JSON (alloc + chainConfig) |
| `core/types/feedelegate_dynamic_fee_tx.go` | Fee Delegation tx (TxType `0x16`) |
| `eth/protocols/eth/wemix_handlers.go` | Wemix 전용 eth 프로토콜 메시지 핸들러 |
| `params/wemix_config.go` | Wemix 부트노드 + `WemixGenesisFile` 전역 |
| `params/config.go` *(부분)* | `Pangyo/Applepie/Brioche/Croissant/Dalgona/ProvisionalWBFT` 하드포크, `BriocheConfig` |
| `core/vm/jump_table.go` *(부분)* | `newCroissantInstructionSet` — london 표 + PUSH0 + EIP-3860 (merge 표가 아니다) |
| `wemix/offline_admin.go` | 노드 없이 도는 `gwemix import`용 admin. `BlockChain`에서 답하는 in-process RPC |
| `wemix/state_caller.go` | 고정된 블록 상태에서 거버넌스를 읽는 `blockStateCaller`. Dalgona부터 보상 파라미터 조회에 쓴다 |
| `ethdb/rocksdb/*.go` | RocksDB 백엔드 (Linux 빌드만). cgo 수명 주의, 테스트는 CI 밖 (`CLAUDE_DEV_GUIDE.md` §2) |

## 질문 유형별 탐색 가이드

### 유형 1: 특정 함수/타입 질문

1. `Grep`으로 함수/타입 정의 위치를 찾는다 (`func.*<name>\b` 또는 `type <Name>\b`)
2. `Read`로 해당 함수/타입의 코드를 읽는다
3. 함수 시그니처, 주석, 핵심 로직을 분석하여 답한다

### 유형 2: 호출 관계 / 흐름 질문

1. `Grep`으로 함수명이 호출되는 위치를 검색한다
2. 호출자 함수의 코드를 `Read`로 확인한다
3. 필요 시 호출자의 호출자도 추적한다 (최대 3홉)
4. 흐름을 순서대로 정리하여 답한다

### 유형 3: 영향도 / 삭제 안전성 질문

1. `Grep`으로 해당 심볼의 모든 참조를 찾는다
2. 참조가 있는 패키지 목록을 정리한다
3. 각 참조의 맥락(호출, 타입 사용, import)을 분류한다
4. 영향 범위와 위험도를 판정하여 답한다

### 유형 4: 합의 / 마이닝 토큰 질문

Wemix 합의는 **Clique 변형 PoA + etcd 마이닝 토큰**이다.

```
miner.Start()
   │
   ├─ clique: 라운드 로빈 서명자 선출 → 자기 차례인지 검증
   │
   └─ miner/worker.go: commitWork()
        │    → !w.isRunning()이면 토큰을 잡지 않고 반환 (v0.10.15)
        │
        ├─ wemixminer.AcquireMiningTokenFunc → wemix/sync.go: acquireMiningToken()
        │
        ├─ wemix/etcdutil.go: acquireTokenSync(ctx, height, parentHash, ttl)
        │    → CAS로 토큰 획득 (다른 노드가 이미 잡았거나 work가 parent와 다르면 실패)
        │    → 획득 직후 defer AbandonMiningToken: 블록 없이 끝나면 토큰 반환
        │
        ├─ coinbase = w.etherbase()  (w.mu 잠금 아래에서 한 번 읽음)
        │
        ├─ tx 패킹: commitTransactions / commitTransactionsSimple
        │    → txFitsSize로 블록 크기 상한(EIP-7934) 직전에 멈춤
        │    → 헤더 Time은 timeIt이 parent.Time() 이상으로 정함
        │
        ├─ 블록 빌드 파라미터 조회
        │    wemix/admin.go: getBlockBuildParameters(height)
        │      → EnvStorageImp.{GetBlockCreationTime, GetGasLimitAndBaseFee, GetMaxBaseFee, ...}
        │
        ├─ 블록 시그니처
        │    wemix/admin.go: signBlock(height, hash)
        │
        └─ 보상 분배 (ethash.Finalize → wemix/rewards: CalculateRewards)
             wemix/admin.go: calculateRewards(chain, header, db, addBalance)
              → 파라미터 조회: Dalgona 전은 eth_call, Dalgona부터는 부모 상태 (블록 번호로 선택)
             wemix/admin.go: distributeRewards(height, rp, blockReward, fees)
              → 4-way 분배: BlockProducer / StakingReward / Ecosystem / Maintenance
              → Brioche 이후 BriocheConfig.GetBriocheBlockReward 사용
```

주요 파일:
- `wemix/admin.go` — wemixAdmin 본체. `distributeRewards`, `signBlock`, `getBlockBuildParameters`, `getWemixNodes`, `NodeNameForPeerID`
- `wemix/sync.go` — `loadMiningToken`, `abandonMiningToken`, `findConsensusBlock`, `syncCheck` (workKey 재설정 + 다중 가드)
- `wemix/etcdutil.go` — etcd embedded 운영, 토큰 acquire/release, `etcdResetWork` (토큰 보유 확인 CAS)
- `wemix/miner_limit.go` — `electNextMiner`, 마이너 상태 수집, `getCoinbaseEnodeCache`(노드 수 0이면 캐시하지 않음)
- `wemix/spinlock.go` — 토큰 임계 영역 보호
- `miner/worker.go` — `commitWork`(토큰 획득 게이트·반환, PoA work의 `discard`), `etherbase()`, `timeIt`(타임스탬프 하한), `txFitsSize`(블록 크기 상한)
- `core/block_validator.go` — `ValidateBody`가 8 MiB 초과 블록을 `ErrBlockOversized`로 거부
- `wemix/miner/miner.go` — 표준 miner ↔ wemix 함수 변수 IoC (`NodeNameForPeerIDFunc` 등)
- `consensus/ethash/consensus.go` — `verifyHeader`(SPoA 타임스탬프 하한, 등록 노드 서명, ProvisionalWBFT 이후 거부), `accumulateRewards`(보상 훅 호출)
- `consensus/clique/clique.go` — PoA 합의 본체 (Wemix는 위에 admin 레이어)

**합의 입력 신뢰 경계** — `StatusEx` 페이로드는 `miningPeers` → `findConsensusBlock` → `wemixWorkKey`로 흘러가는 **합의 입력**이다. 이 경로를 건드리는 변경은 `.claude/docs/CLAUDE_DEV_GUIDE.md` §15의 불변식 3종을 먼저 확인하고, `wemix/sync_regression_test.go`를 반드시 실행할 것:

1. `NodeName`은 `wemixminer.NodeNameForPeerID(peer.ID())` 거버넌스 조회 결과로만 결정 (페이로드 값 신뢰 금지)
2. RLP에서 생략된 `*big.Int`(`LatestBlockHeight`, `LatestBlockTd`, `RttMs`)의 nil 가드는 **핸들러 경계**에서
3. `wemixWorkKey` 기록 전 도달성 / 해시·높이 정합 / 높이 역행 3중 검증 + `etcdResetWork` CAS
4. `getMiners`는 검증자 하나의 응답을 한 번만 센다. 받은 status는 `rttFromFeed`가 `Clone()`한 뒤 `RttMs`를 쓴다 (`wemix/admin_test.go`, `wemix/getminers_rtt_race_test.go`)
5. admin이 아직 없으면 `verifyBlockSig`는 `false`, `calculateRewards`는 `ErrNotInitialized`다. `Info`, `update`, `addPeer`도 로드 전이면 일찍 반환한다 (`wemix/offline_admin_test.go`, `wemix/admin_test.go`)

피어 요청의 자원 상한도 같은 경계에 있다. 헤더 0개 요청에는 빈 응답, `ReadHeaderRange`의 freezer 버퍼는 `maxHeaderRangeBytes`(8 MiB), 받은 ping의 pong은 `pingLoop` 하나가 보낸다 (`CLAUDE_DEV_GUIDE.md` §15).

같은 원칙이 tx 전파에도 있다. `TransactionsEx`의 `From`은 피어 입력이므로 `TxExs2Txs`가 버리고, sender는 서명에서 복구한다 (`eth/protocols/eth/wemix_txex_sender_test.go`).

**블록 생성 경로 불변식** (v0.10.15) — `miner/worker.go`나 `core/block_validator.go`를 건드리면 `miner/worker_test.go`, `core/block_validator_test.go`를 실행할 것:

1. 멈춘 워커(`!isRunning()`)는 `AcquireMiningToken`을 부르지 않는다. 잡은 토큰을 반환할 경로가 없어 Till 만료까지 체인이 멈춘다
2. 블록 크기 상한 8 MiB(EIP-7934)는 수신(`ValidateBody`)과 생성(`txFitsSize`, 여유분 1,000,000 바이트) 양쪽에 있다. 하드포크 게이트가 없다
3. `timeIt`의 타임스탬프 하한은 `parent.Time()`이다. Dalgona부터는 `verifyHeader`도 부모보다 이른 블록을 거부한다. 두 규칙은 `TestTimeItNotOlderThanParentFromDalgona`가 묶어 확인한다
4. 토큰을 잡은 뒤 블록 없이 빠져나가면 `defer`된 `AbandonMiningToken`이 토큰을 돌려준다. 회귀 테스트는 `miner/worker_wemix_mining_abandon_test.go`
5. coinbase는 `w.etherbase()`로 잠금 아래에서 읽는다. `-race`로 `TestCommitWorkCoinbaseRace`를 돌릴 것
6. PoA `commitWork`는 `defer work.discard()`로 프리페처를 멈춘다. work가 `w.current`에 남지 않아서 다른 곳에서 멈춰 주지 않는다 (`TestCommitWorkPrefetcherCleanup`)
7. `commitWork`는 `IsProvisionalWBFT(height)`이면 채굴하지 않는다. `commitEx`는 `env.till`이 nil(PoW uncle 경로)이면 기다리지 않는다

**EVM / Croissant** — `core/vm/`, `core/state_transition.go`, `core/tx_pool.go`, `light/txpool.go`, `core/state/statedb.go`를 건드리면 Croissant 테스트(`go test -run 'Croissant|EIP3855|EIP3860|EIP3651|MaxInitCode|PrepareAccessList' ./params/ ./core/ ./core/state/ ./core/vm/...`)를 돌릴 것:

1. `newCroissantInstructionSet`은 london 표 위에 만든다. merge 표의 `PREVRANDAO`(0x44)는 PoA에서 nil 역참조로 노드를 죽인다
2. 새 EVM 동작은 `Rules.IsCroissant`(블록 번호 게이트)로 가른다. go-wemix 포크는 모두 블록 번호 기준이다. go-ethereum의 timestamp 포크(`IsShanghai` 등)는 go-wemix에 없다
3. initcode 상한은 `core.CheckInitCodeSize` 한 곳에서 state transition, txpool, light txpool이 같이 쓴다

**Dalgona / 보상 조회** — `consensus/ethash/consensus.go`, `wemix/admin.go`의 `calculateRewards*`, `wemix/state_caller.go`, `wemix/rewards/`를 건드리면 `CLAUDE_DEV_GUIDE.md` §9를 읽고 `go test -run 'Dalgona|SPoA|FakeChainReader|BlockStateCaller|CalculateRewards|ParentState' ./params/ ./consensus/ethash/ ./core/ ./miner/ ./wemix/`를 돌릴 것:

1. 조회 경로는 처리 중인 블록 번호(`IsDalgona(header.Number)`)로 고른다. legacy 경로는 과거 블록을 다시 실행할 때 필요하므로 지우지 않는다
2. 부모 헤더 없음과 상태 읽기 실패(`ErrStateRead`)는 에러로 전파한다. `ErrNotInitialized`는 수수료만 지급하는 정상 경로로 이어진다
3. 보상 훅에는 `state.Database`를 넘긴다. 블록 자신의 `StateDB`를 넘기면 그 블록의 트랜잭션이 보상 파라미터에 영향을 준다
4. SPoA 타임스탬프 하한은 포크 게이트 안에만 있어야 하고, 같은 시각은 허용해야 한다

### 유형 5: 거버넌스 컨트랙트 질문

```
wemix/bind/ 구조:
  const.go                       — 도메인/컨트랙트 이름 상수
  structs.go                     — 공통 구조체, GetGovContractsByOwner(읽기·쓰기), GetGovCallersByOwner(읽기 전용)
  gen_registry_abi.go            — Registry 바인딩
  gen_gov_abi.go                 — Gov / GovImp 바인딩
  gen_staking_abi.go             — Staking / StakingImp 바인딩
  gen_ballotStorage_abi.go       — BallotStorage 바인딩
  gen_envStorage_abi.go          — EnvStorage / EnvStorageImp 바인딩
  gen_ncpExit_abi.go             — NCPExit / NCPExitImp 바인딩

wemix/governance-contract/contracts/ (Solidity 소스):
  Registry.sol                        — 도메인↔주소 매핑
  Gov.sol / GovImp.sol                — 거버넌스 (UUPS)
  TestnetGovImp.sol                   — Testnet 전용 변형
  GovChecker.sol                      — 권한 체크 베이스
  Staking.sol / StakingImp.sol        — 스테이킹 (UUPS)
  storage/BallotStorage(Imp).sol      — 투표 영구 저장
  storage/EnvStorage(Imp).sol         — 체인 파라미터 (UUPS)
  abstract/BallotEnums.sol            — 발의 종류 enum (Execute 제거됨)
  interface/I*.sol                    — 인터페이스
  NCPExit.sol / NCPExitImp.sol        — NCP 퇴출 (UUPS, Pangyo 이후)
  mock/GovImpLegacy.sol               — red→green 회귀 픽스처 (수정 금지, 바인딩에는 안 쓰임)
  mock/GovImpPreMarker.sol            — 노드 마커 미설정 픽스처 (수정 금지)
```

**거버넌스 리뷰 시 필수 확인** (`.claude/docs/GOVERNANCE_FLOW.md` §6):
- `addProposalToExecute` / `BallotTypes.Execute` / `createBallotForExecute`는 **의도적으로 제거**됨 (검증 불가 calldata 임의 실행). 복원 제안은 반려
- `removeMember` 인덱스 해석은 staker가 아닌 **실제 reward/voter 주소** 기준
- W1G-01~04 불변식 (실행 시점 노드 유일성 재검증 / 마지막 멤버 보호 / 마커 보존 & 1..N 인덱스 / staker 키 요구)
- `mock/*.sol`은 버그를 보존하는 픽스처 — "고치면" 회귀 테스트가 무의미해짐
- 바인딩 `Bin`은 모두 solc 0.8.6 + 컨트랙트별 OpenZeppelin 릴리스(`sources.go: buildGroups`) 산출물이다. `gen_*_abi.go`가 바뀐 PR은 `TestBindingsMatchSources`(`test/bind_sync_test.go`)가 통과하는지 본다

상세 흐름: `.claude/docs/GOVERNANCE_FLOW.md`

### 유형 6: 트랜잭션 / EVM 질문

- Fee Delegation 타입: `core/types/feedelegate_dynamic_fee_tx.go` (`SetSenderTx` — AccessList는 `make` 후 `copy`)
- **FeePayer 검증 단일 진입점**: `core/types/transaction_signing.go: RecoverFeePayer(chainID, tx)`
  - 호출처: `core/types/transaction.go: AsMessage()` (타입 기준 분기), `core/tx_pool.go: validateTx()`, `light/txpool.go: validateTx()`
  - 에러: `types.ErrFeePayerNotSet` (FeePayer nil), `types.ErrInvalidFeePayer` (서명 불일치)
  - `internal/ethapi/api.go: SubmitTransaction()`의 중복 검증은 **제거됨** — 되살리지 말 것
- EVM 실행: `core/vm/evm.go` → `core/vm/interpreter.go` → `core/vm/instructions.go`
- 트랜잭션 처리: `core/state_processor.go` → `core/state_transition.go`
- 트랜잭션 풀: `core/tx_pool.go` (Applepie 게이팅 위치). `demoteUnexecutables`는 수수료 대납자가 못 내는 tx를 뺄 때 함께 빠진 후속 nonce tx를 다시 큐에 넣는다. 판정은 `feePayerUnpayable`. `validateTx`는 remote tx를 `params.MinBaseFee` 기준 effectiveGasTip으로도 거른다 (`core/tx_pool_effective_gastip_test.go`)
- P2P 수신: `TxExs2Txs(txs)`는 피어가 보낸 `From`을 버린다. sender 캐시를 피어 값으로 채우던 `trustIt` 인자는 없어졌다
- 테스트: `core/types/transaction_test.go` (`TestRecoverFeePayer`, `TestAsMessageFeeDelegation`, `TestSetSenderTxAccessListPreserved`), `core/tx_pool_feedelegation_test.go`, `core/types/wemix_txex_test.go`

### 유형 7: 네트워크 / P2P 질문

- Wemix 핸들러: `eth/protocols/eth/wemix_handlers.go` — `handleStatusEx`가 **합의 입력의 신뢰 경계**. NodeName 거버넌스 재바인딩 + nil 가드가 여기에 모여 있음 (유형 4 참조)
- 표준 eth 프로토콜: `eth/handler.go` → `eth/protocols/eth/handler.go`
- tx 공지 수신: `eth/fetcher/tx_fetcher.go`. 피어별 상한 `maxTxAnnounces`는 1,500,000이고, 넘는 공지는 남은 자리(`maxTxAnnounces-used`)만큼 받는다
- 피어 관리: `p2p/server.go` → `p2p/peer.go`
- 노드 발견: `p2p/discover/`
- RLPx 핸드셰이크: `p2p/rlpx/rlpx.go` (오라클 PoC 테스트 `rlpx_oracle_poc_test.go`)
- 부트노드: `params/wemix_config.go` (`WemixMainnetBootnodes`, `WemixTestnetBootnodes`)

### 유형 8: 제네시스 / 체인 설정 질문

- 제네시스: `core/wemix_genesis.go` → `core/genesis.go`
- 체인 설정: `params/config.go` + `params/wemix_config.go`
- 설정 검증: `core/genesis.go`가 `BriocheConfig.Validate`를 호출하고, `checkCompatible`이 포크 블록과 Brioche 보상 값의 변경을 잡는다 (`CLAUDE_DEV_GUIDE.md` §11)
- genesis 키의 버전별 의미(`croissantBlock`, `dalgonaBlock`, `provisionalWbftBlock`): `CLAUDE_DEV_GUIDE.md` §9 ProvisionalWBFT 절의 표
- 네트워크 파라미터: `params/network_params.go`
- 거버넌스 배포: `cmd/gwemix/governancedeploy.go`
- 부트노드: `params/wemix_config.go`

### 유형 9: etcd / 멤버십 운영 질문

- 임베디드 etcd 설정: `wemix/etcdutil.go` (`etcdNewConfig`, `etcdIsRunning`, `etcdMemberExists`, `etcdFixCluster`)
- 마이닝 토큰: `acquireToken`, `acquireTokenSync`, `release`, `releaseTokenSync` (`renew`는 v0.10.15에서 삭제). 블록 없이 반환할 때는 `wemix/sync.go: abandonMiningToken`이 `release`를 부른다. etcd 키가 아직 자기 토큰 값일 때만 지운다
- **`etcdResetWork(token, newWork)`**: 토큰을 여전히 보유 중일 때만 `wemixWorkKey`를 기록하는 CAS. 실패 시 `ErrInvalidToken`. **획득과 이 호출 사이에 토큰 `Till`을 바꾸면 CAS가 항상 실패**한다 (저장값과 불일치). `wemix/sync.go`의 WARNING 주석이 아직 `renew()`를 언급하지만 함수는 없다
- `etcdGet(key)`: 키 하나만 조회한다는 계약. 접두사·범위 조회는 별도 함수로
- `etcdAutoJoin`: 피어가 없으면(`gap == 0`) `ErrNotFound`로 일찍 반환. 0 나눗셈 panic 방지 가드
- 멤버십 동기화: `wemix/sync.go: findConsensusBlock`, `syncCheck`, `wemix/admin.go: getWemixNodes`
- 락 프리미티브: `wemix/spinlock.go`
- 테스트: `wemix/etcd_test.go` (임베디드 etcd 위 `TestEtcdResetWork_*` 5종, `TestAbandonMiningToken_*` 2종)

> v0.10.15에서 `wemix/etcdutil.go.new` 보관 파일과 미사용 함수(`etcdWipe`, `etcdStop`, `etcdIsLeader`, `etcdPut2`, `etcdCompact`, `renew`, `lockedPut`, `ttl2`, `pendingEmpty`)가 삭제됐다. 옛 브랜치나 문서에서 이 이름을 보면 현재 코드에 없는 것이다.

### 유형 10: 보상 분배 / 가스 정책 질문

- 보상 분배: `wemix/admin.go: distributeRewards`, `rewardParameters` 구조체
- 보상 파라미터 조회: `wemix/admin.go: calculateRewards` → `calculateRewardsLegacy`(Dalgona 전) / `calculateRewardsFromParent`(Dalgona부터). 두 경로가 `readRewardParams`를 같이 쓴다
- Brioche 곡선: `params/config.go: BriocheConfig.GetBriocheBlockReward`
- EnvStorage getter:
  - `GetBlockRewardAmount`, `GetBlockRewardDistributionMethod`
  - `GetBlockCreationTime`, `GetBlocksPer`, `GetMaxIdleBlockInterval`
  - `GetMaxPriorityFeePerGas`, `GetMaxBaseFee`, `GetGasLimitAndBaseFee`
- `eth_feeHistory`: `eth/gasprice/feehistory.go`. 과거 블록의 다음 base fee는 다음 블록 헤더에서 읽고, 백분위는 100개까지 받는다. PoA의 `misc.CalcBaseFee`는 거버넌스를 조회하므로 블록마다 부르지 않는다
- RPC 가스 상한: `eth/ethconfig/config.go: defaultRPCGasCap`. 거버넌스 `blockGasLimit`을 올리는 변경이면 이 값도 같이 올렸는지 확인한다 (`CLAUDE_DEV_GUIDE.md` §18)

### 유형 11: 패키지 구조 / 아키텍처 질문

1. `.claude/docs/BUILD_SOURCE_FILES.md`의 Section 2 (패키지 목록)와 Section 4 (카테고리별 집계)를 읽는다
2. 해당 패키지의 주요 파일을 `Read`로 확인한다
3. 패키지 간 관계는 `Grep`으로 import 관계를 추적한다

### 유형 12: 코드 수정 / 기능 추가 요청

1. 유사한 기존 구현을 먼저 찾는다 (패턴 참고)
2. 수정 대상 파일과 영향 범위를 파악한다
3. 코드 수정 전에 변경 계획을 사용자에게 제시한다
4. 수정 후 `make gwemix && make lint && make test-short`로 검증을 안내한다

## 리뷰 관점 (Wemix 특화)

| 관점 | 설명 | 심각도 |
|------|------|--------|
| 합의 안전성 | 마이닝 토큰 누락·이중 발급, etcd 락 race, `wemixWorkKey` 무검증 기록 | critical |
| 합의 입력 신뢰 | `StatusEx` 페이로드 값 신뢰(NodeName 사칭), RLP nil 필드 미가드 | critical |
| 거버넌스 일관성 | Registry 우회 직접 주소 사용, UUPS 깨짐, 임의 calldata 실행 경로 부활 | critical |
| 하드포크 게이팅 | `IsApplepie/IsBrioche/IsPangyo/IsCroissant/IsDalgona/IsProvisionalWBFT` 누락 분기나 혼동(WBFT 전환은 `IsProvisionalWBFT`), Croissant 명령어 표를 merge 표 위에 만드는 변경 | critical |
| 보상 분배 정확성 | %·반올림 오류, fees 이중 계산, halving 횟수 off-by-one, 상태 읽기 실패를 `ErrNotInitialized`로 삼키는 변경 | critical |
| 보안 | Fee Delegation 서명 검증(`RecoverFeePayer` 우회), 입력 검증, RPC 권한 | critical |
| 성능 | EnvStorage 호출 캐싱 누락, 매 블록 N+1, 블록 범위 RPC에서 블록마다 거버넌스 조회 | warning |
| 동시성 | wemixAdmin 필드 race, spinlock 누락 | critical |
| 고루틴·cgo 수명 | 멈추지 않는 프리페처 고루틴, `KeepAlive` 없는 C 호출, 무효 상태의 C 이터레이터 | critical |
| 스타일 | 네이밍, 가독성, geth 코드 컨벤션 일관성 | suggestion |
| 테스트 | rewards_test / etcd_test / sync_regression_test / gov_test 커버리지, mock 픽스처 훼손 | warning |

## 응답 형식

```
## 분석 결과

### 대상
- 파일: `wemix/admin.go:796`
- 함수: `distributeRewards(height *big.Int, rp *rewardParameters, blockReward *big.Int, fees *big.Int)`

### 동작
[함수의 핵심 동작을 단계별로 설명]

### 호출 관계
[호출자 → 대상 → 피호출자 흐름]

### 영향 범위 (해당 시)
[변경/삭제 시 영향받는 코드 목록]

### 관련 코드
[참고해야 할 다른 파일/함수 목록]
```

## 추가 참조

- 빌드 파일 목록: `.claude/docs/BUILD_SOURCE_FILES.md`
- 개발 가이드 (하드포크/Fee Delegation/Brioche/etcd 등): `.claude/docs/CLAUDE_DEV_GUIDE.md`
- 거버넌스 컨트랙트 흐름: `.claude/docs/GOVERNANCE_FLOW.md`
