---
name: wemix-governance-workflow
description: |
  go-wemix에서 거버넌스 컨트랙트(Registry/Gov/Staking/BallotStorage/EnvStorage/NCPExit)를
  추가·수정·배포하는 엔드-투-엔드 워크플로우.

  Solidity 소스 작성 (wemix/governance-contract/contracts/) →
  solc 0.8.6 컴파일 (컨트랙트별 OpenZeppelin 릴리스) →
  abigen으로 wemix/bind/gen_*_abi.go 갱신 →
  필요 시 제네시스 alloc 동기화 → params/config.go 하드포크 등록 →
  cmd/gwemix governancedeploy로 배포 흐름까지 안내한다.

  /wemix-review-code 와 함께 사용하면 wemix/governance-contract/, wemix/bind/,
  cmd/gwemix/governancedeploy.go 수정 작업을 효율화한다.

  트리거 키워드: 거버넌스 컨트랙트, Gov, GovImp, Staking, EnvStorage, BallotStorage, NCPExit,
  Registry, governance-contract, governancedeploy, UUPSUpgradeable, 거버넌스 업그레이드,
  새 거버넌스 함수, abigen, gen_*_abi.go, 거버넌스 배포.
trigger-keywords: wemix-governance-workflow, wemix governance, GovImp, EnvStorage, Registry, governancedeploy
user-invocable: true
---

## Instructions

go-wemix 거버넌스 컨트랙트의 추가·수정·배포 작업을 안내한다. 이 스킬은 **레이어별 절차와 불변식**을 명시하여, 한 레이어의 변경이 다른 레이어에 미치는 영향을 누락 없이 추적하게 한다.

### Layer 0 — 사전 점검

작업 시작 전 다음을 확인:

```bash
# 1. OpenZeppelin v4.9.6 서브모듈 (Registry/NCPExit/StakingImp/BallotStorage 빌드에 필요)
git submodule update --init \
  wemix/governance-contract/contracts/openzeppelin/v4.9.6/contracts \
  wemix/governance-contract/contracts/openzeppelin/v4.9.6/contracts-upgradeable
#    solc 0.8.6은 compile 패키지가 처음 쓸 때 .solc-bin에 받아 온다 (solcdownloader.GetSolcBin).
#    Apple Silicon은 amd64 solc를 쓰므로 Rosetta 2가 필요하다

# 2. 변경 의도 분류
#    [A] 신규 함수 추가 (UUPS 업그레이드 가능)
#    [B] 기존 함수 시그니처 변경 (호환성 깨짐 — 새 함수로 추가 권장)
#    [C] 신규 컨트랙트 도입 (Registry 도메인 추가 필요)
#    [D] 제네시스 초기값 변경 (운영 네트워크 영향)
#    [E] 하드포크와 함께 변경 (게이팅 필요)
```

### Layer 1 — Solidity 소스 변경

위치: `wemix/governance-contract/contracts/`

```
contracts/
├── Registry.sol              ← 도메인↔주소 매핑 (Ownable, 비-UUPS)
├── Gov.sol                   ← 프록시 (ERC1967)
├── GovImp.sol                ← 구현 (UUPSUpgradeable)
├── Staking.sol / StakingImp.sol
├── BallotStorage.sol
├── storage/
│   └── EnvStorageImp.sol     ← 체인 파라미터 (UUPS)
├── NCPExit.sol / NCPExitImp.sol
├── abstract/                 ← 공통 추상 컨트랙트
├── interface/                ← 인터페이스 정의
└── openzeppelin/             ← OZ 의존성 (remappings.txt 참조)
```

#### 변경 유형별 절차

**유형 A: 신규 함수 추가**

```solidity
// GovImpV2.sol (또는 GovImp.sol에 직접 추가)
contract GovImp is AGov, ReentrancyGuardUpgradeable, BallotEnums, EnvConstants, UUPSUpgradeable {
    // 기존 함수들 ...

    // 신규 함수 추가
    function newGovernanceMethod(...) external onlyOwner {
        // ...
    }
}
```

**불변식**:
- 기존 함수 시그니처 / 스토리지 슬롯 레이아웃을 변경하지 않는다 (UUPS 호환성)
- `EnvConstants` 등 공통 상수는 항상 동일 순서로 유지
- 새 스토리지 변수는 **항상 맨 뒤에** 추가 (`__gap` 슬롯 활용 권장)

**유형 B: 기존 함수 시그니처 변경 (지양)**

기존 함수를 변경하면 Go 바인딩과 운영 측 호출 코드가 깨진다. **새 함수로 추가**한 후, 기존 함수를 deprecate 처리할 것.

**유형 C: 신규 컨트랙트 도입**

