# go-wemix

go-ethereum(geth) 포크 기반 WEMIX 블록체인 클라이언트 — Clique 변형 PoA + etcd 마이닝 토큰 + Solidity 거버넌스 컨트랙트로 동작하는 메인넷 클라이언트.

## 빌드

```bash
make gwemix             # 메인 클라이언트 빌드 → build/bin/gwemix
make gwemix.tar.gz      # 배포 tarball (gwemix + logrot + conf)
make gwemix-linux       # Docker로 Linux 정적 빌드 (rocksdb 포함)
make logrot             # 로그 로테이션 도구
make geth               # 표준 geth 바이너리
make test               # 전체 테스트
make test-short         # 빠른 테스트 (-short)
make lint               # golangci-lint 실행
make devtools           # 코드 생성 도구 설치 (stringer, gencodec, protoc, abigen, solc)
```

## 프로젝트 구조

- 빌드 참여 파일 + 테스트 코드 목록: `.claude/docs/BUILD_SOURCE_FILES.md` 참조
  (`gwemix` = 121 패키지 / 633 파일, 테스트 328개 / `logrot` = 1 파일 wrapper)
- 메인 클라이언트: `cmd/gwemix/` — `cmd/geth`를 가리키는 심볼릭 링크다. git log·diff에는 `cmd/geth/...` 경로로 찍힌다
- 로그 로테이션: `cmd/logrot/` — 진입점만 있고 본체는 외부 모듈 `github.com/charlanxcc/logrot`
- 합의/마이닝 토큰: `wemix/` (admin.go, etcdutil.go, sync.go, miner_limit.go, spinlock.go, offline_admin.go, state_caller.go)
- 거버넌스 Go 바인딩: `wemix/bind/gen_*_abi.go` *(수동 편집 금지 — abigen 재생성)*
- 거버넌스 Solidity: `wemix/governance-contract/contracts/`

## go-wemix 고유 코드 (geth 원본에 없는 것)

핵심 패키지:
- `wemix/` — wemixAdmin: 거버넌스 조회, etcd 마이닝 토큰, 보상 분배
- `wemix/api/` — WemixMinerStatus 이벤트 API
- `wemix/bind/` — abigen 산출 거버넌스 Go 바인딩
- `wemix/metclient/` — 트랜잭션 헬퍼
- `wemix/miner/` — 표준 miner와 합의 코드가 wemix 정책을 호출하는 함수 변수 (서명, 마이닝 토큰, 블록 빌드 파라미터)
- `wemix/rewards/` — `ethash.Finalize`가 보상 계산을 호출하는 함수 변수 (`CalculateRewardsFunc`)
- `wemix/governance-contract/` — Solidity 거버넌스 컨트랙트 (Registry, GovImp, StakingImp, EnvStorageImp, BallotStorage, NCPExitImp)
- `cmd/gwemix/` — Wemix 메인 클라이언트

기존 패키지 내 고유 파일:
- `core/wemix_genesis.go` — Mainnet/Testnet 제네시스 JSON (alloc + chainConfig)
- `core/types/feedelegate_dynamic_fee_tx.go` — Fee Delegation tx (TxType `0x16`)
- `eth/protocols/eth/wemix_handlers.go` — Wemix 전용 eth 프로토콜 메시지 핸들러
- `params/wemix_config.go` — Wemix 부트노드, `WemixGenesisFile` 전역
- `params/config.go` *(부분)* — `Pangyo/Applepie/Brioche/Croissant/Dalgona/ProvisionalWBFT` 하드포크, `BriocheConfig`
- `core/vm/jump_table.go` *(부분)* — `newCroissantInstructionSet` (london 위에 PUSH0, EIP-3860)
- `ethdb/rocksdb/*.go` — RocksDB 백엔드 (Linux 빌드만, `USE_ROCKSDB=YES`)

## 하드포크 히스토리

Pangyo → Applepie → **Brioche** (블록 리워드 halving) → **Croissant** (Shanghai EVM 일부) → **Dalgona** (독립적인 수정 묶음) → **ProvisionalWBFT** (WBFT 합의 전환, 별도 빌드. 이름과 일정은 임시)

