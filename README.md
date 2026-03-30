# ENCOR

## Overview
ENCOR is a privacy-first, FHE-powered platform that transforms personal goals into competitive, gamified experiences. Users can set goals, join challenges, submit proofs, and earn rewards—without revealing sensitive data. By combining social accountability, economic incentives, and confidential computation, ENCOR enables trust-minimized self-improvement.

---

## Problem
Current goal-tracking and fitness platforms require users to expose personal data or rely on centralized systems. This creates privacy concerns and reduces trust in competitive or reward-based environments. Additionally, existing systems lack strong incentives and are prone to cheating when rewards are involved.

---

## 💡 Solution
ENCOR introduces a trust-minimized system where:
- Users participate in goal-based challenges with stakes
- Progress is verified through proofs and community validation
- Sensitive data remains encrypted using FHE
- Rewards are distributed based on verified outcomes

---

## [Detailed Doc](https://docs.fileverse.io/document/cg2CpdPDXzkRdfkCmrHtQ6)

## 🔥 Features
- 🎯 Create and join goal-based challenges  
- 💰 Stake-based participation and rewards  
- 📸 Proof submission  
- 🛡️ Anti-cheat via staking + slashing  
- 👥 Peer verification / dispute system  
- 🔐 Privacy-preserving verification (FHE)  
- 🔮 Prediction mechanisms  

---

## 🧠 How It Works
1. **Create Challenge** – Define goal, duration, and stake  
2. **Join Challenge** – Users deposit stake to participate  
3. **Submit Proof** – Upload proof of completion (image/link)  
4. **Verify** – Peer validation or system checks  
5. **Reward Distribution** – Winners receive rewards, dishonest users are penalized  
6. **Prediction Mechanism** - Predict on whether it will be completed or not

---

## 🏗️ Tech Stack
- **Frontend:** React, Vite, Wagmi, RainbowKit  
- **Smart Contracts:** Solidity 
- **Privacy Layer:** FHE  

---

## ⚙️ Architecture
- **Challenge Contract:** Handles creation, participation, and rewards  
- **Verification Layer:** Manages proof validation and disputes  
- **Storage Layer:** Stores proof hashes and metadata  
- **Privacy Layer:** Enables encrypted computation for verification  

---
