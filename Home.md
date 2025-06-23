# Welcome to Continuous Deployment (CD) Wiki for **Peer Network** 

### This page serves as the single orientation/explainer point for **new developers**, and **internal contributors**, working across the project’s backend.

---

## 🚀 What is Peer Network?

Peer Network is a blockchain-integrated social network where users post content, earn tokens, Chat, and importantly (Monetize Participation).

---

## 🧱 Architecture Overview

The system is made up of multiple coordinated repositories:

| Component | Description |
|----------|-------------|
| [`peer_backend`](https://github.com/peer-network/peer_backend) | Main GraphQL API: users, content, chat, wallet, moderation |
| [`peer_android_frontend`](https://github.com/peer-network/peer_android_frontend) | Kotlin-based native Android app |
| [`peer_ios_frontend`](https://github.com/peer-network/peer_ios_frontend) | Swift-based native iOS app |
| [`peer_web_frontend`](https://github.com/peer-network/peer_web_frontend) | Web client for browser access |
| [`solana_client`](https://github.com/peer-network/solana_client) | Blockchain integration via Solana smart contracts |

Each client connects to the backend via GraphQL, and the backend handles blockchain interaction and rewards.


### This 

ssh ubuntu@172.16.10.194 -oProxyCommand="ssh ubuntu@172.16.0.17  -i ./.ssh/php-db-migr8 -W %h:%p" -i ./.ssh/php-db-migr8

ssh ubuntu@172.16.10.240 -oProxyCommand="ssh ubuntu@172.16.0.17  -i ./.ssh/php-db-migr8 -W %h:%p" -i ./.ssh/php-db-migr8