# Lab 03 — SpeedRun Ethereum (Challenges #0 – #5)

- **Sinh viên:** Nguyễn Phạm Trí Viễn
- **MSSV:** `23120107`
- **Repository:** https://github.com/nguyenphamtrivien-lab/Lab03-SpeedRunEthereum
- **Nền tảng:** [SpeedRun Ethereum](https://speedrunethereum.com/)
- **Mạng triển khai:** Ethereum Sepolia Testnet (`chainId: 11155111`)
- **Framework:** Scaffold-ETH 2 (Hardhat + Next.js)

## Tổng kết 6 Challenge (0 → 5)

| # | Challenge | Thư mục | Unit Tests | Contract chính (Sepolia Etherscan) | Live Frontend (Vercel) |
|---|---|---|---|---|---|
| **0** | **Tokenization** | `challenge-0-tokenization` | 3/3 pass | [`0xa711dd...e9428`](https://sepolia.etherscan.io/address/0xa711dd39cc5636510f7d73b60f74c83e7c1e9428) (`YourCollectible`) | https://lab03-ch0-tokenization-23120107.vercel.app |
| **1** | **Crowdfunding** | `challenge-1-crowdfunding` | 13/13 pass | [`0x4edc08...dc92d`](https://sepolia.etherscan.io/address/0x4edc08697f46478051b951515664fa5de67dc92d) (`CrowdFund`) | https://lab03-ch1-crowdfunding-23120107.vercel.app |
| **2** | **Token Vendor** | `challenge-2-token-vendor` | 13/13 pass | [`0x0bd56f...77353`](https://sepolia.etherscan.io/address/0x0bd56f7d3197265edc19d4e229a810c7bf277353) (`Vendor`) | https://lab03-ch2-vendor-23120107.vercel.app |
| **3** | **Dice Game** | `challenge-3-dice-game` | 8/8 pass | [`0x750b85...3743c`](https://sepolia.etherscan.io/address/0x750b855dcde7eff8a07a1a52a1c924c7b633743c) (`RiggedRoll`) | https://lab03-ch3-dice-23120107.vercel.app |
| **4** | **Build a DEX** | `challenge-4-dex` | 12/12 pass | [`0xd04117...c3576`](https://sepolia.etherscan.io/address/0xd04117531f2a7b4be2dab9fe717fc2c79c0c3576) (`DEX`) | https://lab03-ch4-dex-23120107.vercel.app |
| **5** | **Oracles** | `challenge-5-oracles` | 81/81 pass | [`0xcc448d...d56b6`](https://sepolia.etherscan.io/address/0xcc448d4028d8f96c1488a36bf826887e290d56b6) (`OptimisticOracle`) | https://lab03-ch5-oracles-23120107.vercel.app |

**Tổng cộng:** **130/130** unit tests pass.

### Danh sách đầy đủ các Contract phụ đã deploy trên Sepolia
- **Challenge #1:** `FundingRecipient` — `0xdcdf46b6c3b8f65864815973e6feabce7b5e4fdc`
- **Challenge #2:** `YourToken` — `0x3cd1f1f1b4c18f30f8c7231f99f63b9bec76a0f3`
- **Challenge #3:** `DiceGame` — `0x595e1ab7675d9d834242c63e230547a8184218bd`
- **Challenge #4:** `Balloons` — `0x8f5b1f55d1696ee6197b46a8fcb8884bb9854015`
- **Challenge #5:** `WhitelistOracle` — `0x7f30ad3df76a1715f9028777a5e28b8aafa8db67`, `ORA` — `0x0187f461e3c23de74e97d63a4ff55649c2c834a6`, `StakingOracle` — `0x9eae54a77428990e55aec80b3af9c3c3c91668c9`, `Decider` — `0xeb0dee952539e5a248e6a9d07f47700a51654a50`
