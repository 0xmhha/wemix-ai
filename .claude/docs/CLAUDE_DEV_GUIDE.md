# go-wemix 개발 가이드 (Claude Code용)

> 이 문서는 Claude Code를 통해 go-wemix를 개발할 때 알아야 할 제약사항, 아키텍처, 규칙을 정리한 참고 문서입니다.

---

## 목차

### 기본 참조
1. [프로젝트 개요](#1-프로젝트-개요)
2. [빌드 시스템](#2-빌드-시스템)
3. [코드 생성 파일 (수동 편집 금지)](#3-코드-생성-파일-수동-편집-금지)
4. [아키텍처 & 패키지 구조](#4-아키텍처--패키지-구조)
5. [핵심 인터페이스](#5-핵심-인터페이스)
6. [테스트](#6-테스트)
7. [린팅 & 포맷팅](#7-린팅--포맷팅)

### Wemix 고유 기능 (수정 시 필수 참조)
8. [거버넌스 컨트랙트](#8-거버넌스-컨트랙트)
9. [하드포크 추가 방법](#9-하드포크-추가-방법)
10. [Fee Delegation 트랜잭션](#10-fee-delegation-트랜잭션)
11. [Brioche 블록 보상 정책](#11-brioche-블록-보상-정책)
12. [Wemix 합의 / 마이닝 토큰](#12-wemix-합의--마이닝-토큰)
13. [etcd 클러스터 운영](#13-etcd-클러스터-운영)
14. [거버넌스 컨트랙트 흐름](#14-거버넌스-컨트랙트-흐름)

### 보안 불변식 (회귀 방지)
15. [StatusEx 신뢰 경계 & wemixWorkKey 보호](#15-statusex-신뢰-경계--wemixworkkey-보호)

### 운영
16. [CI/CD](#16-cicd)
17. [제네시스 생성](#17-제네시스-생성)
18. [주요 설정값 참조](#18-주요-설정값-참조)

---

## 1. 프로젝트 개요

| 항목 | 값 |
|------|-----|
| 바이너리 이름 | `gwemix` (+ 배포 tarball 동봉 `logrot`) |
| 현재 버전 | **v0.11.0-stable** (`params/version.go`) |
| Go 모듈 경로 | `github.com/ethereum/go-ethereum` *(geth fork — 모듈명 그대로 유지)* |
| Go 버전 | 1.19 (go.mod 선언) |
| Chain ID | Mainnet: **1111**, Testnet: **1112** *(`params/config.go`의 `WemixMainnetChainConfig.ChainID` 확인)* |
| 합의 알고리즘 | Clique 변형 + etcd 기반 마이닝 토큰 락 + Governance Contract |
| 블록 주기 | 1초 *(EnvStorage `getBlockCreationTime()`으로 동적 조정 가능)* |
| 보상 분배 | EnvStorage 4-way 분배: BlockProducer / StakingReward / Ecosystem / Maintenance |
| 멤버십 관리 | etcd 클러스터 (`go.etcd.io/etcd v3`, 임베디드 실행) + Solidity `Staking`/`Gov` |

---

## 2. 빌드 시스템

### 주요 Makefile 타겟

```bash
make gwemix          # 메인 바이너리 빌드 → build/bin/gwemix
make gwemix.tar.gz   # 배포 tarball (gwemix + logrot + conf)
make gwemix-linux    # Docker로 Linux 정적 빌드 (rocksdb 포함)
make logrot          # 로그 로테이션 도구
make geth            # 표준 geth 바이너리
make dbbench         # DB 벤치마크 도구
make test            # 전체 테스트
make test-short      # 빠른 테스트 (-short 플래그)
make lint            # golangci-lint 실행
make devtools        # 코드 생성 도구 설치 (stringer, gencodec, protoc, abigen, solc)
make clean           # 빌드 캐시 및 출력물 + rocksdb 정리
```

### USE_ROCKSDB 환경변수

```
USE_ROCKSDB = YES   → rocksdb 디렉토리를 정적 빌드 (Linux 기본)
              NO    → norocksdb.go 스텁 사용 (darwin/Windows 기본)
              EXISTING → 기존 RocksDB 공유 라이브러리 사용
```

RocksDB 모드에서는 `-tags rocksdb`로 빌드되어 `ethdb/rocksdb/rocksdb.go`가 활성화된다.

### RocksDB cgo 경계 (#217, #218)

`ethdb/rocksdb/rocksdb.go`는 C 객체를 Go에서 직접 다룬다. Go GC와 C 호출의 수명이 어긋나면 노드가 SIGSEGV로 죽는다.

- **배치 수명** (#218): `rdbBatch.Write`는 `C.rocksdb_write`가 끝날 때까지 `runtime.KeepAlive(b)`로 배치를 붙잡는다. 호출 뒤에 `b`를 쓰는 코드가 없으면 GC가 C 호출 중에 `b`를 거둘 수 있다. finalizer는 5초 뒤에 C 배치를 해제하므로, 쓰기 지연(write stall)으로 호출이 그보다 길어지면 해제된 메모리를 읽는다. `rdbBatchFinalizer`의 5초 지연은 대책이 아니다.
- **소진된 이터레이터** (#217): `RDBIterator.Next`는 `rocksdb_iter_next` 전에 `rocksdb_iter_valid`를 확인한다. 소진된 이터레이터에서 `rocksdb_iter_next`는 미정의 동작이다. snapshot generator가 `removeStorageBefore` 경로로 끝을 지나 `Next`를 불러 새 RocksDB 노드가 시작 중에 죽었다. leveldb, memorydb처럼 계속 `false`를 돌려준다.
- **테스트 한계**: `TestRDBIteratorNextPastEnd`는 `rocksdb` 태그가 있어야 컴파일된다. `build/ci.go`의 `doTest`에는 태그 인자가 없어서 `make test`와 CI는 `ethdb/rocksdb` 테스트를 돌리지 않는다. Linux에서 `make rocksdb` 후 `CGO_CFLAGS`, `CGO_LDFLAGS`를 `Makefile`의 `gwemix` 타겟처럼 맞추고 `go test -tags rocksdb ./ethdb/rocksdb/`로 직접 돌려야 한다. `KeepAlive` 수정에는 회귀 테스트가 없다.

### 빌드 출력 위치

```
build/bin/         ← 빌드된 바이너리 (gwemix, logrot, geth 등)
build/conf/        ← 패키징용 설정 (gwemix.tar.gz 생성 시)
build/cache/       ← 빌드 캐시 (.gitignore)
build/_workspace/  ← 빌드 워크스페이스 (.gitignore)
rocksdb/           ← RocksDB submodule (USE_ROCKSDB=YES 시)
```

### 빌드 오케스트레이터

실제 빌드 로직은 `build/ci.go`에 있다. Makefile은 이 파일을 `go run`으로 호출하는 wrapper이며, `//go:build none` 태그로 일반 빌드에서 제외된다.

---

## 3. 코드 생성 파일 (수동 편집 금지)

### protobuf 생성 파일

위치: `accounts/usbwallet/trezor/`

```
messages.pb.go
messages-common.pb.go
messages-management.pb.go
messages-ethereum.pb.go
```

재생성: `protoc -I/usr/local/include:. --go_out=import_path=trezor:. *.proto`

### gencodec 생성 파일 (JSON 마샬링)

패턴: `gen_*.go`

위치: `core/types/`, `core/beacon/`, `eth/tracers/logger/`, `eth/ethconfig/`

재생성: `go run github.com/fjl/gencodec -type <Type> -field-override <override> -out gen_<file>.go`

### RLP 생성 파일

패턴: `gen_*_rlp.go`

위치: `core/types/`

재생성: `go run ../../rlp/rlpgen -type <Type> -out gen_<type>_rlp.go`

### Wemix 거버넌스 컨트랙트 Go 바인딩

위치: `wemix/bind/gen_*_abi.go`

```
gen_registry_abi.go        — Registry
gen_gov_abi.go             — Gov / GovImp / TestnetGovImp
gen_staking_abi.go         — Staking / StakingImp
gen_ballotStorage_abi.go   — BallotStorage / BallotStorageImp
gen_envStorage_abi.go      — EnvStorage / EnvStorageImp
gen_ncpExit_abi.go         — NCPExit / NCPExitImp
```

재생성 흐름 (`wemix/governance-contract/`):
1. `wemix/governance-contract/contracts/*.sol` 수정
2. `cd wemix/governance-contract/contracts && go run .` (또는 `go generate ./wemix/bind/`). `abigen.go`는 `compile.CompileBindings`를 부른다
3. `CompileBindings`는 `sources.go: buildGroups`의 그룹마다 `CompileWith`로 solc 0.8.6을 돌리고, `Pick`으로 바인딩에 들어갈 컨트랙트만 골라 `Merge`한다
4. `compile.Bindings` 표대로 `BindContracts`가 `wemix/bind/gen_*_abi.go`를 쓴다
5. `go test ./wemix/governance-contract/test/ -run TestBindingsMatchSources`로 확인한 뒤 commit

| 빌드 그룹 | OpenZeppelin | 컨트랙트 |
|-----------|--------------|----------|
| 기본 (`DefaultOpenZeppelin`) | contracts v4.6.0 / upgradeable v4.7.0 (`openzeppelin/contracts`, `openzeppelin/contracts-upgradeable`) | Gov, GovImp, Staking, EnvStorage, EnvStorageImp |
| v4.9.6 | `openzeppelin/v4.9.6/contracts`, `openzeppelin/v4.9.6/contracts-upgradeable` (서브모듈) | Registry, NCPExit, NCPExitImp, StakingImp, BallotStorage, BallotStorageImp |

> **solc는 0.8.6 하나다** (#211). `compiler.go`의 `solcVersion` 상수다. 예전 `DefaultSolcVersion`(0.8.14), `CompileWithVersion`, `ReplaceCode`는 없어졌다. 모든 소스가 `pragma solidity ^0.8.0`이라 0.8.6으로 컴파일된다. 버전을 바꾸면 바이트코드가 달라져 `TestBindingsMatchSources`가 실패하고 제네시스 alloc과도 어긋난다.
>
> **OpenZeppelin 릴리스는 배포본에 맞춘다.** 배포된 컨트랙트는 온체인 코드를 만든 릴리스로 컴파일해서, 바인딩 바이트코드가 메타데이터 해시만 빼고 온체인 코드와 같다. GovImp는 예외다. 바인딩의 GovImp는 아직 배포되지 않은 다음 구현(`GovImp.sol`, 보안 수정본)이고, `deploy-governance`도 이 구현을 배포한다. `mock/GovImpLegacy.sol`은 더 이상 바인딩에 쓰이지 않는다.
>
> **v4.9.6 서브모듈이 필요하다.** `git submodule update --init wemix/governance-contract/contracts/openzeppelin/v4.9.6/contracts wemix/governance-contract/contracts/openzeppelin/v4.9.6/contracts-upgradeable`를 먼저 돌린다. solc 바이너리는 `solcdownloader.GetSolcBin`이 받아 와 `.solc-bin`에 둔다. Apple Silicon에서는 amd64 solc를 쓰므로 Rosetta 2가 있어야 한다.
>
> **`TestBindingsMatchSources`** (#212, `test/bind_sync_test.go`): 소스를 다시 컴파일해 컨트랙트마다 바인딩의 `Bin`과 비교한다. solc가 붙이는 CBOR 메타데이터(53 바이트)는 빌드 경로에 따라 달라지므로 양쪽에서 지우고 비교한다. 컨트랙트마다 메타데이터가 정확히 하나여야 한다.

---

## 4. 아키텍처 & 패키지 구조

```
cmd/gwemix/          ← 진입점 (main.go, wemixcmd.go, governancedeploy.go)
params/              ← 체인 설정 (config.go, wemix_config.go, protocol_params.go)
consensus/clique/    ← Clique 기반 PoA (Wemix가 위에 wemix admin 레이어를 얹음)
core/                ← blockchain, state_transition, wemix_genesis.go
core/types/          ← 트랜잭션 타입 (feedelegate_dynamic_fee_tx.go 포함)
eth/                 ← 이더리움 백엔드
eth/protocols/eth/   ← wemix_handlers.go (Wemix 메시지 핸들러)
wemix/               ← Wemix 어드민·합의 코디네이션
  admin.go           ← wemixAdmin: 거버넌스 조회, 보상 분배, 멤버십
  etcdutil.go        ← etcd 임베디드 운영 + 마이닝 토큰 (acquireToken, etcdResetWork)
  miner_limit.go     ← 마이너 상태 수집 (electNextMiner)
  sync.go            ← 멤버십 동기화 (loadMiningToken, findConsensusBlock, syncCheck)
  spinlock.go        ← etcd 락 보호용 스핀락
  state_caller.go    ← blockStateCaller: 고정된 블록 상태에서 거버넌스 조회 (Dalgona 보상 계산)
  api/               ← WemixMinerStatus 이벤트 API
  bind/              ← abigen 산출 Go 바인딩 (gen_*_abi.go)
  metclient/         ← 트랜잭션 헬퍼 (tx_params.go, util.go)
  miner/             ← 서명·토큰·빌드 파라미터 함수 변수 (miner.go)
  rewards/           ← 보상 계산 함수 변수 (rewards.go)
  governance-contract/ ← Solidity 소스 + 컴파일 도구 (빌드 비참여)
  scripts/           ← 런타임 자산 (gwemix.sh, config.json.example, genesis-template.json)
```

### 패키지 의존 규칙

- `internal/` 패키지는 이 모듈 내에서만 import 가능
- `wemix/admin.go`는 `wemix/bind`의 거버넌스 Go 바인딩을 의존성으로 사용
- `miner` ↔ `wemix/miner` 사이는 함수 변수(`wemixminer.SignBlockFunc`, `wemixminer.GetBlockBuildParametersFunc`)로 IoC — 직접 import 방지
- `core/types`가 `wemix/miner`를 import한다. 그래서 `types.Header`나 `state.Database`를 받는 훅을 `wemix/miner`에 두면 import 사이클이 난다. 보상 훅이 `wemix/rewards`로 나뉜 이유다 (#210). 헤더·상태 타입을 받는 새 훅도 `wemix/miner`에 넣지 말 것

---

## 5. 핵심 인터페이스

### consensus.Engine

파일: `consensus/consensus.go` — Wemix는 `consensus/clique` 위에 `wemix` admin 패키지가 보조 레이어를 얹는 구조.

```go
type Engine interface {
    Author(header *types.Header) (common.Address, error)
    VerifyHeader(chain ChainHeaderReader, header *types.Header, seal bool) error
    VerifyHeaders(...)
    VerifyUncles(chain ChainReader, block *types.Block) error
    Prepare(chain ChainHeaderReader, header *types.Header) error
    Finalize(...) // 보상 분배 적용 지점
    FinalizeAndAssemble(...) (*types.Block, []*types.Receipt, error)
    Seal(chain ChainHeaderReader, block *types.Block, results chan<- *types.Block, stop <-chan struct{}) error
    SealHash(header *types.Header) common.Hash
    CalcDifficulty(...)
    APIs(chain ChainHeaderReader) []rpc.API
    Close() error
}
```

### Wemix 마이너 IoC

파일: `wemix/admin.go:1594 init()` (패키지 초기화 시점에 함수 변수 주입)

```go
wemixminer.SignBlockFunc            = signBlock
wemixminer.GetBlockBuildParametersFunc = getBlockBuildParameters
wemixminer.AcquireMiningTokenFunc  = acquireMiningToken
wemixminer.ReleaseMiningTokenFunc  = releaseMiningToken
wemixminer.AbandonMiningTokenFunc  = abandonMiningToken  // 블록 없이 토큰 반환
// + AmPartnerFunc, VerifyBlockSigFunc, HasMiningTokenFunc, NodeNameForPeerIDFunc 등

wemixrewards.CalculateRewardsFunc  = calculateRewards    // wemix/rewards (consensus/ethash가 호출)
```

`wemixminer` 변수들은 `wemix/miner/miner.go`에서 export되며, 표준 `miner` 패키지가 이를 통해 Wemix 정책에 접근한다.

### Wemix Admin API (RPC)

`wemix/admin.go`는 다수의 RPC 메서드를 노출한다 (`eth_call`이 아닌 `admin_*` / `wemix_*` 네임스페이스). 대표:

- 멤버 노드 목록 / 상태 (`getMiners`, `getMinerStatus`)
- 거버넌스 컨트랙트 조회 wrapper
- etcd 클러스터 가입/탈퇴 액션

수정 시 RPC 시그니처가 외부 모니터링 도구와 호환되어야 함 — breaking change 금지.

---

## 6. 테스트

### 테스트 실행

```bash
make test         # 전체 테스트
make test-short   # 빠른 단위 테스트
```

### 주요 테스트 위치

Wemix 고유 코드 (수정 시 필수 실행):

| 파일 | 커버 대상 |
|------|-----------|
| `wemix/rewards_test.go` | `distributeRewards` 4-way 분배, 보상 검증, Brioche halving (`TestDistributeRewards`, `TestRewardValidation`, `TestBriocheHardFork`) |
| `wemix/etcd_test.go` | 임베디드 etcd 위 `etcdResetWork` CAS 동작 (`TestEtcdResetWork_*` 5종), 토큰 반환 시 자기 값만 지우기 (`TestAbandonMiningToken_*` 2종) |
| `wemix/admin_test.go` | `getMiners`가 검증자당 응답 하나만 세는지 (`TestGetMiners_DuplicateResponses`, §15), 초기화 전 호출 (`TestInfo_BeforeContractsLoaded`, `TestAddPeer_BeforeNodeInfoLoaded`, §12) |
| `wemix/getminers_rtt_race_test.go` | `rttFromFeed`가 복사본에 `RttMs`를 쓰는지 (`TestRttFromFeedReturnsCopy`, `-race`로 `TestGetMinersRttDoesNotRaceFeed`, §15) |
| `wemix/offline_admin_test.go` | 오프라인 admin과 admin 없는 보상·서명 검증 (`TestStartOfflineAdmin`, `TestOfflineChainAPI`, `TestVerifyBlockSigWithoutAdmin`, `TestCalculateRewardsWithoutAdmin`, §17) |
| `wemix/state_caller_test.go` | Dalgona의 부모 상태 보상 조회 — `eth_call` 결과와 일치, 포크 게이트, 상태 읽기 실패 전파, 가스 상한 (10개, §9). `httptest` 서버를 띄우므로 로컬 포트를 열 수 없는 샌드박스에서는 실패한다 |
| `wemix/sync_regression_test.go` | StatusEx 위조 / `wemixWorkKey` 오염 공격 체인의 pre-fix 재현 ↔ post-fix 방어 쌍 (§15) |
| `wemix/api/api_test.go` | `WemixMinerStatus.Clone()` nil-safe 복사 |
| `core/types/transaction_test.go` | Fee Delegation — `TestRecoverFeePayer`, `TestAsMessageFeeDelegation`, `TestSetSenderTxAccessListPreserved` |
| `core/tx_pool_feedelegation_test.go` | Fee Delegation 강등·eviction — `TestFeeDelegationDemoteRequeuesFollowingTxs`, `TestFeeDelegationEvictEmptiedQueue` (§10) |
| `core/types/wemix_txex_test.go`, `eth/protocols/eth/wemix_txex_sender_test.go` | `TransactionsEx` sender를 서명에서 복구 — `TestTxExs2TxsDropsAdvertisedSender`, `TestTransactionsExIgnoresAdvertisedSender` (§15) |
| `eth/protocols/eth/handler_test.go` | 15 MiB 메시지 상한에서 큰 receipts 응답 수용 — `TestLargeReceiptsResponse{66,68}` (§12) |
| `core/block_validator_test.go` | EIP-7934 블록 크기 상한 수신 경로 — `TestValidateBodyBlockOversized` (§12) |
| `miner/worker_test.go` | 블록 크기 상한 생성 경로 `TestCommitTransactions[Simple]BlockSizeLimit`, 타임스탬프 하한 `TestTimeItTimestampLowerBound`, `TestTimeItNotOlderThanParentFromDalgona`, 멈춘 워커의 토큰 획득 생략 `TestSkipMiningTokenAcquisitionWhenWorkerStopped`, coinbase 레이스 `TestCommitWorkCoinbaseRace`, 프리페처 누수 `TestCommitWorkPrefetcherCleanup` (§12) |
| `miner/worker_wemix_mining_abandon_test.go` | 블록 없이 끝난 `commitWork`의 토큰 반환 — `TestCommitWorkGivesBackMiningTokenWithoutBlock` (§12) |
| `eth/ethconfig/config_rpcgascap_test.go` | `RPCGasCap` 기본값 하한 `TestDefaultRPCGasCap` (§18) |
| `eth/fetcher/tx_fetcher_cap_test.go` | 피어별 공지 상한 자르기 `TestTransactionFetcherAnnounceCapTruncation` (§18) |
| `eth/protocols/eth/handler_zero_amount_test.go`, `core/rawdb/accessors_chain_test.go`, `p2p/peer_ping_bound_test.go` | 헤더 0개 요청, freezer 읽기 버퍼 상한, ping 고루틴 상한 (§15) |
| `cmd/gwemix/*_test.go` | CLI / 제네시스 / `governancedeploy` / `import` PoA 제한 검증 (9개) |
| `params/config_test.go` | 하드포크 순서·호환성, `BriocheConfig.Validate` (§11) |
| `params/wemix_dalgona_test.go` | Dalgona 게이팅·호환성, ProvisionalWBFT와의 독립성, 두 네트워크의 미설정 확인 (§9) |
| `params/wemix_brioche_test.go`, `core/genesis_brioche_compat_test.go`, `core/genesis_test.go` | Brioche 설정 검증과 보상 값 변경 감지 (§11) |
| `consensus/ethash/consensus_spoa_test.go`, `core/spoa_timestamp_test.go` | SPoA 타임스탬프 하한 — `verifyHeader` 단위와 `InsertChain` 경로 (§9) |
| `core/tx_pool_effective_gastip_test.go`, `consensus/misc/eip1559_wemix_test.go` | remote tx 진입 검사와 base fee 하한 (§18) |
| `eth/gasprice/feehistory_governance_test.go`, `eth/gasprice/feehistory_test.go` | `eth_feeHistory`의 거버넌스 조회 횟수, reorg 처리, 백분위 상한 (§18) |
| `*/wemix_croissant_test.go` (`params`, `core`, `core/vm`, `core/state`), `core/vm/opcodes_test.go` | Croissant EIP 3건의 포크 전후 동작, `IsPush` (§9) |

빌드 의존성 밖 (별도 실행):

- `wemix/bind/backends/wemix_simulated_test.go` — 거버넌스 시뮬레이션 백엔드
- `wemix/governance-contract/test/gov_test.go` — GovImp 거버넌스 시나리오. `TestGov`, `TestGov_IndexCorruptionAfterRemoveMember`, `TestW1G01`~`TestW1G04` 계열(CertiK W1G 대응), `TestW1G_LegacyUpgrade_FullLifecycle`
- `wemix/governance-contract/test/gov_bind_test.go` — abigen 바인딩 정합성
- `wemix/governance-contract/test/bind_sync_test.go` — `TestBindingsMatchSources`. 바인딩 `Bin`이 소스 재컴파일 결과와 같은지 (§3). solc 다운로드와 v4.9.6 서브모듈이 필요하다
- `core/vm/runtime/wemix_croissant_test.go` — PUSH0 실행, CREATE/CREATE2 initcode 상한, random 값 없는 `DIFFICULTY` (§9)
- `ethdb/rocksdb/rocksdb_iterator_next_test.go`, `rocksdb_test.go` — `rocksdb` 태그 전용. CI에서 돌지 않는다 (§2)

> **red→green 픽스처**: `wemix/governance-contract/contracts/mock/GovImpLegacy.sol`, `GovImpPreMarker.sol`은 **취약했던 시점의 구현을 그대로 보존한 테스트 픽스처**다. 최신 GovImp에 맞춰 "고치면" 회귀 테스트가 무의미해지므로 수정 금지.

geth 원본 테스트 중 자주 걸리는 것: `core/blockchain_test.go`, `core/state_processor_test.go`, `core/tx_pool_test.go`, `eth/protocols/eth/handler_test.go`.

전체 목록: `.claude/docs/BUILD_SOURCE_FILES.md` §3 (86개 패키지 / 328개 테스트 파일).

### CI 분기

PR이 `dev`/`master`로 향할 때 GitHub Actions에서 `make gwemix && make test-short && make lint`를 실행한다 (`.github/workflows/` 참조).

---

## 7. 린팅 & 포맷팅

설정 파일: `.golangci.yml`

### 활성화된 주요 린터

| 린터 | 역할 |
|------|------|
| goimports | import 순서 포맷팅 |
| govet | go vet 검사 |
| staticcheck | 정적 분석 |
| unused | 미사용 식별자 검출 |
| misspell | 오탈자 |
| revive | 수신자 명명 등 |
| copyloopvar | Go 1.22+ loop var 이슈 (Go 1.19에서는 일부 비활성) |

### 린트 제외 경로

- `core/genesis_alloc.go`, `core/wemix_genesis.go` (대형 생성 파일)
- `crypto/bn256/cloudflare/` (서드파티 코드)
- `wemix/bind/gen_*_abi.go` (abigen 생성물)

### 린트 실행

```bash
make lint
# 또는 변경 라인만:
golangci-lint run --new-from-rev=origin/dev ./...
```

---

## 8. 거버넌스 컨트랙트

### 도메인 키 (`wemix/bind/const.go`)

| Domain 상수 | 컨트랙트 | 역할 |
|-------------|----------|------|
| `Registry` | Registry | 모든 도메인↔주소 매핑 보유 (소유주: 거버넌스 owner) |
| `GovernanceContract` (`DOMAIN_Gov`) | `GovImp` *(또는 `TestnetGovImp`)* | 멤버 등록/투표/실행, EnvStorage 변경 위임 |
| `Staking` | `StakingImp` | 스테이킹/언스테이킹, 락업/슬래시 |
| `BallotStorage` | `BallotStorageImp` | 투표·발의 영구 저장소 |
| `EnvStorage` | `EnvStorageImp` | 체인 파라미터 (블록 보상, baseFee 한도, gas limit 등) |
| `NCPExit` | `NCPExitImp` | NCP(노드 운영 사업자) 퇴출 처리 |
| `StakingReward` | (지갑/EOA) | 스테이킹 리워드 풀 |
| `Ecosystem` | (지갑/EOA) | 생태계 보상 풀 |
| `Maintenance` | (지갑/EOA) | 운영 비용 풀 |
| `FeeCollector` | (지갑/EOA) | 트랜잭션 수수료 수집 풀 |

### 업그레이드 모델

대부분의 거버넌스 컨트랙트는 **UUPSUpgradeable** 패턴 (`@openzeppelin/contracts/proxy/utils/UUPSUpgradeable.sol`)을 사용한다:

- 프록시(`Gov.sol`, `Staking.sol`, ...) ↔ 구현(`GovImp.sol`, `StakingImp.sol`, ...) 분리
- Registry는 프록시 주소만 보관 (구현이 바뀌어도 도메인 매핑은 불변)
- `upgradeTo(newImpl)` 호출은 거버넌스 투표 통과 후 GovImp가 실행

### 컨트랙트 재컴파일 / 바인딩 재생성

```bash
cd wemix/governance-contract
git submodule update --init contracts/openzeppelin/v4.9.6/contracts contracts/openzeppelin/v4.9.6/contracts-upgradeable

# solc 0.8.6은 compile 패키지가 처음 쓸 때 받아 온다 (solcdownloader.GetSolcBin)
cd contracts && go run .    # wemix/bind/gen_*_abi.go 재생성 (go generate ./wemix/bind/ 과 같다)

# 바인딩이 소스와 맞는지 확인
cd .. && go test ./test/ -run TestBindingsMatchSources
```

> **주의**: 컨트랙트 변경 시 다음을 모두 갱신해야 한다:
> 1. `wemix/governance-contract/contracts/*.sol` (소스)
> 2. `wemix/bind/gen_*_abi.go` (Go 바인딩 — 자동 생성)
> 3. 제네시스 alloc 안의 컨트랙트 바이트코드 (생성기로 갱신 필요)
> 4. 마이그레이션 / 거버넌스 투표 시나리오 (운영자 공지)

---

## 9. 하드포크 추가 방법

하드포크를 안전하게 추가하려면 아래 단계를 순서대로 따를 것.

### Step 1: ChainConfig에 필드 추가

파일: `params/config.go`

```go
type ChainConfig struct {
    // ... 기존 필드
    PangyoBlock     *big.Int
    ApplepieBlock   *big.Int
    BriocheBlock    *big.Int
    CroissantBlock  *big.Int  // EIP-3651/3855/3860
    DalgonaBlock    *big.Int  // SPoA 타임스탬프 하한, 부모 상태에서 보상 조회
    ProvisionalWBFTBlock *big.Int  // WBFT 전환. go-wemix는 여기서 멈춘다 (이름과 일정은 임시)
    MyNewForkBlock  *big.Int `json:"myNewForkBlock,omitempty"`  // 추가
}
```

`AllEthashProtocolChanges`, `AllCliqueProtocolChanges`, `TestChainConfig`는 필드 이름 없이 값을 나열한다. 필드를 추가하면 이 세 곳에도 같은 위치에 값(`nil`)을 넣어야 컴파일된다.

### Step 2: 활성화 체크 메서드 추가

```go
func (c *ChainConfig) IsMyNewFork(num *big.Int) bool {
    return isForked(c.MyNewForkBlock, num)
}
```

### Step 3: Rules 구조체 / Rules() 메서드 업데이트

```go
type Rules struct {
    // ... 기존
    IsPangyo, IsApplepie, IsBrioche, IsCroissant, IsDalgona bool
    IsProvisionalWBFT                                       bool
    IsMyNewFork                                             bool
}

func (c *ChainConfig) Rules(num *big.Int, ...) Rules {
    return Rules{
        // ...
        IsMyNewFork: c.IsMyNewFork(num),
    }
}
```

### Step 4: `CheckConfigForkOrder` / `CheckCompatible` 등록

```go
// CheckConfigForkOrder의 검증 목록에 순서대로 추가 (이전 포크보다 뒤에)
{name: "myNewForkBlock", block: c.MyNewForkBlock, optional: true},

// CheckCompatible의 비호환 검사
if isForkIncompatible(c.MyNewForkBlock, newcfg.MyNewForkBlock, head) {
    return newCompatError("MyNewFork fork block", c.MyNewForkBlock, newcfg.MyNewForkBlock)
}
```

### Step 5: Mainnet/Testnet 블록 번호 설정

`params/config.go`의 `WemixMainnetChainConfig`, `WemixTestnetChainConfig`에 활성 블록 번호 지정.

### Step 6: 런타임 분기 추가

```go
if config.IsMyNewFork(blockNum) {
    // 새 동작
} else {
    // 기존 동작
}
```

### Step 7: Description() 출력 갱신

`ChainConfig.Description`/`String` 메서드 또는 출력 배너에 새 포크 줄 추가.

### 하드포크 검증 규칙

- `CheckConfigForkOrder`는 첫 줄에서 `nil`을 돌려준다 (`// In wemix, this is not enforced.`). 목록에 포크를 등록해도 **순서는 검사되지 않는다.** 순서는 사람이 확인해야 한다. Croissant와 WBFT 전환 포크 사이 순서 검사도 넣었다가 뺐다. go-wemix는 ProvisionalWBFT에서 멈추므로 그 블록 뒤에 둔 포크는 go-wemix에서 실행될 일이 없다
- `CheckCompatible`은 실제로 동작한다. 노드가 이미 지난 포크 블록을 옮기면 비호환 설정으로 거부한다. Brioche는 블록 번호뿐 아니라 보상 값이 바뀌어도 거부한다 (§11)
- Mainnet과 Testnet의 활성 블록은 독립적이며, Mainnet 활성 시점이 Testnet보다 늦을 수도 있음
- 거버넌스 컨트랙트가 변경되는 포크라면 §8의 재컴파일 + 제네시스 갱신을 동반

### Croissant — Shanghai의 EVM 변경 3건 (v0.11.0, #227, #230)

Croissant는 Ethereum Shanghai 가운데 EVM 실행을 바꾸는 EIP 3건만 가져온다. go-wemix 원문 설명은 `docs/CROISSANT.md`에 있다.

| 항목 | Mainnet | Testnet |
|------|--------:|--------:|
| `CroissantBlock` | 134,004,000 (예상 2027-01-18 11:00:42 KST) | 138,903,600 (예상 2026-12-11 11:00:13 KST) |

예정 시각은 블록 주기 1초를 가정한 값이다. go-wbft도 같은 Croissant 블록을 쓴다. go-wemix가 만든 블록을 다시 실행하기 때문이다.

| EIP | 바뀌는 곳 | 포크 이후 동작 |
|-----|-----------|----------------|
| EIP-3855 PUSH0 | `core/vm/interpreter.go`가 `croissantInstructionSet` 선택 | `0x5f`가 0을 쌓는다 (2 gas). 포크 전에는 invalid opcode |
| EIP-3860 initcode | `jump_table.go`의 `gasCreateEip3860`/`gasCreate2Eip3860`, `core.IntrinsicGas(..., isEIP3860)`, `core.CheckInitCodeSize` | initcode 32 바이트 워드마다 2 gas. `MaxInitCodeSize`(= 2 × `MaxCodeSize` = 507,904 바이트)를 넘는 생성 tx는 블록에 못 들어가고 `ErrMaxInitCodeSizeExceeded`로 거부된다. CREATE/CREATE2도 같은 상한으로 실패한다 |
| EIP-3651 warm COINBASE | `StateDB.PrepareAccessList(rules, sender, coinbase, ...)` | tx 시작 때 coinbase를 access list에 넣어 첫 접근이 2,600 대신 100 gas |

EIP-4895(출금)는 비컨 체인이 없어서 가져오지 않았다. EIP-6049는 동작 변경이 없다.

**go-ethereum과 다르게 둔 것**

- **명령어 표는 london 위에 만든다.** go-ethereum의 Shanghai 표는 merge 표 위에 있고 거기서 `0x44`는 `PREVRANDAO`다. go-wemix는 merge를 거치지 않았고 PoA 헤더의 난이도는 1이라 블록 컨텍스트에 random 값이 없다. merge 표를 쓰면 `0x44` 실행이 nil을 역참조해 노드가 죽는다. london 위에 만들면 `0x44`는 `DIFFICULTY`로 남아 1을 돌려준다. `interpreter.go`는 `IsCroissant`를 `IsMerge`보다 먼저 검사한다. 회귀 테스트: `TestCroissantKeepsLondonOpcodes`, `TestCroissantDifficultyOpcode`
- **`PrepareAccessList` 이름을 유지한다.** go-ethereum은 이 함수를 `Prepare`로 바꿨다. go-wemix에는 다른 일을 하는 `Prepare(thash, ti)`가 이미 있어서, 이름을 바꾸면 miner·tracer·state processor까지 고쳐야 한다. 인자에 `rules`와 `coinbase`만 더했다

**같이 들어온 수정**

- txpool과 light txpool도 `CheckInitCodeSize`로 initcode 상한을 검사한다. 포크 플래그는 다음 블록 번호로 계산한다 (`pool.croissant = IsCroissant(next)`). light pool에는 크기 검사가 아예 없었다. 메인 pool은 `txMaxSize`가 `MaxInitCodeSize`보다 작아서 지금은 크기 검사가 먼저 걸린다
- `OpCode.IsPush`가 `PUSH0`도 push로 센다 (go-ethereum#28520). JS tracer의 `op.isPush()`가 PUSH0에서 false를 돌려주던 문제다. push 인자 크기는 `op - PUSH0`으로 계산한다
- 동적 gas 계산이 실패하면 원인을 `ErrOutOfGas`로 감싸 돌려준다 (go-ethereum#29354). `eth_estimateGas`와 simulated backend는 `errors.Is(err, ErrOutOfGas)`로 판정한다
- `commitEx`는 `env.till`이 nil이면 블록 시각까지 기다리지 않는다. PoW 워커가 uncle 경로로 들어오면 `till`이 nil이라 역참조에서 panic했다

**genesis 키의 의미가 바뀌었다.** v0.10.15까지 `croissantBlock`은 WBFT 전환이었다. 버전별 의미는 아래 ProvisionalWBFT 절의 표에 있다.

**컨트랙트 개발자 주의**: 포크 전에는 `evmVersion`을 paris 이하로 컴파일한다. solc 0.8.20 이상의 기본값(shanghai 이상)은 PUSH0을 내보내 `invalid opcode`로 실패한다. 포크 뒤에는 shanghai까지 된다. cancun 이상의 `TLOAD`/`TSTORE`/`MCOPY`는 없다.

회귀 테스트: `params/wemix_croissant_test.go`, `core/wemix_croissant_test.go`, `core/vm/wemix_croissant_test.go`, `core/vm/runtime/wemix_croissant_test.go`, `core/state/wemix_croissant_test.go`, `core/vm/opcodes_test.go`

```sh
go test -run 'Croissant|EIP3855|EIP3860|EIP3651|MaxInitCode|PrepareAccessList' \
  ./params/ ./core/ ./core/state/ ./core/vm/...
```

### Dalgona — 독립적인 수정 묶음 (#231, #232, #210)

Dalgona는 서로 관련 없는 수정을 같은 블록에서 켜는 포크다. go-wemix 원문 설명은 `docs/DALGONA.md`에 있다. `DalgonaBlock`은 Mainnet과 Testnet 모두 nil이라 운영 네트워크의 동작은 아직 바뀌지 않는다. 블록 유효성 규칙이 바뀌는 포크이므로, 활성 블록 전에 모든 노드가 이 코드를 포함한 바이너리로 올라가 있어야 한다.

> **SPoA**는 go-wemix 코드와 문서가 PoA 모드(`!wemixminer.IsPoW()`)의 합의를 부르는 이름이다.

**1. 타임스탬프 하한** (#232, `consensus/ethash/consensus.go: verifyHeader`)

| 조건 | 포크 전 | Dalgona부터 |
|------|---------|-------------|
| 부모보다 늦거나 같은 시각 | 허용 | 허용 |
| 부모보다 이른 시각 | 허용 | `errOlderBlockTime`으로 거부 |
| 노드 시계보다 15초 넘게 앞선 시각 | `ErrFutureBlock` | `ErrFutureBlock` |

- 예전 검사는 `IsPoW()`일 때만 걸려서 SPoA는 부모보다 이른 블록도 받았다. `block.timestamp`가 뒤로 가지 않는다고 가정한 컨트랙트가 잘못 동작할 수 있다.
- 같은 시각은 계속 허용한다. 일정이 밀린 생산자는 같은 초에 블록 여러 개를 만들어 따라잡는다. PoW처럼 `<=`로 바꾸지 말 것.
- **포크 게이트를 빼지 말 것.** 기존 체인에 부모보다 이른 SPoA 블록이 6,448개 있다. 항상 검사하면 새 노드가 동기화하지 못한다.
- 생산 쪽은 `timeIt`이 이미 부모 시각을 하한으로 쓰므로 바뀌지 않았다 (§12).
- 회귀 테스트: `TestVerifyHeaderSPoATimestampLowerBound`, `TestVerifyHeadersSPoATimestampAcrossDalgona`, `TestInsertChainSPoATimestampFromDalgona`, `TestTimeItNotOlderThanParentFromDalgona`

**2. 보상 파라미터를 부모 상태에서 조회** (#210, `wemix/admin.go: calculateRewards`)

| 항목 | 포크 전 (`calculateRewardsLegacy`) | Dalgona부터 (`calculateRewardsFromParent`) |
|------|-------------------------------------|---------------------------------------------|
| 조회 방법 | 노드 자신의 RPC로 `eth_call` | `blockStateCaller`(`wemix/state_caller.go`)가 EVM `StaticCall` 실행 |
| 조회 블록 | canonical 체인의 `번호 - 1` | 실제 부모 (`header.ParentHash`) |
| 프록시 주소 조회 | latest 블록 | 부모 블록 |
| 가스 상한 | `RPCGasCap` | 부모 헤더의 `GasLimit` |
| 실패 처리 | 모든 에러가 `ErrNotInitialized` | 거버넌스 미초기화·revert·가스 부족만 `ErrNotInitialized`. 부모 헤더 없음, 상태 읽기 실패는 에러 그대로 |

블록을 처리하는 도중에 자기 RPC를 다시 호출하던 구조를 없앤 수정이다. 헤더 조회나 타임아웃 때문에 보상 계산이 실패하지 않고, 사이드 체인 블록도 자기 부모를 기준으로 계산한다. 읽는 항목과 분배 공식은 같다.

- **경로는 처리 중인 블록 번호로 고른다.** 노드의 head가 아니다. 포크 뒤에 새 노드가 옛 블록을 동기화할 때도 legacy 경로를 타야 하므로, 포크가 지나도 legacy 경로를 지우지 말 것.
- **상태 읽기 실패를 `ErrNotInitialized`로 바꾸지 말 것.** `accumulateRewards`는 `ErrNotInitialized`를 받으면 수수료만 coinbase에 준다. DB 읽기 실패가 여기로 새면 노드가 다른 상태 루트를 계산한다. `GetRegistryByOwner`처럼 안쪽에서 에러를 삼키는 조회가 있어서, `calculateRewardsFromParent`는 끝난 뒤 `caller.state.Error()`를 한 번 더 본다.
- **블록 자신의 `StateDB`를 넘기지 말 것.** 훅은 `state.Database`만 받아 부모 루트로 상태를 새로 연다. 그래서 그 블록에 든 트랜잭션이 자기 보상 파라미터를 바꾸지 못한다.
- **`ChainHeaderReader.GetHeader`가 부모를 돌려줘야 한다.** nil을 돌려주는 구현이면 Dalgona 블록에서 `ErrUnknownAncestor`가 난다. `core/chain_makers.go: fakeChainReader`가 이때 부모와 생성 중인 블록을 돌려주도록 채워졌다 (`TestFakeChainReader`).
- 보상 계산 밖의 거버넌스 조회(`getBlockBuildParameters`, `verifyBlockSig` 등)는 지금도 RPC를 쓴다.
- 회귀 테스트: `wemix/state_caller_test.go` (`TestCalculateRewardsDalgonaGate`, `TestCalculateRewardsMatchesEthCall`, `TestCalculateRewardsStateReadErrorAndEarlyAbort`, `TestInsertChainParentStateReadError` 등 10개)

```sh
go test -run 'Dalgona|SPoA|FakeChainReader|BlockStateCaller|CalculateRewards|ParentState' \
  ./params/ ./consensus/ethash/ ./core/ ./miner/ ./wemix/
```

### ProvisionalWBFT — WBFT 합의 전환 (#231)

WBFT 전환은 `ProvisionalWBFTBlock`(`provisionalWbftBlock`)이 켠다. 일정과 최종 포크 이름이 정해지지 않아 임시 이름을 쓴다. 두 네트워크 모두 nil이다. go-wemix는 이 블록부터 `commitWork`에서 채굴하지 않고 `verifyHeader`에서 헤더를 거부한다. 그 뒤는 go-wbft가 맡는다. Dalgona와는 독립이다 (`TestDalgonaIndependentOfProvisionalWBFT`).

**같은 genesis 키가 버전마다 다른 일을 한다.**

| 버전 | `croissantBlock` | `dalgonaBlock` | `provisionalWbftBlock` |
|------|------------------|----------------|------------------------|
| v0.10.15까지 | WBFT 전환 | 모르는 키 (무시) | 모르는 키 (무시) |
| v0.11.0 릴리스 (`w0.11.0` 태그) | EIP 3건 | WBFT 전환 | 모르는 키 (무시) |
| 현재 `dev` | EIP 3건 | 타임스탬프 하한, 보상 조회 | WBFT 전환 |

- genesis `config`의 모르는 키는 무시되고 에러도 나지 않는다. 옛 키로 쓴 사설망 genesis는 go-wemix를 멈추지 않고 지금 그 이름의 포크를 켠다. WBFT 전환이 목적이면 키를 `provisionalWbftBlock`으로 바꾼다.
- `dev`의 `params/version.go`도 아직 `0.11.0-stable`이다. 버전 문자열만으로는 두 번째 줄과 세 번째 줄을 구분하지 못하므로 커밋을 확인한다.
- `wemix/scripts/genesis-template.json`은 `croissantBlock: 0`, `dalgonaBlock: 0`, `provisionalWbftBlock: 100`이다. 템플릿으로 만든 사설망을 99번 블록 뒤로도 돌리려면 마지막 키를 바꾸거나 지운다.

---

## 10. Fee Delegation 트랜잭션

### 개요

파일: `core/types/feedelegate_dynamic_fee_tx.go`

트랜잭션 타입 **`0x16` (`FeeDelegateDynamicFeeTxType = 22`)**. Sender 대신 별도의 FeePayer가 가스비를 지불하는 **이중 서명 트랜잭션**.

> **하드포크 게이팅**: `Applepie` 이후에만 활성화 (`core/state_transition.go` / `core/txpool` 검증 지점).

### 구조

```go
type FeeDelegateDynamicFeeTx struct {
    SenderTx DynamicFeeTx     // Sender의 원본 트랜잭션 (EIP-1559)
    FeePayer *common.Address  // 가스비 지불자 주소
    FV       *big.Int         // FeePayer 서명 V
    FR       *big.Int         // FeePayer 서명 R
    FS       *big.Int         // FeePayer 서명 S
}
```

### 이중 서명 모델

```
1단계: Sender가 SenderTx(DynamicFeeTx) 서명 → SenderTx.V/R/S에 저장
2단계: FeePayer가 [SenderTx 전체 + FeePayer 주소]에 대해 서명 → FV/FR/FS에 저장
```

### FeePayer 검증 단일 진입점 — `RecoverFeePayer`

FeePayer 검증 로직은 여러 곳에 흩어져 있었으나 현재는 **`core/types/transaction_signing.go`의 `RecoverFeePayer` 하나로 통합**되어 있다.

```go
// core/types/transaction_signing.go
var (
    ErrFeePayerNotSet  = errors.New("fee delegation: feePayer not set")   // FeePayer 필드가 nil
    ErrInvalidFeePayer = errors.New("fee delegation: invalid feePayer")   // FV/FR/FS 복구 결과 불일치
)

// FV/FR/FS에서 주소를 복구하고, 선언된 FeePayer 주소와 일치하는지 검증한다.
func RecoverFeePayer(chainID *big.Int, tx *Transaction) (common.Address, error)
```

호출 지점:

| 위치 | 역할 |
|------|------|
| `core/types/transaction.go: AsMessage()` | `tx.Type() == FeeDelegateDynamicFeeTxType`일 때 **항상** 검증 후 `msg.feePayer` 설정. 실패 시 에러 반환 |
| `core/tx_pool.go: validateTx()` | txpool 진입 검증 + FeePayer 잔액 확인 |
| `light/txpool.go: validateTx()` | 라이트 클라이언트 동일 검증 |

> **중요 — 검증 위치 변경**: 예전에는 `internal/ethapi/api.go: SubmitTransaction()`이 RPC 경계에서 FeePayer nil/서명을 따로 검사했다. 이 중복 검사는 제거되었고, 검증은 txpool과 `AsMessage`로 일원화되었다. **RPC 레이어에 FeePayer 검증을 되살리지 말 것** — 중복 검증이고, P2P로 들어온 tx는 어차피 RPC를 거치지 않으므로 실효도 없다.
>
> `AsMessage`의 검사는 `tx.FeePayer() != nil` 여부가 아니라 **트랜잭션 타입**으로 분기한다. 타입이 fee-delegated인데 FeePayer가 없으면 조용히 넘어가지 않고 `ErrFeePayerNotSet`으로 실패해야 한다.

### `SetSenderTx`의 AccessList 사전 할당

```go
// core/types/feedelegate_dynamic_fee_tx.go
tx.SenderTx.AccessList = make(AccessList, len(senderTx.AccessList))  // ← 필수
copy(tx.SenderTx.AccessList, senderTx.AccessList)
```

`copy`는 목적지 슬라이스 길이만큼만 복사한다. 제로값 초기화된 `SenderTx`의 `AccessList`는 nil(len 0)이므로 `make` 없이 `copy`하면 **엔트리가 전부 유실되고 sender 서명 복구가 실패**한다. RPC 조립 경로에서 재현되며, 회귀 테스트는 `TestSetSenderTxAccessListPreserved`.

### txpool 강등 — 후속 tx를 버려두지 않는다 (#201)

`core/tx_pool.go: demoteUnexecutables`는 수수료 대납자가 더는 `FeePayerCost`를 낼 수 없는 pending tx를 뺀다. 판정은 `feePayerUnpayable(tx)` 하나로 모였다.

- pending 리스트는 strict라서 `list.Remove`가 같은 sender의 **더 높은 nonce tx까지 함께 빼낸다.** 예전 코드는 이 반환값을 버렸다. 빠진 tx는 `pool.all`에만 남아 승격도 채굴도 되지 않았다.
- 지금은 `Remove`가 돌려준 후속 tx를 `invalids`에 모아 다시 큐에 넣는다. 첫 제거에서 후속이 이미 다 빠지므로 스냅샷 순회는 거기서 `break`한다.
- 후속 tx 중 대납자가 역시 못 내는 것은 큐에 넣지 않고 버린다. 넣어 두면 큐에 그런 tx만 남는 순간이 생긴다. 그때 eviction tick이 돌면 대납자 검사로 큐가 비고, 뒤이은 lifetime 검사가 지워진 `queue[addr]`를 읽어 pool 루프가 panic한다.
- 같은 panic을 막는 두 번째 가드가 `TxPool.loop`의 eviction 경로에 있다. 대납자 검사 뒤 `pool.queue[addr] == nil`이면 그 계정을 건너뛴다. 큐가 어떤 경로로 비든 막아 주므로 빼지 말 것.
- 회귀 테스트: `TestFeeDelegationDemoteRequeuesFollowingTxs`, `TestFeeDelegationEvictEmptiedQueue` (`core/tx_pool_feedelegation_test.go`)

### 수정 시 주의사항

| 영역 | 주의 |
|------|------|
| `setSignatureValues(chainID, v, r, s)` | **FeePayer 서명**에 적용됨 (sender 아님) |
| `rawSignatureValues()` | **Sender 서명** (SenderTx.V/R/S)을 반환 |
| `rawFeePayerSignatureValues()` | **FeePayer 서명** (FV/FR/FS)을 반환 |
| 가스 가격 계산 | Sender의 `GasFeeCap/GasTipCap` 사용 (FeePayer 값 없음) |
| 트랜잭션 검증 | Sender + FeePayer 두 서명 모두 검증 필요 |
| txpool 진입 검증 | `Applepie` 활성 전 거부 |

### 관련 파일

| 파일 | 역할 |
|------|------|
| `core/types/feedelegate_dynamic_fee_tx.go` | 트랜잭션 타입 정의, `SetSenderTx` |
| `core/types/transaction.go:48` | `FeeDelegateDynamicFeeTxType = 22` 상수 |
| `core/types/transaction.go: AsMessage()` | 타입 기반 FeePayer 검증 진입점 |
| `core/types/transaction_signing.go` | Sender/FeePayer 서명 처리, **`RecoverFeePayer`**, `ErrFeePayerNotSet`, `ErrInvalidFeePayer` |
| `core/state_transition.go` | FeePayer 잔액 차감 처리 |
| `core/error.go` | `ErrFeePayerInsufficientFunds` *(`ErrInvalidFeePayer`는 `core/types`로 이동)* |
| `internal/ethapi/api.go` | `SignRawFeeDelegateTransaction()` 등 RPC *(FeePayer 검증은 제거됨)* |
| `internal/ethapi/transaction_args.go` | `FeePayer`, `FV/FR/FS` JSON 필드 |
| `core/tx_pool.go` | Applepie 게이팅 + `RecoverFeePayer` + FeePayer 잔액 검사(`feePayerUnpayable`), 강등 시 후속 tx 재큐잉 |
| `light/txpool.go` | 라이트 클라이언트 측 동일 검증 |
| `core/types/transaction_test.go` | `TestRecoverFeePayer`, `TestAsMessageFeeDelegation`, `TestSetSenderTxAccessListPreserved` |
| `core/tx_pool_feedelegation_test.go` | 강등·eviction 회귀 테스트 |

---

## 11. Brioche 블록 보상 정책

### 개요

파일: `params/config.go` (`BriocheConfig`, `GetBriocheBlockReward`) — Wemix Brioche 하드포크에서 도입된 **반감(halving) 기반 보상 곡선**.

### BriocheConfig 구조

```go
type BriocheConfig struct {
    BlockReward       *big.Int  // 초기 블록 보상 (Wei). 설정 시 defaultReward를 덮어씀
    FirstHalvingBlock *big.Int  // nil → halving 비활성. 이 블록부터 halving 시작
    HalvingPeriod     *big.Int  // 반감 주기 (블록 수)
    FinishRewardBlock *big.Int  // 이 블록 이후 보상 0 (nil → 무한 지속)
    HalvingTimes      uint64    // 최대 반감 횟수 (0 → halving 없음)
    HalvingRate       uint32    // 반감 비율 (% — 50이면 절반, 100이면 무반감, >100이면 증가)
}
```

### 보상 계산 흐름 (`GetBriocheBlockReward` → `calcHalvedReward`)

```
0. blockReward = BlockReward (설정 시) 아니면 defaultReward
1. FinishRewardBlock != nil && num >= FinishRewardBlock  → 0
2. FirstHalvingBlock/HalvingPeriod 미설정, HalvingTimes == 0,
   또는 num < FirstHalvingBlock                          → blockReward 그대로
3. elapsed = num - FirstHalvingBlock
4. times   = min(1 + elapsed / HalvingPeriod, HalvingTimes)   ← 1부터 시작
5. reward  = blockReward * HalvingRate^times / 100^times
```

> **`times`는 0이 아니라 1부터 시작한다.** `FirstHalvingBlock` 블록 자체가 이미 1차 반감이 적용된 시점이다 (`params/config.go:472`의 `common.Big1 + elapsed/HalvingPeriod`). 보상 곡선을 손으로 검산할 때 흔히 틀리는 지점.

### Mainnet vs Testnet 활성 블록

| 항목 | Mainnet | Testnet |
|------|--------:|--------:|
| `BriocheBlock` | 53,525,500 | 59,414,700 |
| `FirstHalvingBlock` | 53,525,500 | 59,414,700 |
| `BlockReward` | 1e18 | 1e18 |
| `HalvingPeriod` | 63,115,200 | 63,115,200 |
| `HalvingTimes` | 16 | 16 |
| `HalvingRate` | 50 | 50 |
| `FinishRewardBlock` | 2,467,714,000 (≈2101-01-01 KST) | 2,473,258,000 (≈2100-12-01 KST) |

### 설정 검증과 호환성 검사 (#235, #236)

- **`BriocheConfig.Validate`**: `HalvingPeriod`가 0 이하이거나 `BlockReward`가 음수면 에러다. 주기가 0이면 첫 반감 블록에서 0 나눗셈 panic이 나고, 음수면 보상이 조용히 틀린다. 반감이 꺼져 있어도 값이 있으면 검사한다. nil과 `BlockReward` 0은 유효하다.
- **검사 위치**: `core/genesis.go`의 `SetupGenesisBlockWithOverride`와 `Genesis.Commit`. 전자는 `newcfg`를 저장된 설정으로 바꿔 쓰는 경로가 있어서 그 뒤에 한 번 더 검사한다. 이 두 번째 호출을 중복으로 보고 지우지 말 것.
- **`checkCompatible`의 보상 값 비교**: 예전에는 `BriocheBlock` 번호만 비교해서 보상·반감 값이 바뀌어도 몰랐다. 지금은 head가 Brioche 블록에 도달한 뒤 값이 다르면 `"Brioche config"` 비호환으로 보고, 노드가 Brioche 블록 직전까지 되감는다. nil 설정은 빈 설정과 같게 본다 (`briocheConfigEqual`).
- **한계**: `briocheBlock`이 0인 사설망은 되감을 지점도 0이라 에러 없이 새 값이 저장된다. 이런 네트워크에서는 운영 중에 보상 값을 바꾸면 노드가 알려 주지 않는다.
- **`BriocheConfig`에 필드를 추가하면** `briocheConfigEqual`에도 넣고, 허용 범위가 있으면 `Validate`에도 넣는다.
- 회귀 테스트: `TestBriocheConfigValidate`, `TestGenesisCommitBriocheValidation`, `TestSetupGenesisBriocheValidation`, `TestBriocheConfigValueChange`, `TestSetupGenesisBrioche`, `TestSetupGenesisBriocheCustomNetwork`

### 수정 시 주의사항

- **Brioche 활성 전**: `EnvStorageImp.getBlockRewardAmount()` 사용
- **Brioche 활성 후**: `BriocheConfig.GetBriocheBlockReward(defaultReward, num)` 사용
- 호출 분기는 `wemix/admin.go: calculateRewardsWithParams`에 있다 (search: `not brioche chain`). Dalgona 전후 두 조회 경로가 이 함수를 같이 쓴다 (§9)
- 보상 분배 비율 (`getBlockRewardDistributionMethod`)은 EnvStorage가 관리하므로 코드 변경 없이 거버넌스 투표로 조정 가능

---

## 12. Wemix 합의 / 마이닝 토큰

### 합의 개요

Wemix는 **Clique 변형 PoA** + **etcd 마이닝 토큰 락**의 조합으로 단일 라이터를 보장한다:

```
1. Clique 합의: 멤버(authorized signer) 집합과 라운드 로빈 서명자 선출
2. etcd 토큰: 동일 블록 높이에 대해 단일 마이너만 ‘토큰’을 보유 → 중복 블록 생성 방지
3. Governance Contract: 멤버 추가/제거, 보상 분배 비율, 가스 파라미터 등 동적 정책
```

### 마이닝 토큰 흐름

```
miner/worker.go: commitWork()
    ├─ !w.isRunning() → refreshPending 후 반환 (토큰을 잡지 않음)
    └─ wemixminer.AcquireMiningToken(height, parentHash)
         ↓
wemix/sync.go: acquireMiningToken() → miningToken.Store(lck)
    ↓
wemix/etcdutil.go:
   ma.acquireToken(ctx, height, ttl)                     — 토큰 획득 (CAS 기반)
   ma.acquireTokenSync(ctx, height, parentHash, ttl)     — work가 parent와 맞을 때만 획득
   ma.etcdResetWork(token, newWork)                      — 토큰 보유 중일 때만 wemixWorkKey 갱신 (CAS)
   lck.release(ctx)                                      — 토큰 반환
   lck.releaseTokenSync(ctx, height, hash, parentHash)   — work 갱신과 함께 반환

wemix/sync.go: loadMiningToken() / hasMiningToken()       — 보유 토큰 조회
wemix/sync.go: abandonMiningToken()                      — 블록 없이 토큰 반환 (캐시 비우고 자기 값일 때만 etcd 키 삭제)
wemix/spinlock.go: SpinLock — 토큰 임계 영역 보호
```

> v0.10.15에서 토큰 TTL 갱신 함수 `lck.renew()`가 쓰이지 않는 코드로 정리되며 삭제됐다. 같은 정리에서 `lockedPut`, `ttl2`도 사라졌다. 현재 토큰의 수명은 획득 시 정한 `Till`로만 결정된다.

### 마이닝 토큰 획득 게이트 — 멈춘 워커는 토큰을 잡지 않는다

`miner/worker.go: commitWork`는 PoA 모드에서 `AcquireMiningToken`을 부르기 **전에** `w.isRunning()`을 확인한다 (v0.10.15, #192).

- 블록 빌드(`commitEx`)와 `ReleaseMiningToken`은 모두 `isRunning()` 뒤에 있다. 동기화 중처럼 워커가 멈춘 상태에서 토큰을 잡으면 반환할 경로가 없다.
- 반환되지 않은 토큰은 `Till`이 지날 때까지 클러스터 공유 락을 쥐고 있다. 그동안 다른 노드도 블록을 만들지 못해 체인이 멈춘다.
- 이 가드를 `AcquireMiningToken` 뒤로 옮기거나 빼지 말 것. 회귀 테스트: `TestSkipMiningTokenAcquisitionWhenWorkerStopped`

### 마이닝 토큰 반환 — 블록 없이 끝나면 돌려준다 (#203)

`ReleaseMiningToken`은 블록을 봉인한 뒤에만 불린다. 토큰을 잡은 뒤 다른 길로 빠져나가면 토큰이 etcd에 `Till`까지 남았다. 동기화가 시작돼 워커가 멈춘 경우, etherbase가 없는 경우, coinbase·서명·봉인 오류가 그런 길이다. 그동안 클러스터 전체가 그 높이에서 멈춘다.

- `commitWork`는 `AcquireMiningToken`이 성공하면 바로 `defer`를 건다. 함수가 끝날 때 아직 `HasMiningToken()`이면 `AbandonMiningToken()`을 부른다. 정상 봉인 경로는 그 전에 토큰을 반환하므로 defer가 아무 일도 하지 않는다.
- `wemix/sync.go: abandonMiningToken`은 work를 건드리지 않는다. in-memory 토큰을 비운 뒤 `lck.release(ctx)`를 부른다. `release`는 etcd 키가 **아직 자기 토큰 값일 때만** 지운다. 그 사이 다른 노드가 잡은 토큰은 지우지 않는다.
- 토큰이 이미 만료됐거나(`ttl() < 0`) etcd가 멈췄으면 아무 것도 하지 않는다. 호출 타임아웃은 etcd `ReqTimeout`이다.
- 함수 변수 경로: `wemix/miner/miner.go: AbandonMiningTokenFunc` ← `wemix/admin.go: init()`. 주입 전이면 `ErrNotInitialized`.
- 회귀 테스트: `TestCommitWorkGivesBackMiningTokenWithoutBlock`, `TestAbandonMiningToken_DeletesOwnToken`, `TestAbandonMiningToken_KeepsOtherToken`

### 워커 coinbase는 잠금 아래에서 읽는다 (#200)

`setEtherbase`는 `w.mu` 아래에서 `w.coinbase`를 쓰는데 `commitWork`는 잠금 없이 읽었다. `miner_setEtherbase`, `miner_start`, wemixAdmin이 주기적으로 coinbase를 다시 설정하는 경로가 블록 빌드와 겹치면 레이스가 났다. 지금은 `w.etherbase()`가 `RLock` 아래에서 값을 복사하고, `commitWork`는 그 값을 한 번만 읽어 계속 쓴다. 회귀 테스트 `TestCommitWorkCoinbaseRace`는 `-race`로 돌려야 의미가 있다.

### 워커 프리페처 정리 — PoA work는 `commitWork`가 버린다 (#213)

`makeEnv`는 `state.StartPrefetcher("miner")`로 trie 프리페처를 켠다. PoW 경로는 `w.current`를 교체할 때 이전 work를 `discard`한다. PoA 경로는 `commitEx`로 동기 봉인하고 `w.current`에 저장하지 않아서 아무도 프리페처를 멈추지 않았다. 스냅샷이 켜진 노드에서 블록마다 subfetcher 고루틴이 샜다.

- `commitWork`의 `!IsPoW()` 분기 첫 줄에 `defer work.discard()`가 있다. coinbase 조회 실패로 일찍 끝나는 경로도 함께 정리된다.
- 두 개로 나뉘어 있던 `!IsPoW()` 블록은 이때 하나로 합쳐졌다.
- 회귀 테스트: `TestCommitWorkPrefetcherCleanup`. `SnapshotLimit`을 켜야 프리페처가 돌기 때문에 `newTestWorkerBackendWithCache`로 캐시 설정을 넘긴다.

### `syncCheck` — stale work 덮어쓰기 방지 (`wemix/sync.go:260`)

노드가 `SyncIdleThreshold` 동안 진전이 없으면 `syncCheck`가 `wemixWorkKey`를 재설정한다. 이 경로는 잘못 쓰면 **클러스터 전체의 마이닝 타깃을 오염**시키므로 여러 겹의 가드가 걸려 있다. 순서대로:

| 단계 | 가드 | 이유 |
|------|------|------|
| 피어 수집 | `getMiners("", MiningTokenTTL/2)` | 수집 타임아웃이 토큰 TTL보다 짧아야 `etcdResetWork`까지 토큰이 살아 있다. TTL 이상이면 다른 노드가 work를 진행시킨 뒤 stale 값으로 덮어쓴다 |
| 거버넌스 캐시 | `len(nodes) == 0` → abort | 거버넌스 노드 목록이 비면 정족수를 판단할 근거가 없다 |
| work가 앞설 때 | 피어 state 1개라도 `(work.Height, work.Hash)`를 echo하면 catch-up으로 보고 조용히 종료 | 동기화 중에는 `HeaderByHash(work.Hash)`가 항상 NotFound라 reachability 게이트만 쓰면 매 사이클 오탐 로그가 발생 |
| 합의 블록 도달성 | `HeaderByHash(consensusHash)` 실패 → abort | 로컬 체인에 없는 해시를 쓰면 모든 검증자의 `acquireTokenSync`가 `ErrInvalidWork`로 영구 실패 |
| 해시/높이 정합 | `peerHeader.Number != consensusHeight` → abort | 실제 해시 + 가짜 높이 조합(정족수 조작)이 도달성 검사와 회귀 가드 사이를 빠져나가는 구멍을 막음 |
| 높이 역행 | `consensusHeight < header.Number` → abort | 오래된(여전히 canonical인) 해시를 echo해 마이닝 타깃을 뒤로 밀어버리는 공격 차단 |
| 최종 기록 | `admin.etcdResetWork(token, newWork)` | 토큰을 여전히 보유 중일 때만 CAS로 기록. 만료됐으면 `ErrInvalidToken`으로 거부 |

> **획득과 `etcdResetWork` 사이에서 토큰의 `Till`을 바꾸지 말 것.** `etcdResetWork`는 in-memory 토큰을 직렬화한 값과 etcd에 저장된 값을 `Compare`한다. 그 사이에 `Till`을 갱신하면 두 값이 어긋나 CAS가 항상 실패한다. 예전에는 `renew()`가 이 일을 했다. 함수는 v0.10.15에서 삭제됐지만 `wemix/sync.go:457-458`의 WARNING 주석은 여전히 `renew()`를 언급한다. TTL 갱신 기능을 다시 넣는다면 이 제약을 지켜야 한다.
>
> v0.10.15부터 `syncCheck`는 성공 경로에서 `nil`을 반환하고 `Info` 레벨로 로그를 남긴다. 예전에는 성공해도 `log.Error`를 찍었다. `wemixWorkKey` 값이 JSON으로 풀리지 않으면 에러 원인을 함께 로그에 남기고 work를 `nil`로 취급한다.

### 블록 빌드 파라미터

`wemix/admin.go:getBlockBuildParameters(height)`가 EnvStorage에서 다음을 가져와 마이너에 주입:

- `blockInterval` (밀리초)
- `maxBaseFee`, `gasLimit`
- `baseFeeMaxChangeRate`, `gasTargetPercentage`

### 블록 타임스탬프 하한 (`miner/worker.go:1522 timeIt`)

`timeIt`은 현재 시각(초)을 헤더 `Time`으로 쓰되, 부모 블록 시각보다 작아지지 않게 하한을 건다.

```go
timestamp = uint64(nowInSeconds)
if timestamp < parent.Time() {
    timestamp = parent.Time()
}
```

v0.10.14까지는 `parent.Number()`와 비교하는 버그가 있었다 (#189). 블록 번호는 초 단위 시각보다 훨씬 작아서 하한이 사실상 걸리지 않았다. 시계가 뒤로 간 노드는 부모보다 이른 타임스탬프를 고를 수 있었다. 회귀 테스트: `TestTimeItTimestampLowerBound`

Dalgona부터는 검증 쪽에도 같은 하한이 있다 (§9). 이 하한을 빼면 직접 만든 블록을 `verifyHeader`가 거부한다. 두 규칙이 맞는지는 `TestTimeItNotOlderThanParentFromDalgona`가 확인한다.

블록이 모자라 서둘러야 할 때(`offset == -1`)는 같은 초에 블록이 몰리지 않도록 빌드 마감을 다음 초 경계로 미룬다.

### 블록 크기 상한 — EIP-7934 (v0.10.15, #196)

RLP 인코딩한 블록 크기는 `params.MaxBlockSize` = 8,388,608 바이트(8 MiB)를 넘을 수 없다. **하드포크 게이트가 없다.** 동기화로 받는 과거 블록을 포함해 모든 블록에 항상 적용된다.

| 경로 | 위치 | 동작 |
|------|------|------|
| 수신 | `core/block_validator.go: ValidateBody` | 맨 앞에서 `block.Size() > MaxBlockSize`이면 `ErrBlockOversized`(`core/error.go`) 반환 |
| 생성 | `miner/worker.go: environment.txFitsSize` | `env.size + tx.Size() < MaxBlockSize - maxBlockSizeBufferZone`(1,000,000)일 때만 tx를 담는다. `commitTransactions`와 `commitTransactionsSimple` 두 패킹 루프 모두 넘으면 즉시 `break` |
| P2P | `eth/protocols/eth/protocol.go: maxMessageSize` | eth 프로토콜 메시지 상한. v0.10.15(#196)에서 100 MiB를 10 MiB로 낮췄다가 #198에서 **15 MiB**로 올렸다. 과대 메시지는 읽는 단계에서 거부한다 |

- `environment.size`는 `makeEnv`에서 헤더 크기로 시작하고, `commitTransaction`이 tx를 담을 때마다 늘어난다. `environment.copy()`도 이 값을 복사한다. 새 패킹 경로를 추가하면 이 세 곳의 규칙을 그대로 따라야 한다.
- 생성 쪽 여유분 1,000,000 바이트는 tx를 담은 뒤에 블록에 추가되는 데이터를 위한 것이다 (코드 주석의 "auxiliary data"). 생성 상한을 수신 상한과 같게 맞추면 직접 만든 블록을 피어가 거부할 수 있다.
- 수신 쪽 검사를 빼면 크기 상한을 넘은 블록이 canonical이 되는 순간 다른 노드가 받아들이지 못해 체인이 영구히 멈춘다.
- 회귀 테스트: `TestValidateBodyBlockOversized`, `TestCommitTransactionsBlockSizeLimit`, `TestCommitTransactionsSimpleBlockSizeLimit`

**메시지 상한이 15 MiB인 이유** (#198): 블록 크기와 달리 receipts 응답은 블록 가스 한도에 비례해 커진다. 현재 가스 한도 105M에서 가장 큰 receipts 응답은 `softResponseLimit`(2 MiB) + 105M / `LogDataGas`(약 12.5 MiB)로 약 14.5 MiB다. 10 MiB 상한에서는 이 응답을 받는 쪽이 거부했다. 상한은 RLPx 프레임 한계(16 MiB)보다 작아야 한다. **블록 가스 한도를 올리면 이 계산을 다시 해야 한다.** 회귀 테스트: `TestLargeReceiptsResponse66`, `TestLargeReceiptsResponse68`

### 수정 시 주의사항

- **etcd 임베디드**는 노드 프로세스 내부에서 실행 — 별도 클러스터 관리 불필요. `wemix/etcdutil.go` 참조
- **토큰 재진입 금지**: SpinLock 임계 영역 내부에서 etcd 호출은 짧게 (블록 검증 같은 무거운 작업 금지)
- **토큰 갱신 실패 처리**: TTL 만료 시 다른 노드가 토큰을 가져가도록 fail-fast — 무리한 재시도 금지
- **코인베이스 캐시** (#204): `wemix/miner_limit.go: getCoinbaseEnodeCache`는 `GetNodeLength`가 0 이하이거나 int64 범위를 넘으면 캐시하지 않고 `ErrNotInitialized`를 돌려준다. 빈 목록이 캐시되면 `nextMinerCandidates`에서 0 나눗셈 panic이 난다. 이때 `isEligibleMiner`는 `ErrNotInitialized`를 돌려주고 토큰을 잡지 않는다
- **`verifyBlockSig`의 에러 순서** (#205): `GetMemberLength` 에러를 먼저 처리한 뒤 `count.Sign()`을 본다. 에러일 때 `count`는 nil이다. 멤버가 0명이면 예전처럼 검증을 통과시킨다
- **admin 초기화 전 호출** (#209, #222): `calculateRewards`는 admin이 nil이면 `ErrNotInitialized`를, `verifyBlockSig`는 `false`를 돌려준다. 검증할 근거가 없으면 서명을 거부한다. `Info()`는 `admin.contracts`가 nil이면 빈 문자열을 돌려준다. 노드 시작 중 `admin_wemixInfo`와 보상 RPC가 panic하던 경로다. `update()`와 `addPeer()`는 `ma.nodeInfo`가 nil이면 일찍 반환한다. `handleNewBlocks` 고루틴에서 nil 역참조가 나면 노드가 죽는다. 회귀 테스트: `TestInfo_BeforeContractsLoaded`, `TestAddPeer_BeforeNodeInfoLoaded`, `TestVerifyBlockSigWithoutAdmin`, `TestCalculateRewardsWithoutAdmin`
- **ProvisionalWBFT 이후 멈춤**: `commitWork`는 `IsProvisionalWBFT(height)`이면 채굴하지 않고, `consensus/ethash/consensus.go: verifyHeader`는 그 블록부터 거부한다. 같은 검사가 v0.10.15까지는 `IsCroissant`, v0.11.0 릴리스에서는 `IsDalgona`였다 (§9)
- **RPC 결과는 값 타입으로 받는다** (#199): `addPeer`, `update`, `checkMining`은 `rpcCli.CallContext`의 결과를 `*bool`이 아니라 `bool`로 받는다. RPC가 `null`을 돌려주면 `*bool`은 nil로 남아 역참조에서 panic한다
- **`checkMining`은 마이너를 켜기만 한다** (#199): `amPartner()`가 참일 때만 불리므로 마이너를 끄는 분기와 리더십 이양(`etcdTransferLeadership`) 호출은 도달할 수 없어 지웠다. `etcdTransferLeadership`은 정의만 남고 호출처가 없다
- **`findConsensusBlock`** (`wemix/sync.go:215`)이 멤버 다수가 동의하는 블록 높이를 찾아 동기화 지점 결정

---

## 13. etcd 클러스터 운영

### 개요

각 Wemix 마이너 노드는 **embedded etcd 서버**를 함께 실행한다 (`go.etcd.io/etcd v3` + `server/v3/embed`). 멤버 추가/제거는 거버넌스 컨트랙트와 etcd 멤버십을 동시 갱신.

### 주요 메서드 (`wemix/etcdutil.go`)

| 함수 | 역할 |
|------|------|
| `etcdMemberExists(name, cluster)` | 클러스터 문자열에 멤버 존재 확인 |
| `etcdFixCluster(cluster)` | 신규 가입 멤버의 누락된 name 채움 |
| `etcdNewConfig(newCluster)` | embed.Config 생성 (Dir, InitialClusterToken 등) |
| `etcdIsRunning()` | 서버 실행 여부 |
| `acquireToken(ctx, height, ttl)` | 마이닝 토큰 획득 |
| `releaseTokenSync(...)` | 동기 반환 (블록 확정 시) |
| `etcdResetWork(token, newWork)` | **토큰 보유 확인 후에만** `wemixWorkKey` 기록 (etcd Txn CAS). 토큰 불일치/부재 시 `ErrInvalidToken` |
| `etcdGet(key)` | 키 하나만 조회. `WithPrefix`/`WithRange` 없이 호출하므로 결과는 최대 1건이고 `Kvs[0]`을 바로 쓴다. 접두사·범위 조회가 필요하면 이 함수를 늘리지 말고 별도 함수를 만든다 (코드 주석에 명시된 계약) |
| `etcdAutoJoin()` | 다른 마이너 수에 맞춰 가입 시점을 분산한다. `gap == 0`(피어 없음)이면 `ErrNotFound`로 일찍 반환 |

> **v0.10.15에서 삭제된 미사용 함수** (#194): `etcdWipe`, `etcdStop`, `etcdIsLeader`, `etcdPut2`, `etcdCompact`, `WemixToken.renew`, `WemixToken.lockedPut`, `ttl2`, `admin.go`의 `pendingEmpty`. 호출하던 곳이 없어서 지웠다. 이 이름으로 코드를 찾거나 새 코드에서 호출하지 말 것.

### 임베디드 etcd 설정

```
etcdDir              ← 데이터 디렉토리 (gwemix datadir 하위)
etcdClusterName      ← initial-cluster-token
ListenClientUrls     ← 내부 RPC용
ListenPeerUrls       ← 멤버 간 통신용
```

### 수정 시 주의사항

- `wemix/etcdutil.go.new` 보관 파일은 v0.10.15에서 삭제됐다. etcd 운영 코드는 `etcdutil.go` 하나뿐이다
- **`etcdAutoJoin`의 `gap == 0` 가드 유지** (#193): `getMiners`가 빈 목록을 돌려주면 `tt = sz * gap = 0`이 되어 `ct/tt`에서 0 나눗셈 panic이 난다. recover가 없는 고루틴이라 프로세스 전체가 죽는다
- 클러스터 재구성 시 `etcdReady` 플래그 / `etcdAutoJoinLock` 채널이 race-free하게 동기화되어야 함
- etcd 임베디드를 비활성화한 단독 모드 빌드는 현재 지원하지 않음 (의존성 깊이 박힘)
- etcd 데이터 경로의 디스크 용량 부족이 합의 실패의 흔한 원인 — 모니터링 필수

---

## 14. 거버넌스 컨트랙트 흐름

상세는 `.claude/docs/GOVERNANCE_FLOW.md` 참조. 요약:

```
Genesis JSON (core/wemix_genesis.go)
    │
    ├─ alloc[Registry]  ← 컴파일된 Registry 바이트코드 + 초기 도메인 매핑 스토리지
    ├─ alloc[Gov]       ← Gov 프록시 + GovImp 구현
    ├─ alloc[Staking]   ← Staking 프록시 + StakingImp 구현
    ├─ alloc[BallotStorage], alloc[EnvStorage], alloc[NCPExit] (동일 패턴)
    └─ alloc[GovImp/StakingImp/...] ← 구현 컨트랙트 (프록시가 가리킴)
```

### 런타임 호출 경로 (대표)

```
gwemix process start
    │
    ▼
wemix/admin.go: NewWemixAdmin()
    │
    ├─ bind.NewRegistry(registryAddr, client)
    ├─ registry.GetContractAddress(DOMAIN_GovernanceContract)  → Gov 프록시
    ├─ bind.NewGovImp(govAddr, client)                          → Gov 호출
    ├─ registry.GetContractAddress(DOMAIN_Staking)              → Staking 프록시
    ├─ registry.GetContractAddress(DOMAIN_EnvStorage)           → EnvStorage 프록시
    └─ EnvStorageImp.getBlocksPer/getBlockRewardAmount/...      → 합의 파라미터
```

### 새 거버넌스 메서드 추가 흐름

1. `wemix/governance-contract/contracts/*.sol`에 새 함수 작성 (UUPS 업그레이드 가능 시 신구현)
2. `go generate ./wemix/governance-contract/contracts/` → `wemix/bind/gen_*_abi.go` 갱신
3. Go 측 호출: `contracts.GovImp.NewMethod(opts, ...)` 형태로 사용
4. 거버넌스 투표로 `upgradeTo(newImpl)` 실행 (운영 절차)

---

## 15. StatusEx 신뢰 경계 & wemixWorkKey 보호

Wemix 노드는 파트너 노드끼리 `StatusEx` 메시지로 서로의 최신 블록 상태를 교환하고, 그 집합(`miningPeers`)에서 `findConsensusBlock`이 정족수 블록을 뽑아 `wemixWorkKey`(= 클러스터 공통 마이닝 타깃)를 결정한다. 즉 **`StatusEx` 페이로드는 합의 입력**이며, 하나의 침해된 파트너가 이 경로로 클러스터를 정지시킬 수 있다.

관련 회귀 테스트: `wemix/sync_regression_test.go` (32KB) — 각 항목마다 pre-fix 재현과 post-fix 방어가 쌍으로 들어 있다.

### 불변식 1 — NodeName은 거버넌스 조회로만 결정된다

`eth/protocols/eth/wemix_handlers.go: handleStatusEx()`

```go
// 페이로드의 NodeName은 공격자가 통제한다. 검증된 peer.ID()를
// 거버넌스 등록 이름으로 해석해 덮어쓰고, 미등록 피어는 드롭한다.
nodeName, ok := wemixminer.NodeNameForPeerID(peer.ID())
if !ok {
    return fmt.Errorf("%w: unknown peerID %v", errDecode, peer.ID())
}
status.NodeName = nodeName
```

- 페이로드의 `NodeName`을 그대로 믿으면, 침해된 파트너 **1대가 여러 거버넌스 이름을 사칭해 `miningPeers`에 다중 엔트리를 심고 `findConsensusBlock` 정족수를 위조**할 수 있다.
- 조회 경로: `wemix/admin.go: NodeNameForPeerID()` → `wemix/miner/miner.go: NodeNameForPeerIDFunc` (프로토콜 레이어가 `wemix/admin`을 직접 import하지 않도록 하는 함수 변수 IoC).
- 신뢰 경계는 **핸들러 한 곳에 모여 있다.** 다운스트림(`getMiners`, `collectMinerStates`, `miningPeers`)은 그대로 node name을 키로 쓴다. 여기서 검증을 빼고 하위에서 방어하려는 리팩터링은 금지.
- 회귀 테스트: `TestNodeNameRebind_PreventsQuorumForgery`, `TestRegression_SpoofedStatusExPoisonsWorkKey`

### 불변식 2 — RLP에서 생략된 `*big.Int`는 nil이다

RLP 페이로드에서 필드를 빼면 `*big.Int`가 nil로 디코드된다. 크래프트된 메시지 한 통이 패닉을 일으킬 수 있는 지점이 세 곳 있었다:

| 위치 | 방어 |
|------|------|
| `handleStatusEx` decode 직후 | `status.LatestBlockHeight == nil` → 즉시 거부. 다운스트림 `wemix/miner_limit.go: electNextMiner`가 `.Int64()`를 nil 가드 없이 호출하기 때문 |
| `handleStatusEx` 내부 goroutine | `status.LatestBlockTd != nil &&` 를 `Cmp(td)` 앞에 둠 |
| `wemix/api/api.go: Clone()` | `safeBig()` 헬퍼로 `LatestBlockHeight`/`LatestBlockTd`/`RttMs` 복사. `new(big.Int).Set(nil)`은 패닉 |

정상 송신자는 `getMinerStatus`에서 `header.Number`로 항상 채우므로, nil은 오직 크래프트 페이로드에서만 도달한다. **경계에서 거부**하는 것이 정책이며, 호출처마다 가드를 다는 방식으로 되돌리지 말 것.

회귀 테스트: `TestRegression_NilLatestBlockHeightPanicsElectNextMiner`, `TestNilLatestBlockHeightGuard_RejectedAtHandler`, `TestRegression_NilLatestBlockTdPanicsHandler`, `TestNilLatestBlockTdGuard_PreventsHandlerPanic`, `TestWemixMinerStatus_Clone_NilSafe`

### 불변식 3 — `wemixWorkKey`에 쓰기 전 3중 검증

`syncCheck`의 도달성 / 해시·높이 정합 / 높이 역행 가드 (§12 표) 세 가지는 **각각 다른 구멍을 막는다.** 하나라도 빼면:

- 도달성 없음 → 로컬에 없는 해시가 기록되어 모든 검증자의 `acquireTokenSync`가 영구 `ErrInvalidWork`
- 해시·높이 정합 없음 → (진짜 해시 + 가짜 높이) 조합이 나머지 둘을 통과해 내부 모순 값이 기록됨
- 높이 역행 없음 → 오래된 canonical 해시로 마이닝 타깃을 뒤로 밀어 블록 생산 정지

회귀 테스트: `TestRegression_StaleConsensusHeightBlocked`, `TestRegression_EndToEndAttackChain`

### 불변식 4 — `getMiners`는 검증자 하나를 한 번만 센다 (#206)

`wemix/admin.go: getMiners`는 `StatusEx` 응답을 피드로 모은다. 예전에는 이미 센 피어(`peers[name] == nil`)의 응답도 `miners`에 덧붙였다. 그러면 검증자 1대가 `StatusEx`를 반복해 보내 표를 부풀리고, `findConsensusBlock`의 복구 과반을 혼자 채울 수 있었다.

- 지금은 아직 세지 않은 피어(`exists && n != nil`)의 응답만 덧붙인다.
- 받은 status는 `rttFromFeed`가 `Clone()`한 뒤 `RttMs`를 쓴다 (#220). `minerStatusFeed.Send`는 같은 포인터를 모든 구독자에게 넘기고, `handleMinerStatusUpdate`가 그 포인터를 동시에 복사한다. 직접 쓰면 데이터 레이스가 난다. `rttFromFeed`는 nil status에 nil을 돌려준다.
- 회귀 테스트 `TestGetMinersRttDoesNotRaceFeed`는 `-race`에서만 실패한다. CI 테스트는 `-race` 없이 돌기 때문에 `TestRttFromFeedReturnsCopy`가 복사 누락을 따로 잡는다.
- 불변식 1과 짝을 이룬다. 1은 이름을 위조하지 못하게 하고, 4는 같은 이름으로 여러 번 투표하지 못하게 한다.
- 회귀 테스트: `TestGetMiners_DuplicateResponses` (`wemix/admin_test.go`)

### 같은 원칙 — `TransactionsEx`의 `From`은 신뢰하지 않는다 (#202)

`TransactionsEx`는 tx와 함께 발신자 `From`을 실어 보낸다. 예전 `TxExs2Txs(signer, txs, trustIt)`는 피어가 파트너(`IsPartner`)이면 이 값을 sender 캐시(`tx.from`)에 그대로 넣었다. 그러면 `types.Sender`가 어떤 서명도 만든 적 없는 주소를 돌려줄 수 있었다.

- 지금 시그니처는 `TxExs2Txs(txs)`이고 `From`을 버린다. sender는 표준 tx 경로처럼 나중에 서명에서 복구한다.
- `eth/protocols/eth/handlers.go: handleTransactionsEx`는 더 이상 signer를 만들거나 `wemixminer.IsPartner`를 부르지 않는다. 와이어 포맷은 그대로다.
- 파트너 피어라도 페이로드 값을 캐시에 넣는 "최적화"를 되살리지 말 것.
- 회귀 테스트: `TestTxExs2TxsDropsAdvertisedSender`, `TestTransactionsExIgnoresAdvertisedSender`

### 같은 원칙 — 피어 요청 하나가 자원을 무한히 쓰지 못하게 한다 (#219, #221)

피어가 보낸 요청의 크기와 횟수도 입력이다. 이번 수정 두 건은 요청 한 번, 메시지 여러 개가 노드 자원을 무한히 늘리지 못하게 한다.

- **헤더 0개 요청** (`eth/protocols/eth/handlers.go: serviceContiguousBlockHeaderQuery`): `count == 0`이면 바로 빈 응답을 준다. 아래 분기들은 `count >= 1`을 가정한다. 회귀 테스트: `TestGetBlockHeadersZeroAmount`
- **freezer 읽기 버퍼** (`core/rawdb/accessors_chain.go: ReadHeaderRange`): freezer는 `maxBytes`만큼 버퍼를 먼저 잡는다. `count * headerSizeEstimate`(8,000 바이트)를 `maxHeaderRangeBytes`(8 MiB)로 자른다. 8 MiB는 eth 프로토콜의 1,024개 헤더 상한을 추정 크기로 받기에 충분하다. 회귀 테스트: `TestReadHeaderRangeBoundsFreezerRead`, `TestReadHeaderRangeServesFullBatchOfLargeHeaders`
- **ping 처리** (`p2p/peer.go`): 예전에는 ping마다 `go SendItems(p.rw, pongMsg)`로 고루틴을 띄웠다. 지금은 `handle`이 크기 16짜리 `pingRecv` 채널에 넣고 `pingLoop` 하나가 pong을 보낸다. 채널이 차면 `handle`이 기다린다. go-ethereum#27887과 같은 수정이다. 회귀 테스트: `TestInboundPingDoesNotSpawnUnboundedGoroutines`

### 의도적으로 채택하지 않은 방어

리뷰 중 도입했다가 되돌린 것들이다. **다시 제안하기 전에 아래 근거를 확인할 것.**

| 제안 | 철회 이유 |
|------|-----------|
| StatusEx per-peer rate limit (5초 최소 간격) | 1초 블록 환경에서 `admin.wemixNodes` RPC를 블록 주기로 폴링하는 운영 대시보드의 정상 응답을 ~80% 드롭시킨다. 상수를 조정해도 트레이드오프를 벗어날 수 없다 (폴링 주기 이상이면 드롭 발생, 이하면 DoS 방어 무의미). 원래 막으려던 정족수 위조는 불변식 1이 이미 커버 |
| `release()` 시 `wemixWorkKey` 자가 복구 (`maybeRecoverWorkKey`) | 느린 동기화 중이거나 소수 포크에 있는 파트너가 **정상 etcd 값을 자기 lagging head로 덮어써** 클러스터 전체를 오염시킨다. 도달성 검사만으로는 이 둘을 구분할 수 없음 |
| `findConsensusBlock` 결과에 정족수 요구 (work-ahead catch-up 판정) | 연결된 악성 피어 1대가 임의 값을 echo할 수 있으므로, all-honest가 아닌 어떤 정족수 크기도 공격자 메시지 1건에 영향받는다. 현재 정책은 side-effect 최소화 + 다운스트림 가드에 위임 |

---

## 16. CI/CD

### GitHub Actions

| 워크플로우 | 트리거 | 내용 |
|-----------|--------|------|
| `dev-ci.yml` *(또는 유사)* | PR → `dev` 브랜치 | build, lint, test-short |
| `release.yml` | tag push | gwemix.tar.gz 빌드 & 배포 |

### CI 검사 항목

1. **build**: `make gwemix` 빌드 성공 여부
2. **lint**: `make lint` 통과 여부
3. **test-short**: `make test-short` 통과 여부

> PR 머지 전 위 3가지를 로컬에서 먼저 확인할 것: `make lint && make test-short && make gwemix`

### Docker

```
Dockerfile          — 표준 geth 이미지
Dockerfile.alltools — geth + 전체 부속 바이너리
Dockerfile.wemix    — gwemix 전용 (RocksDB 정적 빌드용 빌더 이미지)
```

`make gwemix-linux`가 `Dockerfile.wemix`를 사용해 Linux용 RocksDB 정적 바이너리를 생성한다.

---

## 17. 제네시스 생성

### 도구 / 입력

`cmd/gwemix governancedeploy` 서브커맨드 + `wemix/scripts/genesis-template.json` + `wemix/scripts/config.json.example` 조합으로 **신규 네트워크 부트스트랩 시** 사용한다.

이미 운영 중인 Mainnet/Testnet은 `core/wemix_genesis.go` 안에 임베드된 JSON (alloc + chainConfig)을 그대로 사용.

### 제네시스 alloc 핵심

```
Registry (≈0x0…) — owner: deployer
Gov / GovImp     — UUPS proxy + implementation
Staking / StakingImp — UUPS proxy + implementation
BallotStorage / BallotStorageImp
EnvStorage / EnvStorageImp
NCPExit / NCPExitImp        (Pangyo 이후)
초기 멤버 계정 잔액 (대규모)
```

### gwemix governancedeploy 흐름

`cmd/gwemix/governancedeploy.go:66 deployGovernanceContracts(ctx)` — CLI 등록은 `cmd/gwemix/wemixcmd.go`의 `wemix deploy-governance` 서브커맨드다.

```
gwemix wemix deploy-governance [--password <file>] [--url <url>] [--gas <gas>] [--gasprice <gas-price>] \
    <config-file> <account-file> [lockAmount]
```

```
1. 위치 인자 파싱: 2개면 lockAmount = gov.DefaultInitEnvStorage.STAKING_MIN, 3개면 3번째 인자(10진수, 0보다 커야 함)
2. 사용자가 제공한 config (StakingReward, Maintenance, FeeCollector 등) 파싱
3. EOA 키 로드 → bind.TransactOpts 생성
4. deployGovernance(client, opts, lockAmount, configFile)
   ├─ Registry / Staking / BallotStorage / EnvStorage / Gov 프록시 + 구현 배포
   ├─ EnvStorage 초기값 주입 (gov.InitEnvStorage)
   ├─ Registry에 모든 도메인 등록
   └─ 최초 멤버 등록 (Staking에 lockAmount 락업 → Gov에 멤버로 add)
5. 최종 Registry/Staking/EnvStorage/BallotStorage/Gov 주소 출력
```

> **lockAmount 섀도잉 주의** (v0.10.15, #190): 인자가 3개인 분기에서 `lockAmount, ok := ...`로 쓰면 바깥 `lockAmount`가 가려져 nil인 채로 남고, 이어지는 배포에서 panic이 난다. `var ok bool` 후 `=`로 대입해야 한다.

### 신규 네트워크 부트스트랩 절차

1. `wemix/scripts/config.json.example` 복사 → 운영용 config 작성 (validator 주소, 보상 풀 주소, 초기 staking 등)
2. `wemix/scripts/genesis-template.json` 기반으로 alloc/chainConfig 채우기
3. `gwemix init <genesis.json>` 으로 chaindata 초기화
4. `gwemix wemix deploy-governance <config-file> <account-file> [lockAmount]`로 거버넌스 컨트랙트 배포
5. 출력된 Registry 주소를 `WemixGenesisFile` 또는 환경변수에 고정

### 오프라인 `gwemix import` (#209)

블록 검증과 보상 계산은 wemix admin을 거쳐 거버넌스 컨트랙트를 읽는다. admin은 원래 실행 중인 노드에서 `StartAdmin`만 만든다. 노드 없이 도는 `gwemix import`에서는 admin이 nil이라 첫 블록의 `verifyBlockSig`에서 panic했다.

- `cmd/gwemix/chaincmd.go: importChain`은 `utils.SetWemixConfig`로 플래그를 먼저 적용하고 `params.ConsensusMethod != ConsensusPoA`이면 거부한다. **노드를 만들기 전에** 검사하므로, 거부된 import는 데이터 디렉토리에 인스턴스 락·노드 키·keystore를 남기지 않는다
- 체인을 연 뒤 `wemix.StartOfflineAdmin(chain)`을 부르고, 끝나면 돌려받은 함수로 admin을 지우고 서버를 닫는다
- `wemix/offline_admin.go: StartOfflineAdmin`은 in-process RPC 서버를 띄운다. `eth_getBlockByNumber`, `eth_getBlockByHash`, `eth_getCode`, `eth_call`만 `BlockChain`에서 바로 답한다. 다른 메서드는 method-not-found다. admin은 온라인 때와 같은 `ethclient`로 이 서버에 붙으므로 검증 경로가 같다. Dalgona 블록의 보상 파라미터는 이 서버를 거치지 않고 부모 상태에서 읽는다 (§9). 서명 검증은 계속 이 서버를 쓴다
- `eth_call`은 `ethconfig.Defaults.RPCGasCap`과 `RPCEVMTimeout`을 쓴다. `latest`·`pending` 같은 음수 블록 번호는 현재 head로 본다
- admin이 이미 있으면 `ErrAlreadyRunning`, genesis에 부트 노드 정보가 없으면 `getGenesisInfo` 에러로 실패한다
- 회귀 테스트: `TestImportRequiresPoA`, `TestImportRefusedLeavesDatadirUntouched`, `TestStartOfflineAdmin`, `TestOfflineChainAPI`

### 체인 가져오기와 제네시스 블록 (#208)

`admin_importChain`(`eth/api.go`)은 파일에서 읽은 블록 중 번호 0을 건너뛴다. 제네시스는 이미 DB에 있고 부모가 없어서 `InsertChain`에 넘기면 unknown ancestor로 실패한다. `gwemix import`(`cmd/utils/cmd.go: ImportChain`)에는 같은 처리가 원래 있었다. go-ethereum#27956을 백포트한 수정이다.

---

## 18. 주요 설정값 참조

### 가스/수수료 (대부분 EnvStorage 동적, 일부 protocol_params.go)

| 파라미터 | 출처 | 설명 |
|----------|------|------|
| `getBlockCreationTime()` | EnvStorageImp | 블록 주기 (ms) |
| `getBlockRewardAmount()` | EnvStorageImp | 기본 블록 보상 |
| `getBlockRewardDistributionMethod()` | EnvStorageImp | `(blockProducer, stakingReward, ecosystem, maintenance)` 4-way 비율 |
| `getMaxPriorityFeePerGas()` | EnvStorageImp | 최대 tip cap |
| `getGasLimitAndBaseFee()` | EnvStorageImp | `(gasLimit, baseFeeMaxChangeRate, gasTargetPercentage)` |
| `getMaxBaseFee()` | EnvStorageImp | baseFee 상한 |
| `getMaxIdleBlockInterval()` | EnvStorageImp | 마이너 idle 한계 |
| `MaxBlockSize` | `params/protocol_params.go` | RLP 인코딩 블록 상한 8,388,608 바이트 (EIP-7934, §12) |
| `MaxTransactionSize` | `params/protocol_params.go` | tx 크기 상한 262,144 바이트 |
| `MaxInitCodeSize` | `params/protocol_params.go` | `2 * MaxCodeSize` = 507,904 바이트. Croissant부터 생성 tx·CREATE·CREATE2에 적용 (EIP-3860, §9) |
| `InitCodeWordGas` | `params/protocol_params.go` | initcode 32 바이트 워드당 2 gas (EIP-3860, Croissant부터) |
| `maxHeaderRangeBytes` | `core/rawdb/accessors_chain.go` | `ReadHeaderRange`의 freezer 읽기 버퍼 상한 8 MiB (§15) |
| `maxMessageSize` | `eth/protocols/eth/protocol.go` | eth 프로토콜 메시지 상한 15 MiB (v0.10.14까지 100 MiB, v0.10.15 #196에서 10 MiB, #198에서 15 MiB). 블록 가스 한도를 올리면 다시 계산 (§12) |
| `defaultRPCGasCap` | `eth/ethconfig/config.go` | `RPCGasCap` 기본값 105,000,000. `--rpc.gascap` 기본값이기도 하다. 아래 "RPC 가스 상한" 참조 |
| `MinBaseFee` | `params/protocol_params.go` | base fee 하한 1 wei. `CalcBaseFee`의 하락 경로와 `validateTx`의 remote 진입 검사가 같이 쓴다 (#228) |
| `maxQueryLimit` | `eth/gasprice/feehistory.go` | `eth_feeHistory`가 받는 보상 백분위 개수 상한 100 (#234) |
| `maxTxAnnounces` | `eth/fetcher/tx_fetcher.go` | 피어별 tx 공지 상한 1,500,000 (geth 기본값보다 크다). 넘으면 `maxTxAnnounces-used`만큼만 받는다 (#216, go-ethereum `e9e12a97`) |

### RPC 가스 상한 (#215)

`RPCGasCap`의 기본값은 0(무제한)이었다. 이제 제네시스 `gasLimit`과 같은 105,000,000이다. 호출 한 번이 쓰는 자원에 상한을 두면서, 블록에 들어가는 tx는 계속 호출하고 추정할 수 있게 하는 값이다.

- **거버넌스와 묶인 값**: 블록 가스 한도는 EnvStorage `blockGasLimit`이라 체인에서 바뀌지만 이 상한은 빌드 시점에 고정된다. 거버넌스가 한도를 올리면 같은 릴리스에서 `defaultRPCGasCap`과 테스트의 `wemixBlockGasLimit`을 함께 올린다. 그러지 않으면 블록에 들어가는 tx도 `eth_estimateGas`에서 실패한다.
- **내부 호출도 받는다**: wemixAdmin은 `stack.Attach()`로 자기 RPC에 붙어 거버넌스를 조회한다. 가스를 지정하지 않은 호출은 `ToMessage`에서 `RPCGasCap`을 가스로 쓰므로, 운영자가 `--rpc.gascap`을 낮게 주면 내부 조회에도 그대로 걸린다.
- **0은 명시적 선택**: 플래그나 설정 파일로 0을 준 경우에만 무제한이 된다. 이때 `SetEthConfig`는 RPC 전송 방식과 상관없이 경고 로그를 남긴다.

### remote tx 진입 검사 (#228)

`--txpool.nolocals`를 켜면 RPC로 받은 tx도 remote로 처리된다. 예전 `validateTx`는 remote tx의 `GasTipCap`만 `pool.gasPrice`와 비교했다. 그래서 `GasTipCap == GasFeeCap == pool.gasPrice`인 tx가 들어왔고, base fee가 1 wei만 돼도 effectiveGasTip이 모자라 채굴되지 못한 채 pending에 계속 남았다.

- 지금은 remote tx도 base fee가 하한(`params.MinBaseFee`)일 때의 effectiveGasTip을 본다. 거기서도 모자라면 어떤 base fee에서도 채굴될 수 없으므로 `ErrUnderpriced`로 거부한다. 현재 base fee로 검사하면 나중에 채굴될 수 있는 tx까지 버리게 되니 바꾸지 말 것.
- `pool.eip1559`일 때만 적용한다. London 전에는 base fee가 없어 tip만 비교한다.
- `misc.CalcBaseFee`가 base fee를 내릴 때 쓰는 하한도 같은 상수다. 한쪽만 바꾸면 두 판정이 어긋난다.
- local tx 검사는 그대로다. 현재 base fee(`pool.priced.urgent.baseFee`)와 비교한다.
- 회귀 테스트: `TestRemoteTxRejectedWhenUnmineableAtMinBaseFee`, `TestRemoteLegacyTxAcceptedAtPoolPriceBeforeLondon`, `TestCalcBaseFeeWemixFloor`

### eth_feeHistory 비용 상한 (#229, #234)

PoA의 `misc.CalcBaseFee`는 `GetBlockBuildParameters`로 거버넌스를 조회한다. 예전 `eth_feeHistory`는 블록마다 이 함수를 불러서, 인증 없는 요청 한 번이 블록 수만큼 거버넌스를 조회했다.

- `eth/gasprice/feehistory.go: processBlock`은 다음 블록의 헤더가 있으면 거기 적힌 `BaseFee`를 쓴다. 합의가 `header.BaseFee == CalcBaseFee(parent)`를 이미 확인하므로 응답 값은 같다. 다음 헤더가 없는 최신 블록만 계산한다.
- 다음 헤더의 `ParentHash`가 이 블록의 해시와 같을 때만 쓴다. 두 조회 사이에 reorg가 나면 다른 포크의 값이 섞이기 때문이다.
- 보상 백분위는 `maxQueryLimit`(100)개까지다. 넘으면 블록을 읽기 전에 `errInvalidPercentile`로 거부한다. 응답 크기와 캐시 키가 백분위 개수에 비례해 커지는 것을 막는다.
- 같은 원칙이 새 RPC에도 적용된다. **블록 범위를 받는 RPC에서 블록마다 `CalcBaseFee`나 거버넌스 조회를 호출하지 말 것.**
- 회귀 테스트: `TestFeeHistoryHistoricalRangeAvoidsGovernance`, `TestFeeHistoryIgnoresNextHeaderFromAnotherFork`, `TestFeeHistory`

### Staking (`wemix/governance-contract/contracts/Staking.sol`)

| 항목 | 값 (`DefaultInitEnvStorage`) |
|------|----------------------------|
| `STAKING_MIN` | 초기 락업 최소량 |
| `BALLOT_DURATION_MIN_MAX` | 투표 지속 시간 범위 |
| `GAS_PRICE_MIN_MAX` | gasPrice 범위 |

### 하드포크 (요약)

| 포크 | Mainnet | Testnet |
|------|--------:|--------:|
| Pangyo | 0 | 10,000,000 |
| Applepie | 20,476,911 | 26,240,268 |
| Brioche | 53,525,500 | 59,414,700 |
| Croissant | 134,004,000 | 138,903,600 |
| Dalgona | nil | nil |
| ProvisionalWBFT | nil | nil |

Croissant는 EIP-3855/3860/3651, Dalgona는 SPoA 타임스탬프 하한과 부모 상태 보상 조회, ProvisionalWBFT는 WBFT 전환이다 (§9). go-wemix는 ProvisionalWBFT 블록부터 채굴과 헤더 검증을 멈춘다.

---

## 주의사항 요약

### 절대 수정 금지
1. **`wemix/bind/gen_*_abi.go` 직접 수정 금지** — `wemix/governance-contract/`에서 Solidity 재컴파일 후 abigen으로 재생성. 모든 `Bin`은 solc 0.8.6과 컨트랙트별 OpenZeppelin 릴리스 산출물이고 `TestBindingsMatchSources`가 확인한다 (§3)
2. **`gen_*.go`, `*.pb.go` 직접 수정 금지** — 도구로 재생성
3. **`core/wemix_genesis.go`의 임베디드 alloc**은 운영 네트워크 상태이므로 변경 금지 — 신규 네트워크는 별도 제네시스 파일 사용
4. **`wemix/governance-contract/contracts/mock/*.sol` 수정 금지** — 취약했던 시점을 보존한 red→green 회귀 픽스처 (§6)

### 하드포크/업그레이드
5. **하드포크 블록 순서는 직접 확인** — `CheckConfigForkOrder`는 `nil`을 바로 돌려주고 순서를 검사하지 않는다. 목록에는 등록하되 검사된다고 믿지 말 것 (§9)
6. **Croissant 명령어 표는 london 위에** — merge 표로 바꾸면 `0x44`(`PREVRANDAO`)가 nil을 역참조해 노드가 죽는다 (§9)
7. **WBFT 전환 키는 `provisionalWbftBlock`이다** — v0.10.15까지는 `croissantBlock`, v0.11.0 릴리스에서는 `dalgonaBlock`이었다. 옛 사설망 genesis는 키를 바꿔야 한다 (§9)
8. **Dalgona 게이트를 빼지 말 것** — 타임스탬프 하한을 항상 검사하면 기존 체인을 동기화하지 못하고, 보상 조회의 legacy 경로를 지우면 과거 블록을 다시 실행하지 못한다 (§9)
9. **보상 조회의 상태 읽기 실패는 에러로 전파** — `ErrNotInitialized`로 바꾸면 수수료만 지급해 상태 루트가 달라진다 (§9)
10. **거버넌스 컨트랙트 ABI 변경 시 4종 동반 갱신** — Solidity / Go 바인딩 / 제네시스 / 운영 절차 (§8)
11. **Brioche 하드포크 활성 후 보상 계산 경로 분기** — `BriocheConfig.GetBriocheBlockReward` 사용. halving 횟수는 **1부터** 시작 (§11)
12. **`BriocheConfig`는 genesis 설정 때 검증한다** — 필드를 추가하면 `Validate`와 `briocheConfigEqual`도 갱신 (§11)

### 트랜잭션/보안
13. **Fee Delegation `setSignatureValues`는 FeePayer 서명** — Sender 서명이 아님 (§10)
14. **`Applepie` 이전 블록에서 Fee Delegation tx 금지** — txpool에서 거부되어야 함
15. **FeePayer 검증은 `types.RecoverFeePayer` 단일 진입점** — RPC 레이어에 중복 검증 되살리지 말 것. 분기 기준은 FeePayer nil 여부가 아니라 **tx 타입** (§10)
16. **`SetSenderTx`의 AccessList는 `make` 후 `copy`** — 사전 할당 없이 `copy`하면 전부 유실 (§10)
17. **Fee Delegation 강등 시 후속 tx를 다시 큐에 넣는다** — `list.Remove`의 반환값을 버리지 말 것. eviction 루프의 빈 큐 가드도 유지 (§10)
18. **`TransactionsEx`의 `From`을 sender 캐시에 넣지 않는다** — 파트너 피어라도 서명에서 복구 (§15)
19. **`StatusEx`의 `NodeName`은 거버넌스 조회로만 결정** — 페이로드 값을 신뢰하면 정족수 위조 가능 (§15)
20. **RLP `*big.Int` nil 가드는 핸들러 경계에서** — 호출처마다 가드하는 방식으로 되돌리지 말 것 (§15)
21. **`wemixWorkKey` 기록 전 3중 검증 유지** — 도달성 / 해시·높이 정합 / 높이 역행. 각각 다른 구멍을 막음 (§12, §15)
22. **`getMiners`는 검증자당 응답 하나만 센다** — 받은 status는 `rttFromFeed`가 `Clone()`한 뒤 `RttMs` 기록 (§15)
23. **admin이 없으면 서명 검증은 `false`, 보상 계산은 `ErrNotInitialized`** — 검사 없이 통과시키지 말 것. `Info`/`update`/`addPeer`의 초기화 전 가드 유지 (§12)
24. **피어 요청의 자원 상한 유지** — 헤더 0개 요청의 빈 응답, `maxHeaderRangeBytes`, `pingRecv` 채널로 묶은 pong 전송 (§15)
25. **토큰 획득과 `etcdResetWork` 사이에 `Till` 변경 금지** — CAS가 항상 실패한다. 구 `renew()`는 삭제됐지만 TTL 갱신을 다시 넣을 때도 같은 제약 (§12)
26. **멈춘 워커는 마이닝 토큰을 잡지 않는다** — `commitWork`의 `isRunning()` 가드를 `AcquireMiningToken` 앞에 유지 (§12)
27. **토큰을 잡은 뒤 블록 없이 끝나면 `AbandonMiningToken`으로 돌려준다** — `commitWork`의 `defer`를 빼지 말 것 (§12)
28. **워커 coinbase는 `w.etherbase()`로 읽는다** — `w.coinbase` 직접 읽기는 레이스 (§12)
29. **PoA `commitWork`의 `defer work.discard()`를 빼지 말 것** — 없으면 블록마다 프리페처 고루틴이 샌다 (§12)
30. **블록 크기 상한(EIP-7934) 수신·생성 양쪽 유지** — `ValidateBody`의 `ErrBlockOversized`, 패킹 루프의 `txFitsSize`. 생성 여유분 1,000,000 바이트를 없애지 말 것 (§12)
31. **`timeIt` 타임스탬프 하한은 `parent.Time()`** — `parent.Number()`와 비교하던 버그로 되돌리지 말 것 (§12)
32. **eth 메시지 상한 15 MiB는 블록 가스 한도에 묶여 있다** — 가스 한도를 올리면 receipts 응답 크기를 다시 계산 (§12)
33. **`defaultRPCGasCap`은 블록 가스 한도와 함께 올린다** — 0으로 되돌리거나 한도 아래로 내리지 말 것 (§18)
34. **tx 공지 상한은 남은 자리만큼 자른다** — `ann.hashes[:maxTxAnnounces-used]` (§18)
35. **remote tx는 `params.MinBaseFee` 기준 effectiveGasTip으로 거른다** — `CalcBaseFee`의 하한과 같은 상수를 쓴다 (§18)
36. **블록 범위 RPC에서 블록마다 거버넌스를 조회하지 않는다** — `eth_feeHistory`는 다음 블록 헤더의 `BaseFee`를 읽는다 (§18)
37. **거버넌스 호출은 항상 Registry 경유** — 컨트랙트 주소 하드코딩 금지 (UUPS 업그레이드로 주소 보존, 구현만 변경)

### 운영
38. **`gwemix import`는 PoA에서만, 노드를 만들기 전에 검사** — 블록 검증은 `StartOfflineAdmin`의 in-process RPC로 거버넌스를 읽는다 (§17)
39. **`etcdAutoJoin`의 `gap == 0` 가드 유지** — 빼면 0 나눗셈 panic으로 프로세스가 죽는다 (§13)
40. **빈 거버넌스 노드 목록을 코인베이스 캐시에 넣지 않는다** — `getCoinbaseEnodeCache`의 `count.Sign() <= 0` 가드 유지 (§12)
41. **`wemix/admin.go`는 약 46KB 단일 파일** — 함수 단위로 신중하게 수정, 무관한 영역 동시 편집 금지
42. **wemixminer·wemixrewards 함수 변수 주입은 `wemix/admin.go` 초기화 시점에 1회만** — 런타임 재설정 금지

### 빌드/배포
43. **PR 전 로컬 확인** — `make lint && make test-short && make gwemix`
44. **Go 버전 1.19 고정** — `go.mod` 변경 시 의존성 호환성 확인
45. **RocksDB 통합은 Linux 빌드에서만 활성** — darwin/Windows 빌드 시 `USE_ROCKSDB=NO` 자동 적용
46. **RocksDB `KeepAlive`와 `Next`의 유효성 검사를 빼지 말 것** — 이 패키지 테스트는 CI에서 돌지 않으니 Linux에서 직접 돌린다 (§2)
47. **`logrot` 동작 변경은 이 저장소가 아님** — `cmd/logrot/main.go`는 wrapper, 본체는 외부 모듈 `github.com/charlanxcc/logrot`
