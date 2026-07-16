<div align="center">
  <h1>👋 Hello, I'm Nikhil</h1>
  <h3>Software Engineer</h3>
</div>

## About Me

Hey, I'm Nikhil!  
I'm a software engineer who loves tinkering with applied AI and distributed systems (Rust is my go‑to). Most of my time goes into open‑source projects where I focus on:

- Making sure models and systems actually *work right*  
- Squeezing out every bit of performance  
- Building tools that make life easier for other devs  

Outside of coding, I’m usually exploring new tech, learning something fresh, or just hacking together ideas for fun.


## Tech Stack

### Frontend Development
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?style=flat-square&logo=chainlink&logoColor=white)
![Hugging Face](https://img.shields.io/badge/-Hugging_Face-FFCC00?style=flat-square&logo=huggingface&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/-Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)



### Blockchain Development
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=Node.js&logoColor=white)
![Solana](https://img.shields.io/badge/solana-%236C2DC7.svg?style=flat-square&logo=solana&logoColor=white)
![Anchor](https://img.shields.io/badge/Anchor-0077FF?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNzIiIGhlaWdodD0iNzIiIHZpZXdCb3g9IjAgMCA3MiA3MiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48Y2lyY2xlIGN4PSIzNiIgY3k9IjM2IiByPSIzNiIgZmlsbD0iI0ZGRiIvPjxwYXRoIGQ9Ik0zNiAxNUM0Ni41MDQgMTUgNTUgMjMuNDk2IDU1IDM0QzU1IDQ0LjUwNCA0Ni41MDQgNTMgMzYgNTNDMjUuNDk2IDUzIDE3IDQ0LjUwNCAxNyAzNEMxNyAyMy40OTYgMjUuNDk2IDE1IDM2IDE1Wk0zNiAxOUMyNy4xNjIgMTkgMjEgMjUuMTYyIDIxIDM0QzIxIDQyLjgzOCAyNy4xNjIgNDkgMzYgNDlDNDUuODM4IDQ5IDUyIDQyLjgzOCA1MiAzNEM1MiAyNS4xNjIgNDUuODM4IDE5IDM2IDE5WiIgZmlsbD0iIzAwN0ZGRiIvPjwvc3ZnPg==)

## Featured Projects

## [Tapio](https://github.com/swaploard/tapio)
Tapio is a RAG (Retrieval Augmented Generation) tool for extracting, processing, and querying information from websites like Migri.fi (Finnish Immigration Service). It provides complete workflow capabilities including web crawling, content parsing, vectorization, and an interactive chatbot interface.

| Problem Solved                         | Pull Request Link                                   |
|----------------------------------------|-----------------------------------------------------|
| The changes span three key areas: parsing, chunking, and embeddings. Together, they aim to produce cleaner input data, more context-aware chunks, and stronger semantic representations, all of which are critical for a high-quality RAG system.            | [PR #57](https://github.com/Finntegrate/tapio/pull/57) |
| Implementing an evaluation harness. Introduces a comprehensive evaluation framework for Tapio’s RAG pipeline, designed to systematically measure and improve retrieval quality, answer correctness, safety, and conversational performance. The goal is to move beyond ad-hoc testing and establish a repeatable, production-grade evaluation setup that provides clear signals on system performance and regression.             | [PR #58](https://github.com/Finntegrate/tapio/pull/58) |


## Solana Staking Platform
A comprehensive staking platform built on the Solana blockchain, enabling users to stake SOL tokens, earn rewards, and manage staking positions through a modern web interface.
STAKING_PROGRAM_DEVNET=8iVfFoXD5THP7XJKwSDGEyK72Basc983p8fDpzUK9brN

**Key Features:**
- **Multiple Staking Pools** - Support for different staking pools with varying APY rates and terms
- **Real-time Data** - Indexed blockchain state for instant data queries
- **Position Management** - Track and manage active staking positions
- **Reward Tracking** - Monitor pending and claimed rewards
- **Responsive UI** - Desktop and mobile optimized interface
- **Wallet Integration** - Support for popular Solana wallets (Phantom, Solflare, etc.)
- **Exactly-Once Processing** - Guaranteed reliable transaction ingestion with recovery mechanisms

## Tech Stack

### Frontend
- **Framework**: Next.js 16+ with React 19+
- **UI Components**: Radix UI
- **Styling**: TailwindCSS with PostCSS
- **Web3**: Coral-xyz Anchor SDK, Solana Web3.js
- **Wallet Adapter**: Solana Wallet Adapter React

### Backend/Indexer
- **Language**: TypeScript with Node.js
- **Runtime**: tsx for development
- **Database**: PostgreSQL with Prisma ORM
- **Blockchain Interaction**: Coral-xyz Anchor, Solana Web3.js
- **Logging**: Pino logger
- **Architecture**: Background job-based with RPC failover and retry mechanisms

### Smart Contracts
- **Language**: Rust
- **Framework**: Anchor (Solana program development framework)
- **SPL Tokens**: Solana Program Library for token operations
- **Compilation**: Solana BPF (sBPF)

### Build & Tooling
- **Package Manager**: Yarn/pnpm
- **Rust Toolchain**: Managed via `rust-toolchain.toml`
- **Testing**: Mocha + TypeScript, ts-mocha
- **Code Quality**: Prettier for formatting

---

## NFT Marketplace
A decentralized NFT marketplace enabling users to mint, buy, sell, and trade unique digital assets.
MARKETPLACE_ADDRESS_SEPOLIA="0xfE11460b8AA1A3Ac5218AEe9C7CE204773CD690C"

**Key Features:**
- NFT Minting with Metadata Support
- Buy/Sell NFTs with Multiple Payment Options
- Advanced Search & Filter System
- Real-time Price Updates
- Collection Management
- Royalty System for Creators
- Auction Mechanism

**Tech Stack:**
- Smart Contracts: Solidity, OpenZeppelin (ERC1155)
- Frontend: React, Next.js, TypeScript, Tailwind CSS
- Web3 Integration: Wagmi, Ethers.js
- Testing & Deployment: Foundry
- IPFS for Metadata Storage

🔗 [Live Demo](https://zk-marketplace.vercel.app/)
📱 [GitHub Repo](https://github.com/swaploard/Blockchain-bridge/tree/main)

---

### Public Contribution Activity

| Type                    | Link                                                                                                                                           |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
|  All Contributions    | [https://github.com/swaploard](https://github.com/swaploard)                                                                                   |
|  Pull Requests        | [https://github.com/pulls?q=is%3Apr+author%3Aswaploard](https://github.com/pulls?q=is%3Apr+author%3Aswaploard)                                 |
|  Issues & Discussions | [https://github.com/issues?q=is%3Aissue+author%3Aswaploard](https://github.com/issues?q=is%3Aissue+author%3Aswaploard)                         |
|  Code Reviews         | [https://github.com/search?q=reviewed-by%3Aswaploard&type=pullrequests](https://github.com/search?q=reviewed-by%3Aswaploard&type=pullrequests) |

---

## Connect With Me
<div align="left">
  [Portfolio](https://portfolio-swaploards-projects.vercel.app/)
  [Calendly](https://calendly.com/nikhil876706/new-meeting)
</div>
