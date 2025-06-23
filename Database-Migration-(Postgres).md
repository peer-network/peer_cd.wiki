# PostgreSQL Database Migration

## This page details the process and links to the code to safely migrate the main PostgreSQL Database

To backup and migrate changes to the PostgreSQL database to help with data integrity and reliability. 


## Servers involved:

| Component | Description |
|----------|-------------|
| [`ecs-peer-web-testing`] The  main Backend server | Main GraphQL API: users, content, chat, wallet, moderation |
| [`ecs-admin-testing`] The PostgreSQL Database server | PostgreSQL database |
| [`otc-testing`] The jump host for both other servers  | Admin tools |

SSH Key ed25519: php-db-migr8