- Pangyo: 초기 PoA 활성화 — Mainnet 0 / Testnet 10,000,000
- Applepie: Fee Delegation 트랜잭션 활성화 — Mainnet 20,476,911 / Testnet 26,240,268
- Brioche: 블록 리워드 halving 곡선 (`BriocheBlock`, `BriocheConfig`) — Mainnet 53,525,500 / Testnet 59,414,700
- Croissant: EIP-3855(PUSH0), EIP-3860(initcode 상한·과금), EIP-3651(warm COINBASE) — Mainnet 134,004,000 (예상 시각 2027-01-18) / Testnet 138,903,600 (예상 시각 2026-12-11). 상세는 go-wemix `docs/CROISSANT.md`
- Dalgona: SPoA 블록 타임스탬프 하한, 보상 파라미터를 부모 상태에서 조회 — **활성 블록 미설정(nil)**. 상세는 go-wemix `docs/DALGONA.md`
- ProvisionalWBFT: WBFT 합의 전환 (go-wbft에서 처리) — **활성 블록 미설정(nil)**. go-wemix는 이 블록부터 채굴(`commitWork`)과 헤더 검증(`ethash.verifyHeader`)을 멈춘다

> WBFT 전환을 켜는 genesis 키는 두 번 바뀌었다. v0.10.15까지는 `croissantBlock`, v0.11.0 릴리스(`w0.11.0` 태그)는 `dalgonaBlock`, 지금 `dev`는 `provisionalWbftBlock`이다. 옛 키로 쓴 사설망 genesis도 그대로 로드된다. 다만 go-wemix를 멈추지 않고, 지금 그 이름을 쓰는 포크를 켠다.

## 핵심 용어

| 용어 | 의미 |
|------|------|
| wemixAdmin | `wemix/admin.go`의 거버넌스/마이닝 토큰 통합 객체 |
| 마이닝 토큰 | etcd 락 기반 리더 선출 — 매 블록 1명의 마이너만 보유 |
| Registry | 거버넌스 도메인↔주소 매핑 (Ownable, 비-UUPS) |
| Gov / GovImp | 거버넌스 프록시(ERC1967) / 구현(UUPSUpgradeable) |
| Staking / StakingImp | 스테이킹 컨트랙트 (락업/언락업) |
| EnvStorageImp | 체인 파라미터(블록주기, 보상비율 등) — UUPS |
| BallotStorage | 거버넌스 투표 저장소 |
| NCPExit / NCPExitImp | NCP(Network Council Point) 탈퇴 컨트랙트 |
| Fee Delegation | 가스비를 별도 서명자(FeePayer)가 지불하는 tx (TxType 0x16) |
| Brioche halving | 블록 리워드 점진적 halving 곡선 |

## 보상 분배 (EnvStorage 4-way)

블록 리워드는 EnvStorage 설정에 따라 4-way로 분배된다:

| 대상 | 역할 |
|------|------|
| BlockProducer | 블록 생산자 |
| StakingReward | 스테이커 풀 |
| Ecosystem | 생태계 펀드 |
| Maintenance | 유지보수 펀드 |

## 코드 분석 시 주의사항

- `.claude/docs/BUILD_SOURCE_FILES.md`에 나열된 파일만 실제 바이너리에 포함됨
- go-wemix 고유 코드와 geth 원본 코드를 구분할 것 — geth 코드 수정은 upstream 호환성 영향
- 거버넌스 컨트랙트 주소는 항상 `Registry.GetContractAddress(domain)` 경유 — 하드코딩 금지
- `wemix/bind/gen_*_abi.go`는 abigen 산출물 — 수동 편집 금지, Solidity 변경 후 재생성
- `core/wemix_genesis.go`는 운영 네트워크 제네시스 — 변경 시 라이브 상태에 영향, 신중히 검토
- 하드포크 추가/변경 시 `params/config.go`의 4종(필드/Is*/CheckConfigForkOrder/CheckCompatible) 모두 갱신

## 보안 불변식 (되돌리지 말 것)

이미 취약점으로 확인되어 방어가 들어간 지점이다. 상세는 `.claude/docs/CLAUDE_DEV_GUIDE.md` §15,
`.claude/docs/GOVERNANCE_FLOW.md` §6.