1. `wemix/governance-contract/contracts/NewContract.sol` 작성 (UUPS 권장)
2. `wemix/bind/const.go`에 도메인/이름 상수 추가:
   ```go
   const (
       NEW_CONTRACT     = "NewContract"
       NEW_CONTRACT_IMP = "NewContractImp"
       DOMAIN_NewContract = "NewContract"
   )
   ```
3. `wemix/governance-contract/sources.go`의 `buildGroups`(어느 OpenZeppelin 릴리스로 빌드할지)와 `Bindings`(어느 `gen_*_abi.go`에 넣을지), `test/bind_sync_test.go`의 `boundContracts`에 추가
4. 제네시스 alloc에 새 프록시+구현 주소 추가 (운영 네트워크는 거버넌스 배포로 해결)
5. `cmd/gwemix/governancedeploy.go`에 신규 컨트랙트 배포 흐름 추가

### Layer 2 — Solidity 컴파일

컴파일은 따로 돌리지 않는다. Layer 3의 생성기가 `compile.CompileBindings`로 빌드 그룹마다 solc를 돌린다.

| 빌드 그룹 (`sources.go: buildGroups`) | OpenZeppelin | 컨트랙트 |
|------|--------------|----------|
| 기본 (`DefaultOpenZeppelin`) | contracts v4.6.0 / upgradeable v4.7.0 | Gov, GovImp, Staking, EnvStorage, EnvStorageImp |
| v4.9.6 | `openzeppelin/v4.9.6/*` 서브모듈 | Registry, NCPExit, NCPExitImp, StakingImp, BallotStorage, BallotStorageImp |

**불변식**: solc 버전은 **0.8.6 고정**이고 예외가 없다. `wemix/governance-contract/compiler.go`의 `solcVersion` 상수다. 배포된 컨트랙트는 온체인 코드를 만든 OpenZeppelin 릴리스로 빌드해야 바이트코드가 맞는다. 버전이나 그룹을 바꾸면 `TestBindingsMatchSources`가 실패하고 제네시스와도 어긋난다.

**GovImp**: 바인딩의 GovImp는 `GovImp.sol`(아직 배포되지 않은 다음 구현)이다. `GovImp.sol`을 고치면 바인딩 바이트코드도 바뀌고 `deploy-governance`가 배포하는 구현도 바뀐다. `mock/GovImpLegacy.sol`은 테스트 픽스처일 뿐 바인딩에 쓰이지 않는다.

**Croissant와 `evmVersion`**: 거버넌스 바인딩은 solc 0.8.6이라 PUSH0이 나오지 않는다. 다른 컨트랙트를 solc 0.8.20 이상으로 컴파일해 Croissant 전에 배포하면 `evmVersion`을 paris 이하로 낮춘다. Croissant 뒤에도 shanghai까지만 된다.

### Layer 3 — Go 바인딩 재생성 (abigen)

위치: `wemix/bind/gen_*_abi.go`

```bash
# 생성기 실행 (wemix/bind/structs.go의 go:generate 디렉티브와 같다)
cd wemix/governance-contract/contracts && go run .
# 또는
go generate ./wemix/bind/

# 바인딩 바이트코드가 소스와 같은지 확인
go test -count=1 -run TestBindingsMatchSources ./wemix/governance-contract/test/
```

**불변식**:
- `wemix/bind/gen_*_abi.go`는 **수동 편집 금지** — 항상 생성기로 재생성. `TestBindingsMatchSources`가 solc 메타데이터를 뺀 바이트코드를 컨트랙트마다 비교한다
- 산출 직후 `goimports -w` / `gofmt -s` 적용 (린트 통과)
- 변경된 ABI를 Go 측에서 사용하려면 `wemix/admin.go` 등 호출 코드도 함께 갱신

### Layer 4 — Go 호출 코드 추가

위치: `wemix/admin.go` (약 46KB 단일 파일 — 신중하게 수정)

```go
// 새 거버넌스 메서드 호출 예시
func (ma *wemixAdmin) callNewMethod(opts *bind.CallOpts) (*big.Int, error) {
    if ma == nil || ma.contracts == nil || ma.contracts.GovImp == nil {
        return nil, fmt.Errorf("governance contracts not initialized")
    }
    return ma.contracts.GovImp.NewGovernanceMethod(opts)
}
```

**불변식**:
- 컨트랙트 주소는 항상 `Registry.GetContractAddress(opts, keccak256(domainName))` 경유
- 컨트랙트 주소를 하드코딩하지 않는다 (UUPS 업그레이드 시 구현 주소가 바뀌어도 프록시는 불변이라 Registry 매핑이 SSoT)
- `nil` 체크: `ma.contracts` 또는 `ma.contracts.<Field>`가 `nil`일 수 있음 (노드 초기화 순서)
- 보상 계산에 쓰는 값은 `ma.contracts`로 읽지 않고 `readRewardParams`에 추가한다. Dalgona 전(`eth_call`)과 Dalgona부터(부모 상태)의 두 조회 경로가 이 함수를 같이 쓴다 (`.claude/docs/GOVERNANCE_FLOW.md` §4)

