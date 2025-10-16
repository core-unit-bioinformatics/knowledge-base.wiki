# Audio devices under Linux

## Problem: audio devices not available after reboot

Fix tested on a Thinkpad P14s with Kubuntu 24.04 / 6.8.0-62-generic kernel

Check status and restart all relevant audio services:

```bash
$ systemctl --user status pipewire pipewire-pulse wireplumber
# this should complete immediately and display info such as
# Active: active (running)
# Active: inactive (dead)

$ systemctl --user restart pipewire pipewire-pulse wireplumber
# the above restart may take several minutes to complete;
# do not do this if you are about to join an online meeting,
# your audio devices may not be available in time

$ systemctl --user restart pipewire.service wireplumber.service
# the above restart may take several minutes to complete
```