| 영역 | 불변식 |
|------|--------|
| StatusEx 신뢰 경계 | `NodeName`은 `NodeNameForPeerID(peer.ID())` 거버넌스 조회로만 결정. 페이로드 값 신뢰 시 정족수 위조 가능 |
| RLP nil 가드 | `LatestBlockHeight`/`LatestBlockTd`/`RttMs`의 nil 검사는 **핸들러 경계**에서. 호출처별 가드로 되돌리지 말 것 |
| wemixWorkKey | 기록 전 도달성 / 해시·높이 정합 / 높이 역행 3중 검증 + `etcdResetWork` CAS. 토큰 TTL 갱신(구 `renew()`, v0.10.15에서 제거)을 다시 넣더라도 CAS 직전에 호출 금지 |
| 마이닝 토큰 획득 | `worker.commitWork`는 `isRunning()`이 거짓이면 `AcquireMiningToken`을 호출하지 않는다. 블록 빌드와 토큰 반환이 `isRunning()` 뒤에 있어서, 멈춘 워커가 토큰을 잡으면 Till 만료까지 클러스터 전체가 멈춘다 |
| 마이닝 토큰 반환 | `commitWork`는 토큰을 잡은 직후 `defer`로 `AbandonMiningToken`을 건다. 블록을 봉인하지 못하고 빠져나가는 모든 경로(동기화로 워커 정지, etherbase 없음, 서명·봉인 실패)에서 토큰을 돌려준다. etcd 키는 자기 토큰 값일 때만 지운다 |
| 워커 coinbase | `commitWork`는 `w.coinbase`를 직접 읽지 않고 `w.etherbase()`로 `w.mu` 잠금 아래에서 한 번 읽는다. `setEtherbase`와 레이스가 난다 |
| 워커 프리페처 | PoA `commitWork`는 `prepareWork` 직후 `defer work.discard()`를 건다. 이 work는 동기로 봉인되고 `w.current`에 남지 않아서, 빼면 블록마다 subfetcher 고루틴이 샌다 |
| getMiners 집계 | 한 검증자의 `StatusEx`는 한 번만 센다. 같은 응답을 반복해 `findConsensusBlock` 과반을 혼자 채우는 것을 막는다. 받은 status는 `rttFromFeed`가 `Clone()`한 뒤 `RttMs`를 쓴다. 피드가 같은 포인터를 모든 구독자에게 넘긴다 |
| admin 초기화 전 호출 | `calculateRewards`는 admin이 없으면 `ErrNotInitialized`, `verifyBlockSig`는 `false`를 돌려준다. 서명을 검사 없이 통과시키지 말 것. `Info`(contracts), `update`·`addPeer`(nodeInfo)도 로드 전이면 일찍 반환한다 |
| 보상 파라미터 조회 | `calculateRewards`는 노드의 head가 아니라 **처리 중인 블록 번호**로 조회 경로를 고른다. Dalgona 전은 `calculateRewardsLegacy`(`eth_call`), Dalgona부터는 `calculateRewardsFromParent`(부모 상태에 `StaticCall`)다. 과거 블록을 다시 실행할 때 쓰므로 legacy 경로를 지우지 말 것. 부모 헤더가 없거나 상태를 못 읽으면(`ErrStateRead`) 그 에러를 그대로 돌려준다. `ErrNotInitialized`로 바꾸면 `accumulateRewards`가 수수료만 지급해 상태 루트가 달라진다 |
| 오프라인 import | `gwemix import`는 PoA(`--consensusmethod 2`)만 받고, 노드를 만들기 전에 거부한다. 블록 검증은 `StartOfflineAdmin`이 띄운 in-process RPC로 거버넌스를 읽는다 |
| 헤더 요청 | `serviceContiguousBlockHeaderQuery`는 `count == 0`이면 빈 응답을 준다. `ReadHeaderRange`의 freezer 읽기 버퍼는 `maxHeaderRangeBytes`(8 MiB)로 묶는다 |
| p2p ping | 받은 ping의 pong은 크기 16짜리 `pingRecv` 채널을 거쳐 `pingLoop` 하나가 보낸다. ping마다 고루틴을 띄우던 방식으로 되돌리지 말 것 |
| Croissant 명령어 표 | `newCroissantInstructionSet`은 merge 표가 아니라 **london 표** 위에 만든다. PoA 헤더에는 random 값이 없어서, merge 표의 `PREVRANDAO`(0x44)를 실행하면 nil 역참조로 노드가 죽는다 |
| TransactionsEx 발신자 | `TxExs2Txs`는 피어가 보낸 `From`을 sender 캐시에 넣지 않는다. sender는 언제나 서명에서 복구한다 |
| tx 공지 상한 | 피어별 공지가 `maxTxAnnounces`를 넘으면 `ann.hashes[:maxTxAnnounces-used]`로 남은 자리만 받는다. `want-maxTxAnnounces`로 자르던 버그로 되돌리지 말 것. 앞의 `used >= maxTxAnnounces` 검사가 음수 슬라이스를 막는다 |
| 코인베이스 캐시 | `getCoinbaseEnodeCache`는 거버넌스 노드 수가 0 이하이면 캐시하지 않고 `ErrNotInitialized`를 돌려준다. 빈 목록을 캐시하면 `nextMinerCandidates`에서 0 나눗셈 panic이 난다 |
| 블록 크기 상한 | RLP 인코딩 블록은 `params.MaxBlockSize`(8 MiB, EIP-7934) 이하. 수신은 `ValidateBody`가 `ErrBlockOversized`로 거부하고, 생성은 `txFitsSize`가 1,000,000 바이트 여유를 두고 tx 패킹을 멈춘다. 하드포크 게이트 없이 항상 적용된다 |
| 블록 타임스탬프 하한 | `worker.timeIt`의 하한은 `parent.Time()`이다. `parent.Number()`와 비교하던 버그가 v0.10.15에서 고쳐졌으니 되돌리지 말 것 |
| SPoA 타임스탬프 검증 | Dalgona부터 `verifyHeader`는 `header.Time < parent.Time`인 블록을 `errOlderBlockTime`으로 거부한다. 같은 시각은 허용한다(밀린 블록을 같은 초에 따라잡는다). 포크 게이트를 빼지 말 것. 기존 체인에 부모보다 이른 SPoA 블록이 6,448개 있어서 동기화가 깨진다 |
| Brioche 설정 검증 | `BriocheConfig.Validate`는 0 이하인 `HalvingPeriod`와 음수 `BlockReward`를 genesis 설정 단계에서 거부한다. 저장된 설정으로 바꿔 쓰는 경로에서도 다시 검사한다. head가 Brioche 블록을 지난 뒤 보상 값이 바뀌면 `checkCompatible`이 비호환으로 판정한다 |
| remote tx 진입 검사 | `validateTx`는 base fee가 하한(`params.MinBaseFee`, 1 wei)일 때도 effectiveGasTip이 `pool.gasPrice`에 못 미치는 remote tx를 `ErrUnderpriced`로 거부한다. London 전에는 적용하지 않는다(`pool.eip1559`). `CalcBaseFee`의 하한과 같은 상수를 쓴다 |
| eth_feeHistory 비용 | 과거 블록의 다음 base fee는 다음 블록 헤더의 `BaseFee`에서 읽는다. `ParentHash`가 맞을 때만 쓴다. 블록마다 `misc.CalcBaseFee`를 호출하는 방식으로 되돌리면 요청 한 번이 블록 수만큼 거버넌스를 조회한다. 백분위는 `maxQueryLimit`(100)개까지만 받는다 |
| RPC 가스 상한 | `RPCGasCap` 기본값은 `defaultRPCGasCap`(105,000,000)이다. 0(무제한)으로 되돌리지 말 것. 블록 가스 한도 아래로 내리면 `eth_estimateGas`가 실패한다. 거버넌스가 `blockGasLimit`을 올리면 같은 릴리스에서 이 값과 테스트의 `wemixBlockGasLimit`을 함께 올린다 |
| RocksDB cgo 경계 | `rdbBatch.Write`의 `runtime.KeepAlive(b)`와 `RDBIterator.Next`의 `rocksdb_iter_valid` 검사를 빼지 말 것. 둘 중 하나라도 빠지면 노드가 죽는다. finalizer의 5초 지연은 대책이 아니다 |
| etcd 자동 가입 | `etcdAutoJoin`은 `gap == 0`(피어 없음)이면 `ErrNotFound`로 일찍 반환한다. 이 가드가 없으면 `ct/tt`에서 0 나눗셈 panic이 나고, recover 없는 고루틴이라 프로세스가 죽는다 |
| FeePayer 검증 | `types.RecoverFeePayer` 단일 진입점. tx **타입** 기준 분기(FeePayer nil 여부 아님). RPC 레이어 중복 검증 부활 금지 |
| AccessList 복사 | `SetSenderTx`는 `make` 후 `copy` — 사전 할당 없으면 전부 유실 |
| Fee Delegation 강등 | `demoteUnexecutables`는 `list.Remove`가 함께 빼낸 후속 nonce tx를 다시 큐에 넣는다. 수수료 대납자가 못 내는 후속 tx는 버린다. eviction 루프는 비워진 큐를 건너뛴다 |
| 거버넌스 임의 실행 | `addProposalToExecute` / `BallotTypes.Execute` / `createBallotForExecute`는 의도적 제거. 복원 금지 |
| mock 픽스처 | `wemix/governance-contract/contracts/mock/*.sol`은 버그 보존용 red→green 픽스처 — 수정 금지. 테스트에서만 컴파일되고 바인딩에는 들어가지 않는다 |
| 거버넌스 바인딩 바이트코드 | `wemix/bind/gen_*_abi.go`의 모든 `Bin`은 solc 0.8.6 산출물이다. 배포된 컨트랙트는 온체인 코드를 만든 OpenZeppelin 릴리스로 컴파일한다(`sources.go: buildGroups`). GovImp만 아직 배포되지 않은 다음 구현(`GovImp.sol`)이다. `TestBindingsMatchSources`가 메타데이터를 뺀 바이트코드를 소스와 비교하니, 바인딩만 손으로 고치거나 다른 solc·OZ로 만들지 말 것 |

