# Python Web hook for Jumphost beta_test



## Setup Python webhook

### Update server
  - sudo apt update
  - sudo apt upgrade
  - sudo apt install python3-pip

### Need new environment for python3

Install env tool:
apt install python3.12-venv

python3 -m venv myenv
source myenv/bin/activate

### In Python environment: "myenv"
`(myenv) ubuntu@ecs-jump-testing:~$ `

### Install flask app-helper
#### If you git an error from pip, you need to be in the python environment "myenv"
`pip3 install flask`

### Clone the peer_cd repo. 
you will need to add ssh config setting to use the `peer_cd_key`

```Host backend
    HostName 172.16.10.194
    IdentityFile ~/.ssh/id_rsa

Host admin
    HostName 172.16.10.240
    IdentityFile ~/.ssh/id_rsa

Host websocket 
    HostName 172.16.10.184
    IdentityFile ~/.ssh/beta_testing_websocket

Host monitor
    HostName 172.16.0.20
    IdentityFile ~/.ssh/id_rsa

Host git-kaiser
    HostName github.com
    IdentityFile ~/.ssh/helping-kaiser_key

Host peer_cd_key
    HostName github.com
    IdentityFile ~/.ssh/id_peer_cd_key
```
You might need to set a ssh key for github before you can clone.
The `peer_cd_key` is a generated one, upload your own, or use this one.

`git clone git@peer_cd_key:peer-network/peer_cd.git`

The directory `perr_cd` so be made with all of the .git metafiles.

### Create the webhook as a service 
  931  sudo nano /etc/systemd/system/webhook_py_github.service
  932  sudo systemcl daemon-reload
  933  sudo systemctl daemon-reload
  934  sudo systemctl enable webhook_py_github.service 
  935  sudo systemctl start webhook_py_github.service 
  936  sudo systemctl status webhook_py_github.service 

The webhook_py_github` service file

```
[Unit]
Description=Webhook Listener
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/myenv/peer_cd/Python3_webhooK
ExecStart=/usr/bin/python3 Beta_test_Py3_webhook2.py
Restart=always
Environment=WEBHOOK_SECRET=F5A0A ... D5FC8

[Install]
WantedBy=multi-user.target
```