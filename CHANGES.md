# Changes in this revision

Security
- Removed the committed password (`oracle_password: Welcome1`) and the `chpasswd` shell step
  that could expose it in logs. The playbooks now use sudo, so no OS password is needed.
- Scripts directory changed from 0777 (recursive) to 0750, owned by oracle:oinstall.
  The response file is written with mode 0640.
- Packages are installed only from configured, signed repositories with GPG checks on.
  Removed downloads from rpmfind.net.

Correctness
- The installer step no longer hides failures (`ignore_errors` and `failed_when: false` removed).
  Return codes other than 0 or 6 now fail the run.
- Fixed the results step, which printed an unregistered variable.
- Fixed the hostname step: `{{ oracle-dev }}` is not a valid variable name. Hostname and
  /etc/hosts are now set with the hostname and lineinfile modules.
- Added the orainstRoot.sh and root.sh steps that a software-only install requires.
- Added `creates:` guards so the playbooks can be run again safely.
- Renamed `vars/Update db-info.yml` to `vars/db-info.yml` (no spaces in file names).
- README and playbooks now agree on the platform: RHEL 7 / Oracle Linux 7.

Note: the old password remains in this repository's git history. If it was ever used
on a real host, change it there.