관련 회귀 테스트: `wemix/sync_regression_test.go`, `wemix/etcd_test.go`, `wemix/api/api_test.go`,
`wemix/admin_test.go`, `wemix/offline_admin_test.go`, `wemix/getminers_rtt_race_test.go`,
`wemix/state_caller_test.go`, `consensus/ethash/consensus_spoa_test.go`, `core/spoa_timestamp_test.go`,
`params/wemix_dalgona_test.go`, `params/wemix_brioche_test.go`, `core/genesis_brioche_compat_test.go`,
`core/tx_pool_effective_gastip_test.go`, `consensus/misc/eip1559_wemix_test.go`,
`eth/gasprice/feehistory_governance_test.go`,
`core/types/transaction_test.go`, `core/types/wemix_txex_test.go`,
`core/tx_pool_feedelegation_test.go`, `core/block_validator_test.go`, `core/rawdb/accessors_chain_test.go`,
`core/wemix_croissant_test.go`, `core/vm/wemix_croissant_test.go`, `core/vm/runtime/wemix_croissant_test.go`,
`core/state/wemix_croissant_test.go`, `params/wemix_croissant_test.go`, `miner/worker_test.go`,
`miner/worker_wemix_mining_abandon_test.go`, `eth/protocols/eth/wemix_txex_sender_test.go`,
`eth/protocols/eth/handler_zero_amount_test.go`, `p2p/peer_ping_bound_test.go`,
`eth/ethconfig/config_rpcgascap_test.go`, `eth/fetcher/tx_fetcher_cap_test.go`,
`cmd/gwemix/chaincmd_import_test.go`,
`ethdb/rocksdb/rocksdb_iterator_next_test.go` (`-tags rocksdb` 필요, CI에서 돌지 않음),
`wemix/governance-contract/test/gov_test.go`, `wemix/governance-contract/test/bind_sync_test.go`

