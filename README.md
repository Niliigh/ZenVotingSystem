# ZenProposalSystem

ZenProposalSystem is a decentralized voting and proposal management smart contract built on ZenChain Testnet.
It enables community members to create, vote, like, and comment on proposals in a transparent and tamper-proof way.

✨ Features

📝 Create Proposals – Any user can submit new proposals with title, description, and extra data.

✅ Voting – Community members can vote on proposals (one vote per user).

❤️ Likes – Users can like proposals to support ideas.

💬 Comments – Engage in discussions directly under each proposal.

🔒 Ownership – Contract owner can initialize default proposals.

🌐 On-Chain Transparency – All interactions are permanently recorded on ZenChain.


🚀 Getting Started

Prerequisites

MetaMask or any EVM-compatible wallet.

Node.js and a local server if testing frontend.


Deployment

1. Deploy ZenProposalSystem.sol to ZenChain Testnet

Network: ZenChain Testnet

RPC: https://zenchain-testnet.api.onfinality.io/public

Chain ID: 8408

Currency Symbol: ZTC



2. Copy the deployed contract address and update it in script.js.


3. Export the ABI from Remix and save it as abi.js inside the project.



Frontend Usage

Run a simple HTTP server (e.g. npx serve) in the project folder.

Open the app in your browser.

Connect wallet using MetaMask.

Start creating, voting, and commenting on proposals.


🛠 Tech Stack

Solidity (0.8.x) – Smart contract logic

Ethers.js – Wallet connection & contract interaction

HTML / CSS / JS – Minimal frontend