### Layer 5 — 제네시스 / 배포 동기화

#### 신규 네트워크 (개발/테스트)

```bash
# 1. 키 / 비밀번호 / config.js 준비
# 2. gwemix init <genesis.json>
# 3. gwemix wemix deploy-governance [--password <file>] [--url <url>] <config-file> <account-file> [lockAmount]
#    → Registry / Staking / BallotStorage / EnvStorage / Gov 배포
#    → EnvStorage 초기값 주입
#    → 최초 멤버 등록 (Staking 락업 → Gov addMember)
```

#### 운영 네트워크 (Mainnet/Testnet)

신규 컨트랙트나 EnvStorage 신규 키는 **거버넌스 투표로 배포·등록**해야 한다 (제네시스 직접 수정 금지).

```
1. 새 구현 컨트랙트를 EOA로 배포 → newImpl 주소 획득
2. Gov.proposeUpgrade(<targetProxy>, newImpl) 발의
3. 멤버 정족수 vote(agree=true)
4. executeBallot(ballotId) → 내부 upgradeTo(newImpl)
5. Registry에 새 도메인 등록 (신규 컨트랙트인 경우)
```

### Layer 6 — 하드포크 게이팅 (Optional)

거버넌스 변경이 특정 블록 이후에만 활성되어야 하면:

1. `params/config.go`에 새 하드포크 블록 추가 (예: `MyNewForkBlock`. 기존 포크는 `BriocheBlock`, `CroissantBlock`, `DalgonaBlock`, `ProvisionalWBFTBlock`)
2. `IsMyNewFork(num)` 메서드 + `Rules.IsMyNewFork` 필드
3. `CheckConfigForkOrder`, `CheckCompatible`에 등록. `CheckConfigForkOrder`는 순서를 실제로 검사하지 않으니 블록 순서는 직접 확인
4. Go 호출 분기:
   ```go
   if !config.IsMyNewFork(num) {
       // 기존 동작
   } else {
       contracts.GovImp.NewMethod(opts, ...)
   }
   ```

상세는 `.claude/docs/CLAUDE_DEV_GUIDE.md §9 하드포크 추가 방법` 참조.

### Layer 7 — 검증

```bash
# 1. 빌드
make gwemix

# 2. 린트
make lint
golangci-lint run ./wemix/... ./cmd/gwemix/...

# 3. 단위 테스트 (특히 거버넌스 관련)
go test -short -count=1 ./wemix/...
go test -short -count=1 ./cmd/gwemix/...

# 4. 시뮬레이션 백엔드 테스트 (전체 거버넌스 흐름)
go test -count=1 ./wemix/bind/backends/...

# 5. 거버넌스 컨트랙트 자체 테스트 (hardhat/foundry)
cd wemix/governance-contract/test && <테스트 명령>
```

### 검증 항목 체크리스트

- [ ] Solidity 소스 변경 — UUPS 호환성 유지 (스토리지 레이아웃 보존)
- [ ] solc 0.8.6, 해당 빌드 그룹의 OpenZeppelin 릴리스로 컴파일 성공
- [ ] 생성기로 `wemix/bind/gen_*_abi.go` 재생성 (수동 편집 흔적 없음)
- [ ] `TestBindingsMatchSources` 통과
- [ ] `wemix/admin.go`의 신규 호출이 `Registry` 경유 (주소 하드코딩 없음)
- [ ] 신규 EnvStorage 키 도입 시 거버넌스 투표 시나리오 문서화
- [ ] 하드포크 게이팅 필요 시 `params/config.go` 4종 갱신 (필드/Is*/CheckConfigForkOrder/CheckCompatible)
- [ ] `make gwemix` 빌드 통과
- [ ] `make lint` 통과
- [ ] `make test-short` 통과
- [ ] 거버넌스 시뮬레이션 테스트 통과 (`wemix/bind/backends/wemix_simulated_test.go`)
- [ ] 운영 네트워크 영향 시 배포 절차서 작성 (거버넌스 투표 / 업그레이드 순서)

### 상세 참조

- 거버넌스 컨트랙트 흐름: `.claude/docs/GOVERNANCE_FLOW.md`
- 개발 가이드 (하드포크/Fee Delegation/Brioche 등): `.claude/docs/CLAUDE_DEV_GUIDE.md`
- 빌드 파일 목록: `.claude/docs/BUILD_SOURCE_FILES.md`
- 리뷰 가이드: `.claude/docs/REVIEW_GUIDE.md`