## 코드 컨벤션

- Go 코드: geth 컨벤션 준수 (gofmt, goimports, errcheck)
- Solidity: solc **0.8.6 고정** (`solcVersion`, `wemix/governance-contract/compiler.go`). 예외 없이 모든 바인딩에 적용된다.
  OpenZeppelin은 두 벌이다. Gov·GovImp·Staking·EnvStorage(Imp)는 contracts v4.6.0 / upgradeable v4.7.0,
  Registry·NCPExit(Imp)·StakingImp·BallotStorage(Imp)는 v4.9.6 서브모듈로 컴파일한다
- 컨트랙트를 Croissant 전에 배포하면 `evmVersion`은 paris 이하로 둔다. 0.8.20 이상 solc의 기본값은 PUSH0을 내보낸다. Croissant 뒤에도 shanghai까지만 된다 (cancun 이상 옵코드 없음)
- UUPS 호환성: 스토리지 슬롯 레이아웃 보존, 새 변수는 항상 맨 뒤 추가

## Claude Code 도구

- 코드 리뷰: `/wemix-review-code [질문]`
- PR 리뷰 (서브 에이전트): `pr-reviewer` (자동 환경 감지 + 빌드/린트/테스트 실행)
- 거버넌스 워크플로우 스킬: `wemix-governance-workflow` — Solidity → abigen → 배포까지 레이어별 절차

## 상세 참조

- 개발 가이드 (아키텍처/하드포크/Fee Delegation/Brioche/etcd): `.claude/docs/CLAUDE_DEV_GUIDE.md`
- 거버넌스 컨트랙트 흐름: `.claude/docs/GOVERNANCE_FLOW.md`
- 리뷰 가이드 (질문 유형별 탐색, 합의 흐름): `.claude/docs/REVIEW_GUIDE.md`
- 빌드 파일 목록: `.claude/docs/BUILD_SOURCE_FILES.md`
