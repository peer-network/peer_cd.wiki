# This is the wiki for the Mintbot Monitor? code.

The mintbot code is installed on the Peer monitoring server.
It runs a test of the minting routine for Peer Network.

In doing so will create a Telegram event, displaying the current status Peer every 10:00 daily.


## Crontab to run 

There are two (2) entries in /etc/crontab

`0 10   * * *   root    bash /home/ubuntu/peer_cd/mintbot/scripts/mint.sh >> /var/log/mintlog/mint.log 2>&1`

`#*/3 *   * * *   root    bash /home/ubuntu/peer_cd/mintbot/scripts/mint.sh >> /var/log/mintlog/mint.log 2>&1`

```
#
# clean the logs from mint bot every day at 02:00
0 2   * * *   root    bash /home/ubuntu/peer_cd/mintbot/scripts/mintbot_log_clean.sh >> /var/log/mintlog/mint.log 2>&1
```

- One is for daily run at 10:00 (0 10 ...)
- The other is for testing every 3 minuets
- A log rotate script to clear out the logs and they get numerous at 3min intervals.

#### There is a third entry related as to be for log rotation and running of a simple script for mintbots logs.
There is another set of logs for in `/var/log/mintlog/events.log` 

 

