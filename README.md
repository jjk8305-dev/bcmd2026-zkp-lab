# ZKP Anonymous Credential Lab

익명 나이 인증을 위한 영지식증명(ZKP) 실습 프로젝트입니다.  
**Rust(Arkworks)** 로 증명을 생성하고, **Solidity(Hardhat)** 로 이더리움에서 검증합니다.

---

## 전체 구조

```
bcmd2026-kp-lab/
├── zkp/                        # [Rust] ZKP 증명 생성기
│   ├── Cargo.toml              # Arkworks 의존성 (ark-groth16, ark-bn254, ark-crypto-primitives …)
│   └── src/
│       └── main.rs             # CredentialCircuit + 4-케이스 cargo test + JSON 내보내기
│
├── contracts/                  # [Solidity] 온체인 검증기
│   ├── contracts/
│   │   └── Verifier.sol        # 범용 Groth16 검증 컨트랙트 — VK를 생성자 인자로 받음
│   ├── scripts/
│   │   └── deploy.js           # vk.json을 읽어 VK와 함께 배포
│   ├── test/
│   │   └── Verifier.test.js    # Hardhat 테스트 (유효 증명 / A↔C 변조 / 잘못된 public input)
│   ├── hardhat.config.js
│   ├── proof.json              # cargo run 이 생성 (G1/G2 좌표, 10진 문자열)
│   └── vk.json                 # cargo run 이 생성 (alpha/beta/gamma/delta/ic)
│
├── .gitignore
└── README.md
```

---

## 작동 원리

### 증명하는 명제

> **"나의 출생연도와 비밀값을 공개하지 않고,  
>    ① 발급 기관이 발행한 크리덴셜 보유자임을  
>    ② 기준 연도(threshold_year) 이전 출생임을 동시에 증명한다."**

### 회로 설계 — CredentialCircuit (R1CS)

```
Public  inputs  : threshold_year, registry[0], registry[1], registry[2], registry[3]
Private witness : birth_year, randomness

제약 ①  commit = Poseidon(birth_year, randomness)
        → 출생연도를 해시로 감춘 커밋값 생성 (in-circuit Poseidon)

제약 ②  commit ∈ {registry[0], …, registry[3]}   (selector bits 방식)
        → s[i] ∈ {0,1},  Σ s[i] = 1,  Σ s[i]·registry[i] = commit
        → "어느 슬롯에 있는지"는 공개하지 않고 membership 만 증명

제약 ③  birth_year ≤ threshold_year   (8-bit range proof)
        → diff = threshold - birth_year
        → diff = b0·1 + b1·2 + … + b7·128  (8-bit 분해)
        → 각 bi ∈ {0,1}
        → diff ∈ [0, 255]  ⟺  threshold - birth_year ≤ 255
        → birth_year > threshold 이면 diff = PRIME - (birth_year - threshold)
          → 8-bit 범위 위반 → 증명 불가
```

### Groth16 온체인 검증 흐름

| 단계 | 위치 | 내용 |
|------|------|------|
| Setup | Rust | CRS (Common Reference String) 생성 → pk, vk |
| Prove | Rust | birth_year · randomness 를 witness 로 넣어 π = (A, B, C) 생성 |
| Export | Rust → JSON | `vk.json`, `proof.json` 파일로 저장 |
| Deploy | Hardhat | `Verifier(alpha, beta, gamma, delta, ic)` — **VK를 생성자 인자로 전달** |
| Verify | Solidity | `e(A,B)·e(-α,β)·e(-vk_x,γ)·e(-C,δ) = 1` 페어링 검증 |

### EVM 프리컴파일 (BN254)

| 주소 | 역할 |
|------|------|
| `0x06` | ecAdd — G1 타원곡선 점 덧셈 |
| `0x07` | ecMul — G1 스칼라 곱셈 |
| `0x08` | ecPairing — 4쌍 페어링 체크 |

### 범용 검증기 (Generic Verifier) 설계

기존의 VK-하드코딩 방식과 달리, VK를 생성자 인자로 받아 온체인에 등록합니다.  
동일한 컨트랙트 코드를 **어떤 Groth16 회로에도 재사용**할 수 있습니다.

```
배포 시: Verifier(alpha, beta, gamma, delta, ic[])
              └─── vk.json 에서 읽어 ethers.js로 전달

검증 시: verify(proof, publicInputs)
              └─── 저장된 VK로 페어링 검사
```

---

## 4가지 보안 케이스

| 케이스 | 설명 | cargo test 결과 | Hardhat 결과 |
|--------|------|----------------|-------------|
| **정상** (birth=1998, idx=1) | 등록된 커밋, 나이 충족 | PASS ✓ | `verify()` = true |
| **비회원** (randomness 불일치) | commit ∉ registry → 회로 불만족 | 거부 ✗ | 증명 생성 불가 |
| **미성년** (birth=2006) | diff = PRIME-3 → 8-bit 위반 | 거부 ✗ | 증명 생성 불가 |
| **입력 변조** (A↔C 교체) | 페어링 등식 파괴 | FAIL ✗ | `verify()` = false |

> **FAIL / 거부 결과가 정상입니다.** 보안이 올바르게 작동하는 것을 보여줍니다.

---

## 실행 방법

### 사전 요구사항

