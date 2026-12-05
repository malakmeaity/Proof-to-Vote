# 🗳️ Proof-to-Vote

**A blockchain and NFT-based e-voting system for university student elections.**

Proof-to-Vote uses non-transferable voter-identity NFTs and Solidity smart contracts to make student elections secure, transparent and auditable. A student can vote only after passing login, KYC approval, wallet verification and an on-chain NFT check, and the smart contract enforces one vote per wallet.

> Graduation project, B.Sc. Computer Science (Cybersecurity), AASTMT, 2026.

![Solidity](https://img.shields.io/badge/Solidity-363636?logo=solidity&logoColor=white)
![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?logo=ethereum&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![MetaMask](https://img.shields.io/badge/MetaMask-F6851B?logo=metamask&logoColor=white)
![Truffle](https://img.shields.io/badge/Truffle-5E464D)

## The problem

Traditional university voting relies on centralized systems. Counting and verification depend on administrators, transparency is limited, and records can be modified without anyone noticing. Proof-to-Vote moves the trust-critical parts (voter eligibility, vote recording and counting) onto a blockchain, while keeping private student data off-chain.

## Key features

- Student registration with admin **KYC approval** (login stays blocked until approved)
- **Non-transferable voter-identity NFT** minted to each approved student's wallet
- **MetaMask wallet authentication** with a wallet-match check against the registered wallet
- **One student, one vote**, enforced by the smart contract
- Admin controls for adding candidates and setting the exact voting window, locked once voting starts
- **Live results dashboard** read directly from the smart contract
- **Audit trail** storing wallet, candidate ID, proof hash and transaction hash for each vote

## How it works

1. **Register:** the student submits voter ID, student ID, university email, wallet address and password. The backend validates the data and checks for duplicates. The account starts with *pending* KYC.
2. **KYC approval:** an admin approves or rejects the student.
3. **NFT issuance:** the admin mints a voter-identity NFT to the approved wallet through MetaMask. The token ID is recorded in MySQL.
4. **Login and wallet check:** the student logs in (JWT) and connects MetaMask. The connected wallet must match the registered one.
5. **Vote:** the student picks a candidate and confirms the transaction in MetaMask.
6. **On-chain validation:** the contract checks the voting period, candidate ID, NFT ownership and that the wallet has not voted, then records the vote.
7. **Audit and results:** the vote proof is stored in the audit table and the results dashboard updates from on-chain data.

![Proof-to-Vote workflow](docs/screenshots/workflow.png)

## Architecture

A hybrid design: private data stays off-chain, and the voting process happens on-chain.

![System architecture](docs/screenshots/architecture.png)

| Layer | Technology | Role |
|---|---|---|
| Frontend | HTML, CSS, JavaScript, Web3.js | Registration, login, voting, admin and results pages; MetaMask integration |
| Backend | FastAPI (Python), JWT | Authentication, registration, KYC, audit API |
| Database | MySQL | Users, KYC status, NFT token IDs, vote audit records |
| Blockchain | Solidity, Ethereum (Ganache), Truffle | `Voting` and `VoterIdentityNFT` smart contracts |
| Wallet | MetaMask | Signs admin and voter transactions |

### Smart contracts

- **VoterIdentityNFT**: owner-only `mint()` creates one identity NFT per wallet (duplicate mints are rejected) and exposes no transfer functions, so the identity cannot be sold or shared.
- **Voting**: `addCandidate()` is owner-only and blocked after the election starts. `vote()` requires an active voting period, a valid candidate, ownership of a voter NFT, and that the wallet has not already voted. Vote counts are stored on-chain.

### Backend API

| Route | Purpose |
|---|---|
| `/register` | Create a new voter account (KYC starts as pending) |
| `/login` | Authenticate and return a JWT |
| `/voters` | Admin: list registered voters |
| `/voters/{voter_id}/kyc` | Admin: approve or reject a voter |
| `/voters/{voter_id}/nft` | Save the minted NFT token ID |
| `/audit` | Store vote proof data |
| `/stats` | System statistics |

## Screenshots

### Landing page
![Landing page](docs/screenshots/landing.png)

### Student registration
New accounts start with pending KYC and cannot log in until an admin approves them.

![Registration](docs/screenshots/register.png)

### Admin dashboard
Admins add candidates, set the voting window, approve KYC and mint voter-identity NFTs.

![Admin dashboard](docs/screenshots/admin-dashboard.png)

### Voting page
The identity NFT is verified on-chain before the ballot is enabled.

![Voting page](docs/screenshots/voting-page.png)

### Vote receipt
After MetaMask confirmation the voter receives the transaction hash and proof hash.

![Vote receipt](docs/screenshots/vote-receipt.png)

### Live results
Candidate totals are read directly from the smart contract.

![Results dashboard](docs/screenshots/results-dashboard.png)

### Fraud prevention in action
A second vote from the same wallet is rejected by the smart contract:

![Double vote rejected](docs/screenshots/double-vote-rejected.png)

A wallet without a voter NFT cannot vote:

![No NFT blocked](docs/screenshots/no-nft-blocked.png)

## Security

Security is enforced in both the web layer and the blockchain layer. A vote is accepted only after login, KYC, wallet, NFT and smart contract checks all pass.

| Threat | Mitigation |
|---|---|
| Unapproved voter login | KYC status blocks pending or rejected voters |
| Wrong wallet / identity fraud | Registered wallet must match the connected MetaMask wallet |
| Voting without an NFT | Contract requires voter-NFT ownership |
| Double voting | Contract allows one vote per wallet |
| Voting outside the election window | Contract checks start and end times |
| Unauthorized admin actions | `onlyOwner` on contract functions; the admin page also requires the correct MetaMask wallet |
| Voting identity sharing or selling | NFT has no transfer functions |
| Duplicate registration | Unique voter ID, email, student ID and wallet in the database |
| SQL injection | Parameterized queries; tested payloads were rejected |
| Direct access to protected pages | Valid JWT and role check required |
| Vote proof tampering | Audit table stores proof hash and transaction hash |

### Test results

All functional tests (registration, admin login, KYC approval, NFT minting, voter login, vote submission, results dashboard, audit records) and security tests (authentication and KYC, protected pages, SQL injection, admin wallet verification, voting period restriction, wrong wallet, no-NFT voting, double voting) passed in the local test environment.

## Getting started

### Prerequisites

- Node.js and npm
- Python 3 and MySQL
- [Truffle](https://trufflesuite.com/) and [Ganache](https://trufflesuite.com/ganache/)
- MetaMask browser extension

### Setup

```bash
git clone https://github.com/malakmeaity/proof-to-vote.git
cd proof-to-vote
```

**1. Blockchain**
1. Start Ganache (RPC `http://127.0.0.1:7545`, network ID 5777).
2. Compile and deploy the contracts:
   ```bash
   truffle compile
   truffle migrate --reset
   ```
   Contract artifacts and addresses are saved in `build/contracts`.
3. Add the Ganache network to MetaMask and import Ganache test accounts. Ganache Account 1 is the admin wallet.

**2. Database and backend**
1. Create the MySQL database and tables using `Database_API/schema.sql`.
2. Create `Database_API/.env` with your database and JWT settings.
3. Install dependencies and run the API:
   ```bash
   cd Database_API
   pip install -r requirements.txt
   uvicorn main:app --reload --port 8000
   ```

**3. Frontend**
Serve the frontend on port 8080 and open `http://127.0.0.1:8080`.

> ⚠️ Use only Ganache test accounts. Never import a real wallet's seed phrase or private key into a development environment, and never commit your `.env` file.

## Limitations and future work

This is an academic prototype, secure enough for a demo but **not production-ready**. Planned hardening:

- **Application:** hash all passwords with bcrypt, add rate limiting and account lockout, use HTTPS, add strict security headers
- **Tokens and input:** stronger JWT expiry, refresh tokens or secure cookies, more backend input validation, OWASP ZAP scans
- **Blockchain and audit:** deploy to the Sepolia testnet, store proofs on IPFS, verify audit transaction hashes against the chain, add more smart contract unit tests, audit contracts with Slither

## Author

**Malak Meaity**
Cybersecurity graduate, AASTMT (2026)
[LinkedIn](https://linkedin.com/in/malakmeaity) · [GitHub](https://github.com/malakmeaity)

## References

- ERC-721 Non-Fungible Token Standard, Ethereum Improvement Proposals
- A. S. Wadhwa, "Blockchain Voting System: An NFT-Based Approach," IJIRCST, vol. 12, no. 5, 2024
- Documentation: Solidity, FastAPI, MySQL, MetaMask, Truffle/Ganache, Web3.js
