# Audio devices under Linux

## Problem: audio devices not available after reboot

Fix tested on a Thinkpad P14s with Kubuntu 24.04 / 6.8.0-62-generic kernel

Restart the `pipewire` service:

```bash
$ systemctl --user restart pipewire-service
# the above restart may take several minutes to complete
$ systemctl --user restart pipewire-pulse.service
# the above restart should complete within seconds
```