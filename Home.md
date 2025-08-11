# Welcome to Continuous Deployment (CD) Wiki for **Peer Network** 

### This page serves as the single orientation/explainer point for DevOps and Administrators for Peer.

---

## 🚀 What is Peer Network?

Peer Network is a blockchain-integrated social network where users post content, earn tokens, Chat, and importantly (Monetize Participation).

---

## 🧱 Architecture Overview

The system is made up of multiple coordinated repositories:

| Component | Description |
|----------|-------------|
| [`peer_backend`](https://github.com/peer-network/peer_backend) | Main GraphQL API: users, content, chat, wallet, moderation |
| [`peer_backend_CI/CD`](https://github.com/peer-network/peer_backend_ci-cd) | Main DevOps repository |
| [`peer_cd`](https://github.com/peer-network/peer_cd) | This repo |

Each client connects to the backend via GraphQL, and the backend handles blockchain interaction and rewards.

## Peer CD

This repo is to facilitate automatic updates to the other back-end servers from DevOps.  This allows DevOps to push to this repo and have those changes apply to the **testing** environment of Peer.  There is a webhook monitoring this repo for any pushs to `dev` branch. The `main` branch pushes to **production** (when verified). 

The setup of the repo is part of how the webhook work and the placement of the scrips from DevOps.  

Each directory has a point where the code is copied (`rsync`) remotely or locally. 

## Format of Peer CD

Each directory contains a project.  The project needs to have all of the files: data, config, scripts, environment, and other.  One can have sub-directories in there as well (examples above).  If you have files that should not be versioned (`.env` or secrets), then document them in the wiki or have a text explaining what files do what.  Please be clear in what you want so we can help make your project work.

As of 04.08.2025
The directory structure is:

```.
├── mintbot
│   ├── scripts
│   └── secrets
├── monitoring-stack
│   ├── postman_collection
│   └── scripts
├── peer_cd_test_deploy
├── php-webhook
└── Python3_webhooK
```

Here is an example of tracked directories.  For `mintbot` there is a large set of logs that are not versioned, but need to be known.  Logs is a important part of the project and needs to be noted.
```
├── mintbot
│   ├── logs
│   │   ├── mint_20250728094801
│   │   ├── mint_20250728111201
│   │   ├── mint_20250728111501
...
│   │   ├── mint_20250809100001
│   │   ├── mint_20250810100001
│   │   └── mint_20250811100001
│   ├── scripts
│   └── secrets

```



### The current main projects are 
| Project | Description |
|----------|-------------|
|- `mintbot` | Mining token system check runs once a day at 10:00 CET |
|- `monitor-stack` | Postman check for the backend updates |
|- `php_webhook` | PHP Datebase monitor |
|- `Python3_webhook` & `peer_cd_test_deploy`| This is the deployment code for Peer CD |

#### Python3_webhook & peer_cd_test_deploy
These directories contain the webhook for this repo.  The webhook listens for a "push" to Github.  Then the script sorts the target directory and then calls the peer test and deploy script to perforem unit tests (Linting for now) and rsync to the remote servers.
The (local server is beta_testing jumphost) is is where a local copy of of this repo and active scripts resides.

## For DevOps

### How to create a new project for Peer CD
 
1. Contact the Administrator of the repo.
2. Explain what is needed with the new project.
  - Limitation: The source code needs to be in a single parent directory, other child directories can be used.
  - The target location will be needed.
  - Logs placement need to be defined (`var/log/...`) or in the project directory.
3. Create new directory in the repo.  
4. Add code
5. Create wiki page detailed the functions of the project, any extra dependencies needed, and extra useful information.
6. Push to `dev`
6. Deploy and test. 


To have pushes to this repo to be be 'pushed' to the repected servers.
This CD will be split between
* Main
  * This brach will push changes for monitoring Prod systems
* Dev
  * This brach will push to the testing envirnment

DevOps then can push to Dev easily and can test there changes.  When all parties are happy then a merge to Main and push to effect Prod.

The /opt/application/ directory

```
.
├── LICENSE
├── Python3_webhooK           (main webhook for the infrasctuture)
│   ├── Beta_test_Py3_webhook.py
│   └── Beta_test_Py3_webhook2.py  (current)
├── README.md
├── monitoring-stack    (DevOps monitoring)
│   ├── postman_collection
│   │   ├── postman_collections.json
│   │   └── postman_environment.json
│   └── scripts
│       ├── monitor_api.sh
│       └── monitor_api_py.ph
├── payload.json              (test .json)
├── peer_cd_test_deploy       (Where the test and deploy scripts are located)
│   ├── Beta_test_deploy.py   (Called from Python3_webhook2.py)
│   ├── test_bash.sh
│   ├── test_php.sh
│   └── test_python.sh
├── php-webhook               (update the backend)
│   ├── deploy-backend.sh
│   └── peer-deploy-hook.php
├── restart-php.sh
└── update-database.sh
```

There is are ssh-keys to allow the transfer to the update to the remote servers. rsync-key  
This key will only push github changes to the needed places. 

## Json file for the Data.
Please edit this file to add and or change target servers and endpoints.
There are 2 sections for this test and deploy:

### First, the target directory locations and the remote servers.

|Target Project Entry | example values |
|----------|-------------|
| **Key** | **Value** |
|'source_dir'| 'Python3_webhook' |
|'target_server'| 'local' or _hostname 'monitor'_ |
|'target_path'| '~/myenv/peer_cd/Python3_webhook' |
|'user'| 'ubuntu'|
|'ip'| None, or _IP of the target server_ |
|'description'| 'Python webhook to local server' |
|'excludes'| [] or _[ '.env','secrets/*','logs/*', or other ]_|

### Second, the test scripts and what is being linted.

|Test settings | Notes |
|----------|-------------|
| **Key** | **Value** |
|'enabled'| 'True' or 'False' |
|'extension'| what file type to test |
|'test command| file to run _(a bash script that runs python to test syntax)_ |
| 'timeout'| number of seconds to wait |
```
{ 
    "DEPLOYMENT_MAPPINGS": {
        "Python3_webhook": {
            "source_dir": "Python3_webhook",
            "target_server": "local",
            "target_path": "~/myenv/peer_cd/Python3_webhook",
            "user": "ubuntu",
            "ip": null,  
            "_note": "** For local deployment **",
            "description": "Python webhook to local server",
            "excludes": []
        },
        "peer_cd_test_deploy": {
            "source_dir": "peer_cd_test_deploy",
            "target_server": "local",
            "target_path": "/opt/application/peer_cd_test_deploy",
            "user": "ubuntu",
            "ip": null,
            "_note": "** For local deployment **",
            "description": "Test deployment files to local server",
            "excludes": []
        },
        "monitoring-stack": {
            "source_dir": "monitoring-stack",
            "target_server": "monitor",
            "target_path": "/home/ubuntu/peer_cd/monitoring-stack",
            "user": "ubuntu",
            "ip": "172.16.0.20",
            "_note": "For Test Monitor",
            "description": "Monitoring stack to monitor server",
            "excludes": []
        },
        "mintbot": {
            "source_dir": "mintbot",
            "target_server": "monitor",
            "target_path": "/home/ubuntu/peer_cd/mintbot",
            "user": "ubuntu",
            "ip": "172.16.0.20",
            "_note": "For Test Monitor",
            "description": "Monitoring for gem token queries",
            "excludes": [
                ".env",
                "secrets/*",
                "logs/*"
            ]
        },
        "php-webhook": {
            "source_dir": "php-webhook",
            "target_server": "deploy-server",
            "target_path": "/home/ubuntu/deploy-scripts",
            "user": "ubuntu",
            "ip": "172.16.10.194",
            "_note": "For Test Backend",
            "description": "PHP webhook to deploy server",
            "excludes": []
        }
    },
    "TEST_CONFIGS": {
        "python": {
            "enabled": true,
            "extension": ".py",
            "command": ["bash", "test_python.sh"],
            "timeout": 60
        },
        "php": {
            "enabled": true,
            "extension": ".php",
            "command": ["bash", "test_php.sh"],
            "timeout": 60
        },
        "bash": {
            "enabled": true,
            "extension": ".sh",
            "command": ["bash", "test_bash.sh"],
            "timeout": 60
        }
    }
}
```