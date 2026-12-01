# Encrypted-root documentation tests

Run these offline checks from the repository root in a Linux environment with
Python 3.11 or newer, Bash, GNU coreutils and an OpenSSH client:

```sh
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover \
  -s tests/encrypted-zfs-root -p 'test_*.py' -v
```

The tests exercise the public package-selection helper and the guide's actual
evaluation-preference and provisioning-guard commands. They use synthetic
public metadata, temporary directories, and retained public checksum-manifest
text. They require neither root privileges nor a Proxmox installation.

These fixtures check documented failure handling, exact package selection,
independent checksum expectations and atomic preference-file
replacement. The provisioning fixtures require active transactions, unexpected
mounts or existing target pools/snapshots to stop before the next protected
action. They distinguish a confirmed absence from inspection errors, including
failed inventories with empty or partial output. They do not establish that a
current evaluation bundle exists or replace the native fresh-install, boot,
APT-policy and mirror-recovery walkthrough.

The guard fixtures also run the actual swap, package-audit and guest-configuration
inspections in fresh Bash processes, taking strict shell setup from their guide
fences and the embedded pool-creation script. Query failures retain their actual
exit status and cannot be mistaken for empty successful output.
