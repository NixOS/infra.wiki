SSH to the bastion to fetch logs:

```
journalctl -eu update-nixos-unstable.service
```

---

# Bastion's Disk is Full
## `/scratch` partition

It is likely `/scratch/hydra-mirror/nixos-files.sqlite`. If this file is very large (20+G) feel free to delete it. The update jobs will automatically recreate it.