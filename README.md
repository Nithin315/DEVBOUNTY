# DevBounty

DevBounty is a simple on-chain bounty board where users can post bounties, others can submit their work, and rewards are automatically distributed when the work is approved all handled by smart contracts.

It’s a great project for learning Solidity and Foundry while building something practical and real.

## Overview

DevBounty is a decentralized way to manage bounties  no middlemen, no trust required.
Everything happens through verified smart contract logic.

Here’s how it works:

Anyone can create a bounty and attach ETH as a reward.

Other users can submit their work with proof (like a GitHub link).

The bounty creator reviews and approves a submission.

Once approved, the smart contract automatically sends the ETH reward.

The bounty is then marked as closed.

It’s that simple — fully transparent and on-chain.

## Smart Contract Architecture

DevBounty can start as a single-contract project, with room to grow into a modular system later.

1️⃣ DevBounty.sol (Main Contract)

This is the core of the system — everything happens here.

What it does:

Allows users to create bounties and lock ETH as rewards.

Lets contributors submit their work with a description or proof link.

Allows the bounty creator to approve a submission and pay the contributor automatically.

Enables bounty creators to cancel unclaimed bounties and reclaim their ETH.

Core Responsibilities:

Store and manage all bounty data (title, description, creator, reward amount, etc.)

Handle ETH transfers securely using payable functions.

Track submissions linked to each bounty.

Maintain bounty status: Active, Completed, or Cancelled.

Emit events for every important action (creation, submission, approval).

This contract teaches the core of Solidity — state management, ownership, mappings, and fund handling.

2️⃣ (Optional) BountyFactory.sol

This is an advanced step for later.
Instead of managing all bounties inside one contract, the factory deploys a new contract for each bounty.

What it does:

Deploys new bounty instances dynamically.

Keeps track of all bounty contract addresses.

Helps scale the system for larger use cases.

You can skip this for now — it’s useful when you want to explore modular design patterns or factory deployment logic.

3️⃣ (Optional) Escrow or Treasury Contract

This can be added in the future for extra security.
It acts as a vault that holds all ETH until the approval step.

What it does:

Manages funds separately from the main contract.

Allows smoother fund transfers and better separation of concerns.

Useful if you later add ERC20 or token-based rewards.

 ## Example Flow

Alice creates a bounty called “Write documentation for my project” and deposits 0.05 ETH.

Bob finds it interesting and submits his write-up with a GitHub link.

Alice checks it, approves it, and the contract automatically sends 0.05 ETH to Bob.

The bounty is now closed forever — all verified on-chain.

## Tech Stack

Solidity – Core contract logic

Foundry – Compilation, testing, deployment

Anvil – Local blockchain for testing

ETH – Used for funding and rewarding

## How to Run Locally

Install Foundry

curl -L https://foundry.paradigm.xyz | bash
foundryup


Build contracts

forge build


Run tests

forge test


Deploy locally

anvil
forge script script/Deploy.s.sol --fork-url http://localhost:8545 --broadcast

🔮 Future Improvements

Once you complete the base contract, you can extend DevBounty with features like:

Supporting ERC20 token rewards.

Adding bounty deadlines or auto-expiration.

Multiple winners per bounty.

NFT certificates for completed bounties.

Frontend dashboard to view and interact with all bounties.

