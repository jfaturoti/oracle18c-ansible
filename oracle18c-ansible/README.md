# oracle18c-ansible

Ansible playbooks to provision Oracle Database 18c Enterprise Edition (software only)
on RHEL 7 or Oracle Linux 7.

## Before you start

- Download `LINUX.X64_180000_db_home.zip` from Oracle and set `software_location`
  in `vars/host-info.yml` to its path on the control node.
- Make the `oracle-database-preinstall-18c` package available from a configured,
  signed repository (the Oracle Linux 7 yum repository, or your local mirror).
  The playbook does not download packages from third-party sites.
- Copy `inventory.example.ini` to `inventory.ini` and set your host.
- Install the required collections:

```
ansible-galaxy collection install -r requirements.yml
```

## Run

```
ansible-playbook -i inventory.ini -e oracle_host=oracle pre-install.yml
ansible-playbook -i inventory.ini -e oracle_host=oracle install.yml
```

Both playbooks are safe to run again. Steps that are already done are skipped.

## Security notes

- No passwords are stored in this repository. The playbooks escalate with sudo,
  so the `oracle` OS account needs no password.
- When you add database creation, keep passwords in an Ansible Vault file
  (`ansible-vault create vars/vault.yml`) and keep the vault password file out of git.
- The scripts directory is limited to the `oracle` owner and `oinstall` group (mode 0750),
  and the response file is mode 0640.
- The installer step fails the run on any return code other than 0 (success) or
  6 (completed with warnings).
- A silent install without My Oracle Support credentials has to decline security
  updates. Apply the current Release Update through your normal patching process
  right after install.