- [Rust](https://rustup.rs/) 1.70+
- [Node.js](https://nodejs.org/) 18+

### 1. ZKP 증명 생성 (Rust)

```bash
cd zkp
cargo run
```

실행 후 `../contracts/vk.json`, `../contracts/proof.json` 이 자동 생성됩니다.

```
╔══════════════════════════════════════════════════════════════════════╗
║    익명 크리덴셜 ZKP  (Poseidon + Registry + Range, Groth16/BN254)  ║
╚══════════════════════════════════════════════════════════════════════╝
  ┌──────────────────────────┬──────────────┬─────────────────────────┐
  │   케이스                  │   증명 생성   │   검증 결과             │
  ├──────────────────────────┼──────────────┼─────────────────────────┤
  │ 정상 (1998년, idx=1)       │ 성공         │ PASS  ✓                 │
  │ 비회원 (위조 Proof)         │ 위조 시도    │ FAIL  ✗                 │
  │ 미성년 (2006년, range 위반) │ 생성 거부    │ 거부  ✗                 │
  │ 입력 변조 (A↔C 교체)        │ 조작 시도    │ FAIL  ✗                 │
  └──────────────────────────┴──────────────┴─────────────────────────┘
  [Export] ../contracts/vk.json  ✓
  [Export] ../contracts/proof.json ✓
```

### 2. cargo test (4-케이스 유닛 테스트)

```bash
cd zkp
cargo test -- --test-output immediate
```

예상 출력:

```
test tests::test_정상_valid_credential       ... ok
test tests::test_비회원_commit_not_in_registry ... ok
test tests::test_미성년_underage              ... ok
test tests::test_입력변조_tampered_proof       ... ok

test result: ok. 4 passed; 0 failed
```

### 3. 온체인 검증 (Hardhat)

```bash
cd contracts
npm install
npm test
```

예상 출력:

```
  Verifier — 범용 Groth16 (VK 생성자 인자)
    ✓ 컨트랙트 배포 성공 (VK 생성자 인자로 전달)
    ✓ 정상: 유효 크리덴셜 증명 검증 통과
    ✓ 입력 변조: A↔C 교체 → 페어링 등식 실패로 거부
    ✓ 잘못된 public input(threshold=2000) → 거부

  4 passing
```

### 4. 기준 연도 변경 방법

[zkp/src/main.rs](zkp/src/main.rs) 의 `threshold` 값 수정:

```rust
let threshold: u64 = 2003;  // 원하는 기준 연도로 변경
```

그 뒤 `cargo run` 을 다시 실행하면 새 VK와 증명이 자동 내보내집니다.  
Hardhat 배포 시 `vk.json` 의 최신 값이 자동으로 사용됩니다. **Verifier.sol 수정 불필요.**

---

## 핵심 파일 설명

### `zkp/src/main.rs`

| 함수 / 구조체 | 역할 |
|--------------|------|
| `CredentialCircuit` | R1CS 회로 — Poseidon 커밋 + Registry 멤버십 + 8-bit range |
| `poseidon_config()` | BN254 Fr 필드용 Poseidon 파라미터 (rate=2, α=5) |
| `poseidon_commit()` | 오프-회로 Poseidon(birth_year, randomness) 계산 |
| `fq_dec() / fr_dec()` | BN254 필드 원소 → 10진 문자열 변환 (JSON 직렬화용) |
| `export_artifacts()` | VK + Proof → `vk.json` / `proof.json` 저장 |
| `main()` | 4-케이스 실행 + JSON 내보내기 |
| `tests::*` | 4가지 cargo test 케이스 |

### `contracts/contracts/Verifier.sol`

| 함수 | 역할 |
|------|------|
| `constructor(alpha, beta, gamma, delta, ic[])` | VK를 인자로 받아 스토리지에 등록 |
| `verify(proof, publicInputs)` | 증명 검증 진입점 — vk_x 계산 후 페어링 |
| `_pairingCheck()` | EVM 프리컴파일 `0x08` 호출 — 4쌍 pairing |
| `_ecMul()` | EVM 프리컴파일 `0x07` — G1 스칼라 곱 |
| `_ecAdd()` | EVM 프리컴파일 `0x06` — G1 점 덧셈 |
| `_negate()` | G1 점 y 좌표 부호 반전 (BN254 위의 additive inverse) |

### `contracts/vk.json` / `contracts/proof.json`

`cargo run` 이 자동 생성. 모든 필드 값은 10진 문자열(BigUint).

```json
// vk.json
{
  "alpha": ["x", "y"],
  "beta":  [["x.c0","x.c1"], ["y.c0","y.c1"]],
  "gamma": [["x.c0","x.c1"], ["y.c0","y.c1"]],
  "delta": [["x.c0","x.c1"], ["y.c0","y.c1"]],
  "ic":    [["x","y"], … ]   // 6개 (1 + 1 + 4 public inputs)
}

// proof.json
{
  "a": ["x","y"],
  "b": [["x.c0","x.c1"], ["y.c0","y.c1"]],
  "c": ["x","y"],
  "public_inputs": ["threshold", "reg0", "reg1", "reg2", "reg3"]
}
```

---

## 기술 스택

| 구분 | 라이브러리 / 도구 |
|------|-----------------|
| ZKP 시스템 | [Arkworks](https://github.com/arkworks-rs) — `ark-groth16`, `ark-r1cs-std`, `ark-crypto-primitives` |
| 해시 함수 | Poseidon (`ark-crypto-primitives` sponge, rate=2, α=5, BN254 Fr) |
| 타원곡선 | BN254 (bn128) — Ethereum 호환 페어링 곡선 |
| 스마트컨트랙트 | Solidity 0.8.24 |
| 개발 프레임워크 | Hardhat v2 (CommonJS) + Chai |

---

## 라이선스

MIT
