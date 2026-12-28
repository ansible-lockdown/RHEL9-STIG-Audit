# rhel9-stig Audit changelog

## RHEL9 STIG v2.10.0 - 2026 October - V2R9 -> V2R10 benchmark alignment

Aligned to DISA RHEL 9 STIG Version 2, Release 10 (30 September 2026). The control count is
unchanged at 445, and no severity changed, so nothing moved between `cat_` directories.

- **RHEL-09-171011 was renumbered to RHEL-09-271011, not replaced.** The rule keeps its `SV-` and
  `V-` numbers, so the test file moves to `cat_2/RHEL-09-27xxxx/` beside the other GNOME controls
  rather than being deleted and recreated. `cat_2/RHEL-09-17xxxx/` is now empty and removed, and
  the glob that indexed it is dropped from `goss.yml`; left in place it would have pointed at a
  directory that no longer exists
- **RHEL-09-672055 is new and had no test.** The benchmark now requires `/etc/pki/tls/openssl.cnf`
  to carry `.include = /etc/crypto-policies/back-ends/opensslcnf.config`, which is what makes the
  systemwide crypto policy reach OpenSSL at all. Without it every other crypto-policy control can
  pass while OpenSSL quietly ignores the policy
- **RHEL-09-215105 and RHEL-09-672020 now test what the check text says.** 215105 matched
  `update-crypto-policies --show` against `/^FIPS/`, so any subpolicy such as `FIPS:PQ` passed; it
  now requires exactly `FIPS` and adds the check text's `hash` and `min_rsa_size` checks. 672020
  ran only `update-crypto-policies --check`; it now also requires each back-end the check text
  names to link into `/usr/share/crypto-policies/FIPS/`. `nss.config` may be a regular file, as in
  the check text example, or a link to the FIPS `nss.txt`, which is what `update-crypto-policies
  --set FIPS` writes on Rocky Linux 9.8 with crypto-policies-20260224. A host on a subpolicy now
  fails both, as the benchmark's own note says it should
- **RHEL-09-654176 is new and had no test.** Added the paired config and running checks for the
  `privileged-useradd` audit rule
- **RHEL-09-252070 now finds a `shosts.equiv` file.** It searched `-name "*.shosts.equiv"`, which
  cannot match a file named `shosts.equiv`, so the test passed with the file present. It now runs
  the check text's `find / -name shosts.equiv`
- **RHEL-09-215030 and RHEL-09-215065 were withdrawn** as unnecessary requirements; their test
  files and toggles are removed
- **247 identifier values and 33 titles were behind the benchmark.** Every `Rule_ID` and `Vul_ID`
  is now set from the V2R10 XCCDF rather than patched by delta, so a value that had drifted by
  more than one release is corrected too. 1108 identifier occurrences were checked afterwards and
  all match
- benchmark version string moved to `v2.10.0` in the three places that define or state it:
  `vars/STIG.yml`, `run_audit.sh` (`BENCHMARK_VER`) and `README.md`. The paired remediation role
  resolves this branch through `audit_git_version`, so the two must move together
- **Ten loaded audit rule tests could not pass.** RHEL-09-654097 and RHEL-09-654215 to
  RHEL-09-654255 compared `auditctl -l` with the rules as written, but the kernel prints `-k` as
  `-F key=` and `auid!=unset` as `auid!=-1`, and adds the syscall list that `perm=wa` expands to,
  so a host with every rule loaded still failed. They now expect the printed form, as the other
  loaded rule tests already do, and the syscall list is optional because it varies by
  architecture and kernel
- **RHEL-09-214025 failed a compliant repository and passed a disabled one.** It counted any line
  matching `gpgcheck.*=0`, so `repo_gpgcheck=0` failed it while `gpgcheck = 0` and
  `gpgcheck=False` passed. It now lists each `gpgcheck` key whose value is not `1`, `true` or
  `yes`, which is what the check text's `grep -w gpgcheck` reads
- **RHEL-09-672050 failed every host.** It required `/etc/named.conf` to exist, though the check
  text makes the rule Not Applicable without bind, and its pattern wanted the include at the
  start of the line with a character after the `;`, while the shipped `named.conf` indents it
  inside `options` and ends the line there. It now passes when bind is not installed and
  otherwise requires the include, indented or not
- **Three tests never ran.** RHEL-09-213095 opened with `command::` and RHEL-09-411060 and
  RHEL-09-411095 with `exec:`, so the audit binary skipped each file with a warning and the
  controls had no test. All three now open with `command:`. RHEL-09-213095 also misspelled its
  `exec` key and expected a file name prefix and single spaces; it now requires `* hard core 0`
  however the columns are spaced and fails any `hard` or `-` core limit above 0. RHEL-09-411060
  checked a `contents` attribute a command test does not have; it now fails when an interactive
  user has no home directory in `/etc/passwd`, which is what the check text asks. RHEL-09-411095
  is a manual control and now reports `MANUAL` as the other manual tests do
- **Sixteen sshd tests passed while a drop-in overrode the setting.** RHEL-09-255025 to
  RHEL-09-255175 read only `/etc/ssh/sshd_config`, but sshd takes the first value it reads and
  includes `/etc/ssh/sshd_config.d/*.conf` ahead of it, so `X11Forwarding yes` in the shipped
  `50-redhat.conf` was in force while RHEL-09-255155 passed. Each test now also fails when a drop-in
  sets the directive to a value its `sshd_config` check would not accept, as the check text's
  search of every file sshd reads does. Leading blanks, an `=` separator and keyword case are
  matched as sshd parses them, and a drop-in holding the compliant value still passes. RekeyLimit
  accepts any data amount and time, and ClientAliveInterval any value from 1 to 600, as the check
  text allows
- **RHEL-09-255150 could not fail.** Its `grep` read several files, so each line began with the
  file name and the `^IgnoreUserKnownHosts` pattern never matched, and nothing required the
  setting at all, though sshd defaults to `no`. It now checks `sshd_config` for
  `IgnoreUserKnownHosts yes` and the drop-ins the same way as the sixteen tests above
- **RHEL-09-255155 failed `X11Forwarding no`.** Its `sshd_config` check matched `^X11forwarding`
  with a lowercase `f`, so the spelling Red Hat ships was reported as a finding although the check
  text's `grep -i` accepts it. The match is now case-insensitive, as RHEL-09-255025 already is
- **RHEL-09-631015 failed every compliant host.** Its `domains =` pattern had no closing `/`, so it
  was read as the literal text `/^domains =` rather than a regular expression and never matched. With
  the closing `/`, a `sssd.conf` holding a certmap section with `matchrule`, `maprule` and `domains`
  passes, and one missing the certmap or its `domains` line still fails
- **The minimum syver version is now 0.16.0.** `AUDIT_BIN_MIN_VER` moves from `0.13.0` to `0.16.0`,
  so an older syver or any goss binary fails the version pre-check. A full run gives the same result
  for every test under syver 0.16.0 as under 0.13.0. The README requirement matches
- **`run_audit.sh` reported no hostname on a host without the `hostname` command.** It read the
  name with `hostname`, which minimal images such as UBI do not ship, so the run printed
  `hostname: command not found` and `host_hostname` in the Benchmark MetaData block was `null`. It
  now reads `uname -n`, which coreutils provides on every host and returns the same name. Test
  results are unchanged
- **RHEL-09-671015 passed every host.** Its `exec` held `":$6$"` in double quotes, so the shell
  expanded `$6` and the filter removed every line. A host with a yescrypt password passed. The
  filter is now the fixed string `':$6$'`, so an account whose hash is not SHA-512 fails the test
- **RHEL-09-411015 failed compliant hosts.** It matched each interactive user with `grep $name
  /etc/shadow`, which also matches longer names, so a compliant user `ad` failed on the system
  account `adm`. It also tested a 60-day limit, while V2R10 requires 180 days, so a compliant
  180-day account failed. It now compares the account name exactly with `awk` and fails any
  interactive account over 180 days or with no limit set

- **RHEL-09-652055 failed on every host that forwards its logs.** The test grepped only for `@@`
  and required the server and port inside literal brackets, `@@[10.10.10.10]:[9999]`, which is the
  placeholder in DISA's fix text rather than a configuration rsyslog accepts, so a real legacy line
  failed and a RainerScript `omfwd` action was never looked at. It now follows the check text: it
  passes when an uncommented legacy `@@` line or a `type="omfwd"` action is present in
  `/etc/rsyslog.conf` or `/etc/rsyslog.d/`. Under syver 0.16.0 on Rocky 9, the old test failed
  all seven forwarding fixtures; the new one passes them and fails the five without TCP forwarding
  (none, commented legacy line, commented action, UDP only, `@@` only in a comment)

- **RHEL-09-653080 and RHEL-09-653085 looked at `/etc/audit/auditd.conf`, not the audit logs.**
  Both tests passed on the owner and group of the configuration file, so a log group-owned by
  another group or a log directory owned by another user was never found. They now read `log_file`
  from `auditd.conf`, as the check text does, and test the group of that log (root or the
  configured log group) and the owner of its directory. **RHEL-09-653090** passed when any one
  file in `/var/log/audit` was 0600 or 0400, even beside a 0644 file, and failed a 0400
  `audit.log`; it now fails when any file in the log directory has a mode above 0600. Under syver
  0.16.0 on Rocky 9, the old tests missed four of the six findings in the fixture set and failed a
  compliant 0400 log; the new ones fail all six and pass the four compliant layouts (0600, 0400, a
  moved `log_file`, a commented `log_file` line)

- **The GPG check tests read only unindented lines and missed repositories with no `gpgcheck`.**
  RHEL-09-214015 and RHEL-09-214020 matched `gpgcheck` and `localpkg_gpgcheck` only at the start of a line and
  only with the value `1`, so an indented `gpgcheck=0` above an enabled line passed, and `yes` or
  `True`, which the check text accepts, failed. RHEL-09-214025 looked only at lines that set
  `gpgcheck`, so a repository section with no `gpgcheck` line, or only a commented one, passed,
  where the check text calls a missing option a finding. The tests now read every active line at
  any indentation, accept `1`, `true` or `yes` in any case, fail on any disabled line, and fail a
  repository section that does not set `gpgcheck`. Under syver 0.16.0 on Rocky 9 the new tests were
  right on all 12 fixtures; the old ones were wrong on five

- **RHEL-09-432015 passed when `timestamp_timeout` was set in more than one file.** The test
  required the exact line `Defaults timestamp_timeout=0` somewhere, so the same line in
  `/etc/sudoers` and in a `sudoers.d` file passed, which the check text calls a finding, while a
  spaced `timestamp_timeout = 0` or a combined `Defaults env_reset,timestamp_timeout=0` failed. It
  now reads every file the check text greps, ignores commented lines, and fails when the setting is
  missing, set in more than one file, or set to any value other than `0`. Under syver 0.16.0 on
  Rocky 9 the new test was right on all eight fixtures; the old one was wrong on three

- **RHEL-09-214035 accepted only `clean_requirements_on_remove=1`.** The test required the value `1`
  at the start of a line, so the RHEL 9 default `clean_requirements_on_remove=True`, which the check
  text shows and accepts, failed, as did `true` and `yes`. It now reads every active line at any
  indentation and accepts `1`, `true` or `yes` in any case, as the check text does. Under syver
  0.16.0 the new test was right on all eight fixtures; the old one was wrong on three

- **RHEL-09-611080, RHEL-09-411100 and RHEL-09-411110 could not catch what they test for.**
  RHEL-09-611080 could never fail: its awk program broke in the shell and printed nothing. It now
  runs the check text's awk command and fails any account with a UID from `UID_MIN` to `UID_MAX`
  whose minimum password age is below 1. RHEL-09-411100 let a UID 0 account whose name contains the
  word root, such as `extra-root`, pass; it now compares the name exactly. RHEL-09-411110 missed
  duplicate GIDs that were not next to each other in `/etc/group`; it now sorts before looking for
  duplicates

- **RHEL-09-411010 passed `PASS_MAX_DAYS 99999`, and RHEL-09-411050 failed `INACTIVE=0`.**
  RHEL-09-411010's pattern had no end anchor, and it enforced 60 days under this release's 180-day
  title. It now reads the last active `PASS_MAX_DAYS` and passes any value from 1 to 180.
  RHEL-09-411050 now fails only a missing, negative or non-numeric `INACTIVE` or one above 35, so a
  stricter `0`, which the check text allows, passes

- **RHEL-09-611135 read `crypt_style` from any section of `/etc/libuser.conf`.** It passed when
  `[defaults]` set md5 and another section set sha512. It now requires every active `crypt_style` in
  `[defaults]` to be sha512, and a host without the libuser package passes as not applicable, as
  this release's check text says

- **RHEL-09-611165 and RHEL-09-432025 did not read every file and form the check text reads.**
  RHEL-09-611165 read only `/etc/sssd/sssd.conf`; it now also greps `/etc/sssd/conf.d/`, needs an
  active `pam_cert_auth = True` and fails an active `False`. RHEL-09-432025 caught only a bare
  `Defaults !authenticate`; it now fails any uncommented `!authenticate` in `/etc/sudoers` or
  `/etc/sudoers.d/`, including combined lines such as `Defaults env_reset, !authenticate` and scoped
  ones such as `Defaults:root !authenticate`

- **The password quality tests failed compliant stricter values and ignored drop-in files.**
  RHEL-09-611065, RHEL-09-611070, RHEL-09-611090, RHEL-09-611100, RHEL-09-611105, RHEL-09-611110,
  RHEL-09-611115, RHEL-09-611120, RHEL-09-611125 and RHEL-09-611130 read only
  `/etc/security/pwquality.conf` with fixed-number patterns, so `ucredit = -2`, `difok = 10`,
  `minlen = 17` or `dictcheck = 2` failed, as did any setting kept in `pwquality.conf.d`.
  RHEL-09-611110 passed `ucredit = -1` followed by `ucredit = 1`, and RHEL-09-611125 passed the
  non-compliant `maxrepeat = 4`. Each test now reads `pwquality.conf.d/*.conf` and then
  `pwquality.conf` in the order libpwquality does, takes the value that wins, and checks it against
  the check text's threshold. A missing, commented, non-integer or out-of-range value fails

- **The SSH cipher and MAC tests passed the DEFAULT crypto policy.** RHEL-09-255064, RHEL-09-255065,
  RHEL-09-255070 and RHEL-09-255075 only checked that each approved algorithm appeared on the
  `Ciphers` or `MACs` line, so extra algorithms such as `chacha20-poly1305@openssh.com` or
  `hmac-sha1` passed, while a compliant shorter list such as FIPS:OSPP failed. Each test now reads
  every active `Ciphers` or `MACs` line in the back-end file the check text names and passes only
  when the line exists and lists approved algorithms only, so the DEFAULT policy fails and the FIPS
  policy passes

- **RHEL-09-232040 checked a fixed list of cron paths for mode 644.** It now runs the check text's
  `rpm --verify cronie crontabs` filter and fails on any owner, group or mode change from the
  package defaults, for example `/etc/sysconfig/crond` at 666

- **RHEL-09-232215 checked only the four top library directories.** It now finds every directory
  under `/lib`, `/lib64`, `/usr/lib` and `/usr/lib64` that is not group-owned by root or a system
  group, as the check text's `find` does, so a subdirectory owned by a user group fails

- **RHEL-09-653110 passed when any one audit file was 400 or 600.** It now fails when any of the
  files this release's check text names, the `*.rules` files in `/etc/audit/rules.d/`,
  `/etc/audit/audit.rules` and `/etc/audit/auditd.conf`, is more permissive than 0600, so a 640
  `audit.rules` fails

- **RHEL-09-213110 read `dmesg`.** It failed on any host where `dmesg` could not be read or its
  buffer had rotated, and it never read the kernel command line. It now runs the check text's two
  commands: the `/proc/cpuinfo` `nx` flag check and the `grubby` check for `noexec` on the kernel
  command line

- **RHEL-09-651015 passed a broken AIDE schedule.** It asserted a crontab line inside
  `/etc/cron.daily/aide`, a file run-parts runs as a script, never as a crontab. It now passes on an
  executable script that runs aide in a cron run-parts directory, or on a scheduled aide entry in
  `/etc/crontab`, `/etc/cron.d` or root's crontab, and fails when `/usr/sbin/aide` is not installed

- **RHEL-09-231095 passed on any mount point ending in `boot`.** It now reads only the `/boot` mount
  line, with the check text's `grep '\s/boot\s'`, and needs `nodev` as a whole option

- **RHEL-09-271040 could never pass.** Its pattern used a lookahead syver cannot parse, so a
  compliant `/etc/gdm/custom.conf` failed. It now reads the `AutomaticLoginEnable` lines and passes
  only when every active one is `false`

- **RHEL-09-271011 could never pass, and its key dropped another test.** It expected a
  `banner-message-text=` prefix that `gsettings get` never prints, and its resource key,
  `dnf_check_updates`, duplicated the one in RHEL-09-211015, so one of the two tests was overwritten
  whenever GUI tests were on. It now matches the banner text in the `gsettings` output under its own
  key

- **RHEL-09-271080 and RHEL-09-271085 stopped the whole audit from loading when GUI tests were on.**
  RHEL-09-271080 declared a command as a `file` resource, and RHEL-09-271085 put its lock-file check
  under `command`, so with `rhel9stig_gui: true` syver rejected the files and no test ran. Each
  resource now has the right type; with GUI tests on, both tests fail without the dconf locks and
  pass with them

- **RHEL-09-652025 could not fail.** Its grep alternation had spaces around each keyword, and its
  comment filter never matched `grep` output, which starts with the file name. It now lists active
  lines in `/etc/rsyslog.conf` and `/etc/rsyslog.d/` that load or start a TCP, UDP or RELP listener
  and fails if any exist

- **RHEL-09-652060 rejected the stock cron logging line.** It read only `/etc/rsyslog.conf` and only
  the legacy form, so the RHEL 9 default `cron.* action(type="omfile" file="/var/log/cron")` and a
  line placed in `/etc/rsyslog.d/` failed, while `/var/log/cron.log` passed. It now reads
  `/etc/rsyslog.conf` and `/etc/rsyslog.d/*.conf` and accepts either form logging cron to
  `/var/log/cron`

- **RHEL-09-252050 failed when postfix was not installed and accepted extra entries.** Its
  not-applicable message said "postgres", so a host without postfix failed, and a substring match
  passed `permit_mynetworks,reject_unauth_destination`. It is now not applicable without the postfix
  package, and passes only when `smtpd_client_restrictions` holds no entries other than
  `permit_mynetworks` and `reject` and includes `reject`

- **`rhel9stig_aide_cron_file`, `rhel9stig_aide_cron` and `rhel9stig_postfix_client_conf` are
  removed.** No test reads them now that RHEL-09-651015 and RHEL-09-252050 follow the check text

- **RHEL-09-271075 could never pass.** Its section pattern `^\/[org\/gnome\/desktop\/screensaver\]`
  opened a character class it never closed, so syver rejected the test with a regex error. It now
  matches the `[org/gnome/desktop/screensaver]` section and accepts a `lock-delay` of `uint32` 0 to
  5, since the check text fails only a value above 5 or a missing one

- **The GUI keyfile tests failed a compliant `key = value` line.** RHEL-09-271010, RHEL-09-271030,
  RHEL-09-271065 and RHEL-09-271075 required `key=value` with no spaces, but dconf reads both forms
  and the role writes some keys with spaces. They now accept spaces around `=`. In a container,
  spaced and unspaced compliant keyfiles pass and non-compliant values still fail

- **RHEL-09-232020 failed hosts on files the check text does not cover.** It followed links and
  checked every file for group or other write, so a writable text file under `/usr/lib` failed. It
  now runs the check text's `find /lib /lib64 /usr/lib /usr/lib64 -type f -name '*.so*' -perm /022`:
  a writable shared library still fails, and other files no longer do

- **RHEL-09-611010 read the PAM files instead of the setting the check text names.** It looked for
  `retry=` on the `pam_pwquality` lines of `system-auth` and `password-auth`, so a host with `retry
  = 3` in `/etc/security/pwquality.conf` and no PAM argument failed, and one with only a PAM
  argument passed. It now reads `pwquality.conf.d/*.conf` and then `pwquality.conf` in the order
  libpwquality does and passes only when the value that wins is 1 to 3. In a container, missing, 0
  and 5 fail; 3, 2 and a drop-in-only 2 pass; and a main-file 5 overrides a drop-in 2 and fails

- **RHEL-09-411015 and RHEL-09-611080 skipped root.** Both tests looked only at accounts with a UID
  at or above `UID_MIN`, so root with a maximum password age of 99999 days or a minimum of 0 passed,
  while SCC fails both controls on root. Both now include root. In a container, root at 0 and 99999
  days now fails both tests, a compliant root passes, and a non-compliant interactive account still
  fails

- **RHEL-09-671020 failed every host without libreswan, and missed an include in `/etc/ipsec.d`.** The
  check text makes the control not applicable when the IPsec service is not installed, and greps
  both `/etc/ipsec.conf` and `/etc/ipsec.d/*.conf`. The test required `/etc/ipsec.conf` to exist
  and read only that file. It now passes when libreswan is not installed or when either location
  includes `/etc/crypto-policies/back-ends/libreswan.config`, and still fails when libreswan is
  installed without the include

## RHEL9 STIG v2.9.0 - 2026 October - Benchmark version string moved to the dotted form

- **`run_audit.sh` now runs [syver](https://github.com/krameff/syver), replacing goss.** Syver is the
  signed continuation of the krameff goss fork and reads this content unchanged. `AUDIT_BIN` defaults
  to `/usr/local/bin/syver` and `AUDIT_BIN_MIN_VER` moves from `0.4.8` to `0.13.0`, so a goss binary
  now fails the version pre-check. The paired remediation role installs syver v0.13.0 and passes it
  as `AUDIT_BIN`; it must carry that change before this one is used. The README requirements and
  links describe syver

- **RHEL-09-215105 and RHEL-09-672020 now test what the check text says.** 215105 matched
  `update-crypto-policies --show` against `/^FIPS/`, so a policy such as `FIPSX` passed; it now
  requires `FIPS` or `FIPS:<subpolicy>`, which the V2R9 check text accepts, and adds its `hash` and
  `min_rsa_size` checks, so a subpolicy that drops a required hash still fails. 672020 ran only
  `update-crypto-policies --check`; it now also requires each back-end the check text names to link
  into `/usr/share/crypto-policies/FIPS/`. `nss.config` may be a regular file, as in the check text
  example, or a link to the FIPS `nss.txt`, which is what `update-crypto-policies --set FIPS` writes
  on Rocky Linux 9.8 with crypto-policies-20260224
- **RHEL-09-252070 now finds a `shosts.equiv` file.** It searched `-name "*.shosts.equiv"`, which
  cannot match a file named `shosts.equiv`, so the test passed with the file present. It now runs
  the check text's `find / -name shosts.equiv`
- **Ten loaded audit rule tests could not pass.** RHEL-09-654097 and RHEL-09-654215 to
  RHEL-09-654255 compared `auditctl -l` with the rules as written, but the kernel prints `-k` as
  `-F key=` and `auid!=unset` as `auid!=-1`, and adds the syscall list that `perm=wa` expands to,
  so a host with every rule loaded still failed. They now expect the printed form, as the other
  loaded rule tests already do, and the syscall list is optional because it varies by
  architecture and kernel
- **RHEL-09-214025 failed a compliant repository and passed a disabled one.** It counted any line
  matching `gpgcheck.*=0`, so `repo_gpgcheck=0` failed it while `gpgcheck = 0` and
  `gpgcheck=False` passed. It now lists each `gpgcheck` key whose value is not `1`, which is what
  the V2R9 check text's `grep -w gpgcheck` reads and requires
- **RHEL-09-672050 failed every host.** It required `/etc/named.conf` to exist, though the check
  text makes the rule Not Applicable without bind, and its pattern wanted the include at the
  start of the line with a character after the `;`, while the shipped `named.conf` indents it
  inside `options` and ends the line there. It now passes when bind is not installed and
  otherwise requires the include, indented or not
- **Three tests never ran.** RHEL-09-213095 opened with `command::` and RHEL-09-411060 and
  RHEL-09-411095 with `exec:`, so the audit binary skipped each file with a warning and the
  controls had no test. All three now open with `command:`. RHEL-09-213095 also misspelled its
  `exec` key and expected a file name prefix and single spaces; it now requires `* hard core 0`
  however the columns are spaced and fails any `hard` or `-` core limit above 0. RHEL-09-411060
  checked a `contents` attribute a command test does not have; it now fails when an interactive
  user has no home directory in `/etc/passwd`, which is what the check text asks. RHEL-09-411095
  is a manual control and now reports `MANUAL` as the other manual tests do
- **Sixteen sshd tests passed while a drop-in overrode the setting.** RHEL-09-255025 to
  RHEL-09-255175 read only `/etc/ssh/sshd_config`, but sshd takes the first value it reads and
  includes `/etc/ssh/sshd_config.d/*.conf` ahead of it, so `X11Forwarding yes` in the shipped
  `50-redhat.conf` was in force while RHEL-09-255155 passed. Each test now also fails when a drop-in
  sets the directive to a value its `sshd_config` check would not accept, as the check text's
  search of every file sshd reads does. Leading blanks, an `=` separator and keyword case are
  matched as sshd parses them, and a drop-in holding the compliant value still passes. RekeyLimit
  accepts any data amount and time, and ClientAliveInterval any value from 1 to 600, as the check
  text allows
- **RHEL-09-255150 could not fail.** Its `grep` read several files, so each line began with the
  file name and the `^IgnoreUserKnownHosts` pattern never matched, and nothing required the
  setting at all, though sshd defaults to `no`. It now checks `sshd_config` for
  `IgnoreUserKnownHosts yes` and the drop-ins the same way as the sixteen tests above
- **RHEL-09-255155 failed `X11Forwarding no`.** Its `sshd_config` check matched `^X11forwarding`
  with a lowercase `f`, so the spelling Red Hat ships was reported as a finding although the check
  text's `grep -i` accepts it. The match is now case-insensitive, as RHEL-09-255025 already is

- **RHEL-09-255025 asserted a lowercase `banner` keyword.** The paired remediation wrote `banner`
  while RHEL-09-211020 wrote `Banner` into the same `sshd_config`, and both controls matched
  case-insensitively, so each rewrote the other's line on every run (ansible-lockdown/RHEL9-STIG#188).
  The remediation now writes `Banner`, which is the capitalization the V2R9 fix text gives. This test
  anchored on `^banner` and would have begun failing against the corrected role, so it now accepts
  either capitalization: sshd treats the keyword case-insensitively, and the audit should verify
  compliance rather than one spelling

- the parent company name is Quantum Sky, not Tyto Athene. Renamed in `LICENSE`, the only place this
  repository carried it. Deliberately not renamed: existing entries in this file, which record what
  was true when written
- `CONTRIBUTING.rst` becomes `CONTRIBUTING.md`, carrying the current Ansible-Lockdown contributing
  guide and matching the paired remediation role. The canonical header is `Contributing to
  Ansible-Lockdown Projects`, and each of the five sections appears exactly once
- **`run_audit.sh` built its content path from OS detection.** It derived `os_vendor` by probing
  `/etc/os-release`, `uname` and `hostnamectl`, and `os_maj_ver` from `VERSION_ID`, then assembled
  `audit_content_version` from the pair. This audit is single-OS by design - `BENCHMARK_OS` is set
  in the header - so a stripped or unusual `/etc/os-release` could silently build a path to content
  that does not exist. The path is now built straight from `BENCHMARK_OS`, which removes the failure
  class rather than adding another fallback for it, and matches the rest of the STIG RHEL Fleet. 20
  lines shorter,
  `bash -n` clean, help output unchanged
- README corrections: the branch-name example read `benchmark-v1.0.0` with a hyphen while the
  paired role derives `benchmark_{{ benchmark_version }}` with an underscore, so anyone following it
  built a branch name that does not exist; it now reads `benchmark_v2.9.0`. Also fixed "Fot the
  latest information" and the inconsistent `RHEL9` spacing and date on the benchmark line

- the benchmark version string changes from `v2r9` to `v2.9.0`, and this content is published on a
  new `benchmark_v2.9.0` branch. `benchmark_v2r9` is left in place and unchanged, so any remediation
  role still pointing at the old string keeps resolving; nothing is cut over by this alone
- updated in the three places that state it: `vars/STIG.yml`, `run_audit.sh` (`BENCHMARK_VER`) and
  `README.md`. `goss.yml` and the `audit_json_vars` line in `run_audit.sh` consume the value rather
  than defining it, so they follow automatically
- **24 test titles did not match the benchmark.** A title is the line an assessor reads in the
  report, and these had drifted from the V2R9 wording: `FIPS 140-3 approved` where the benchmark
  writes `FIPS 140-3-approved`, `the CAC smart card driver` where it writes `the common access card
  (CAC) smart card driver`, `A RHEL 9 firewall` for `The RHEL 9 firewall`, and dropped trailing
  periods. Titles now carry the benchmark text with its quotation marks removed, matching the RHEL 8
  and the STIG RHEL Fleet convention, and the per-resource qualifier suffixes are preserved. No test logic
  is touched
- the dotted form matches the convention the Ubuntu audit content already uses, where a `vXrY`
  remediation pairs with a `vX.Y.0` audit branch. The paired remediation role resolves this branch
  through `audit_git_version: "benchmark_{{ benchmark_version }}"`, so the two must move together


## Based on STIG V2R9 - 2026 benchmark_v2r9 cycle

RHEL-09-211045 (addresses #38; thank you @mbc3): restored the `.conf`-only drop-in glob on this branch and rewrote the exec so grep's exit code no longer decides the verdict. The v2r8 variant of the #30 fix greps /etc/systemd/system.conf.d/* (all filenames, correct there because the v2r8 remediation drop-in carries no extension) and reached this branch through the latest -> benchmark_v2r9 merge, silently reverting the V2R9 `.conf` strictness. The check now greps /etc/systemd/system.conf plus system.conf.d/*.conf with `grep -hs ... || true`: -h stops grep prefixing filenames (which would break the ^-anchored stdout matchers), -s replaces the 2>/dev/null redirect so the useless cat could go, and `|| true` pins exit-status to 0 so a missing setting yields one stdout failure instead of an exit-status failure plus a matcher failure. Both matchers now tolerate optional whitespace around the key and the =, and the negative matcher was confirmed complete against systemd-system.conf(5) (the only non-none values are reboot-force, poweroff-force, reboot-immediate and poweroff-immediate). A suffixless drop-in is no longer accepted: systemd reads only *.conf files under system.conf.d/ (conf_files_list_dropins passes a ".conf" suffix), so such a file never takes effect, and the V2R9 remediation role writes 55-CtrlAltDel-BurstAction.conf.
RHEL-09-252035 (addresses #29 follow-up; thank you @mbc3): made the DNS check self-detecting and removed the hard dependency on the rhel9stig_dns_processing_mode goss var. The earlier systemd-resolved fix gated on `{{ if eq .Vars.rhel9stig_dns_processing_mode ... }}`, which goss evaluates with missingkey=error - so any host whose goss vars file lacked that key (e.g. a remediation role predating the bridge-template change) aborted the whole check ("map has no entry"). The check now counts non-stub nameservers in /etc/resolv.conf plus DNS= servers in /etc/systemd/resolved.conf(+.d) and passes when either provides at least two, with no .Vars dependency beyond the rule toggle - matching the self-detecting RHEL-10-800060 approach.
V2R9 benchmark bump (446 -> 445 rules; 1 rule removed, 0 added). Coverage verified 445/445 against the V2R9 XCCDF.
vars/STIG.yml benchmark_version bumped v2r8 -> v2r9; run_audit.sh BENCHMARK_VER v2r8 -> v2r9 (BENCHMARK_OS=RHEL9 unchanged); README banner updated v2r8/April -> v2r9/July 2026
removed RHEL-09-255130 (V-258002, SSH daemon compression) per V2R9: deleted cat_2/RHEL-09-25xxxx/RHEL-09-255130.yml, the rhel_09_255130 toggle and the orphan sshd_config.compress value in vars/STIG.yml
RHEL-09-211045: audit path updated to /etc/systemd/system.conf.d/55-CtrlAltDel-BurstAction.conf (V2R9 requires the drop-in to end in .conf)
RHEL-09-255120: mode check tightened to 0600 or less permissive (stdout regex /(4|6)(0|4)0/ -> /[4,6]00/) and title reworded 0640 -> 0600
RHEL-09-653110: audit-config mode check tightened to 0600 or less permissive (stdout regex /[4,6][0,4]0/ -> /[4,6]00/) and the exec widened to stat all three V2R9-checked paths (/etc/audit/rules.d/, /etc/audit/audit.rules, /etc/audit/auditd.conf), previously only /etc/audit/rules.d/*.rules
RHEL-09-654097 and RHEL-09-654215 through 654255: rewrote both the file-contents and the auditctl -l stdout checks from watch (-w) to the V2R9 syscall form (-a always,exit -F arch=b32/b64 -F path=... -F perm=wa ... -k <key>); 654250/654255 add -F auid>=1000 -F auid!=unset; 654097 uses the four crond_t execve rules. The opasswd path stays /etc/security/opasswd (the V2R9 fixtext /etc/opasswd is a DISA typo; the V2R9 check-content uses /etc/security/opasswd)
12 Rule_ID revisions bumped to their V2R9 values (RHEL-09-213010/213015/213025/213070/213075/213080, 215015, 232040, 411070, 611010, 611180, 671015); the 211045/255120/653110/654097/654215-654255 Rule_IDs were bumped alongside their check changes above
title reconciliation to V2R9: RHEL-09-214020 corrected to "locally installed software packages" (was the 214015 external-repositories wording), RHEL-09-611180 "pcscd service" -> "pcscd socket", RHEL-09-671020 "FIPS 140-2/140-3" -> "FIPS 140-3", RHEL-09-653040 restored the dropped word "reaches"
RHEL-09-252035 (addresses #31; thank you @mbc3): made the two-name-server check DNS-mode-aware. When rhel9stig_dns_processing_mode is 'systemd-resolved' the check now validates the DNS= key (at least two servers) in /etc/systemd/resolved.conf (+ resolved.conf.d/*.conf) via a command resource, since under systemd-resolved /etc/resolv.conf holds only the 127.0.0.53 stub; otherwise it keeps the existing /etc/resolv.conf nameserver check. Added a rhel9stig_dns_processing_mode default (none) to vars/STIG.yml; the paired remediation role exposes the live value through the goss bridge template
RHEL-09-611195/611200 (addresses #30): rewrote the emergency/rescue authentication checks from a file resource that hardcoded one drop-in filename (emergency.service.conf/rescue.service.conf, exists:true) to a command resource that greps both the vendor unit (/usr/lib/systemd/system/{emergency,rescue}.service) and every drop-in (.../*.conf), matching the DISA check (the setting is compliant in either the default unit or any drop-in file). Fixes a false finding on hosts that carry the setting via the systemd-standard override.conf or the unmodified vendor unit
RHEL-09-611170/211045/231195 (same drop-in-path bug class): same file -> command conversion for the sssd certificate_verification, CtrlAltDelBurstAction, and cramfs-blacklist checks, which likewise hardcoded a single .conf path where the DISA check greps multiple locations (sssd.conf + conf.d/, system.conf + system.conf.d/, modprobe.conf + modprobe.d/); each now passes regardless of which file provides the setting, and the 211045/231195 positive+negative content matchers are preserved as command stdout matchers

## Based on STIG V2R8 - 2026 benchmark_v2r8 cycle

RHEL-09-252035 (addresses #29 follow-up; thank you @mbc3): made the DNS check self-detecting and removed the hard dependency on the rhel9stig_dns_processing_mode goss var. The earlier systemd-resolved gate `{{ if eq .Vars.rhel9stig_dns_processing_mode ... }}` aborts under goss missingkey=error when a host's goss vars file lacks that key (e.g. a remediation role predating the bridge-template change). The check now counts non-stub nameservers in /etc/resolv.conf plus DNS= servers in /etc/systemd/resolved.conf(+.d) and passes when either provides at least two, with no .Vars dependency beyond the rule toggle (matching self-detecting RHEL-10-800060).
RHEL-09-611195/611200/611170/211045/231195 (addresses #30; thank you @mbc3): converted these checks from a file resource that hardcoded one drop-in filename to a command resource that greps every location DISA checks, so a host carrying the setting under a different filename (e.g. the systemd-standard override.conf) or in the vendor default no longer false-fails. 611195/611200 grep the vendor unit (/usr/lib/systemd/system/{emergency,rescue}.service) plus /etc/systemd/system/*.service.d/*.conf for the sulogin ExecStart; 611170 greps /etc/sssd/sssd.conf + conf.d/*; 211045 greps /etc/systemd/system.conf + system.conf.d/* (all files, matching DISA's recursive grep and catching the v2r8 drop-in name that has no .conf extension); 231195 greps /etc/modprobe.conf + modprobe.d/*. Each exec cats its targets (missing paths silenced) then greps, so a missing file cannot turn a match into a grep error; 211045/231195 keep their positive and negative content matchers as command stdout matchers
RHEL-09-252035 (addresses #31; thank you @mbc3): made the two-name-server check DNS-mode-aware. When rhel9stig_dns_processing_mode is 'systemd-resolved' the check now validates the DNS= key (at least two servers) in /etc/systemd/resolved.conf (+ resolved.conf.d/*.conf) via a command resource, since under systemd-resolved /etc/resolv.conf holds only the 127.0.0.53 stub; otherwise it keeps the existing /etc/resolv.conf nameserver check. Added a rhel9stig_dns_processing_mode default (none) to vars/STIG.yml; the paired remediation role exposes the live value through the goss bridge template
V2R8 benchmark bump (446 -> 446 rules; updates-only, no add/remove)
8 goss files moved cat_2/RHEL-09-NNxxxx/ subdirs -> cat_1/ flat for severity-bumped rules (215100, 215105, 255064, 255065, 255070, 255075, 671020, 672050) with Cat: 2 -> Cat: 1 in goss metadata
46 Rule_ID metadata lines updated to V2R8 SV-* values (27 expected from V2R7 -> V2R8 XCCDF + 19 pre-existing audit-repo drifts surfaced)
5 Vul_ID base corrections for rules with wrong V-* in audit metadata: RHEL-09-214015 (V-257826 -> V-257820), RHEL-09-231070 (V-257854 -> V-257855), RHEL-09-232210 (V-257923 -> V-257922), RHEL-09-271090 (V-258029 -> V-258028), RHEL-09-654097 (V-274878 -> V-279936)
vars/STIG.yml benchmark_version bumped v2r7 -> v2r8
run_audit.sh BENCHMARK_VER bumped v2r7 -> v2r8 (with v prefix preserved per RHEL convention, opposite of Ubuntu)
README banner updated V2R7 -> V2R8
fixed RHEL-09-251045 goss toggle gate: was `rhel_09_251040`, corrected to `rhel_09_251045` (selective `--vars` runs of rule 251045 silently escaped under the wrong toggle)
fixed RHEL-09-231190 goss `Cat:` metadata: 2 -> 1 (file is in cat_1/ and rule is HIGH severity; metadata drift pre-existed V2R8 cycle)
fixed RHEL-09-653120 goss YAML document marker: added blank line after `---` to match 445/446 sibling convention

July 2026 community issue fixes.
fixed RHEL-09-231105 goss /boot/efi nosuid check: corrected the inverted `grep -v nosuid` and the malformed test bracket so a /boot/efi mounted with nosuid passes instead of always returning Investigate (addresses #14; thank you @mbc3)
fixed RHEL-09-252040 goss NetworkManager DNS-mode regex to accept none, default, or systemd-resolved per the STIG (was none only), and corrected the malformed CCI-00366 to CCI-000366 (addresses #15; thank you @mbc3)
fixed RHEL-09-252020 goss chrony check: dropped the `.mil` restriction so any configured timeserver with maxpoll 1-16 passes, matching the STIG and the remediation role default servers; also tightened the maxpoll bound with a word boundary so values greater than 16 correctly fail (the prior `([1-9]|1[0-6])` matched the leading digit of 17+) (addresses #16; thank you @mbc3)
fixed RHEL-09-651035 goss: relaxed the over-strict aide ruleset regex to verify `xattrs` (the full-string match failed the remediation role aide.conf), corrected the title from "Access Control Lists (ACLs)" to "extended attributes", and renamed the check to aide_all_xattrs to match SV-258139 (addresses #13; thank you @mbc3)
relaxed the same over-strict aide regex on RHEL-09-651030 (verifies `acl`) and RHEL-09-651020 (verifies `sha512`), which carried the identical brittle pattern
corrected 8 malformed CCI metadata values missing leading zeros to their 6-digit XCCDF values: RHEL-09-252035, RHEL-09-252045, RHEL-09-252050, RHEL-09-411065, RHEL-09-411070 (CCI-000366), RHEL-09-411040 (CCI-000016), RHEL-09-411045 (CCI-000764), RHEL-09-672020 (CCI-003123)
reconciled two touched rules to the V2R8 XCCDF: RHEL-09-252020 added CCI-004923 and CCI-004926, and RHEL-09-411070 Vul_ID corrected V-258052 to V-258053
relaxed the RHEL-09-611195 and RHEL-09-611200 goss checks: removed the requirement that the RPM-owned base units /usr/lib/systemd/system/{emergency,rescue}.service have their ExecStart/ExecStartPre lines commented out (that requirement conflicted with RHEL-09-214030's rpm -Va integrity check). The checks now verify only that the override drop-in under /etc/systemd/system/*.service.d/ carries the sulogin ExecStart, matching DISA's check (which accepts the setting in the drop-in) and the remediation role's new reset-style drop-in (supports ansible-lockdown/RHEL9-STIG#172; thank you @mbc3)
corrected the README goss documentation link to the krameff fork (https://github.com/krameff/goss/blob/devel/docs/index.md), matching the goss source the audit repos migrated to and the RHEL10-CIS-Audit / RHEL10-STIG-Audit siblings (was the stale goss-org/goss link); bumped run_audit.sh AUDIT_BIN_MIN_VER from 0.4.4 to 0.4.8 to match the documented `goss >= 0.4.8` requirement and the sibling audit repos
also pointed the README `[Goss]` link at the krameff fork (github.com/krameff/goss) instead of the upstream goss.rocks, and removed the stray parentheses around the `[goss documentation]` reference-link target (they broke the link)

RHEL-09-611180: goss now checks the pcscd socket (`pcscd.socket`) instead of the pcscd service, per the V2R8 XCCDF check-content (`systemctl is-active pcscd.socket`). Title left as the DISA-verbatim "pcscd service". Mirrors the RHEL10-STIG-Audit RHEL-10-200611 fix.
RHEL-09-271065: fixed a double-`.d` in the goss path (`{{ rhel9stig_dconf_db }}.d/00-screensaver` rendered `local.d.d`); dropped the stray literal `.d` so it matches the remediated path `local.d/00-screensaver` (and sibling 271075)
RHEL-09-232225: corrected goss title "owned" -> "group-owned" (the check uses `stat -c %G`); RHEL-09-654190: corrected goss title "init command" -> "poweroff command" (the check targets `/usr/sbin/poweroff`)
run_audit.sh: read only the first line of `goss -v` (awk NR==1) so a multi-line goss banner cannot corrupt the parsed version; fixed two message typos ("needs to run", "does not meet minimum")

Full goss metadata reconciliation to the V2R8 XCCDF (80 rule files). Coverage 446/446, all Cat/severity already correct.
reconciled 2 stale Rule_ID revisions: RHEL-09-431015 (r958944 -> r1045159) and RHEL-09-653090 (r1101918 -> r1155630)
corrected 9 Vul_ID values: RHEL-09-212040, RHEL-09-214020, RHEL-09-232050, RHEL-09-252075, RHEL-09-433016, RHEL-09-654210, and fixed the SV- prefix on RHEL-09-215015, RHEL-09-215060, RHEL-09-654097 (were SV-, now V-)
reconciled 70 CCI sets to the XCCDF: added CCIs DISA introduced in later releases (for example CCI-003992, CCI-004066, CCI-004062, CCI-004046, CCI-004923/004926, CCI-004895, CCI-003938) to the rules that lacked them, and corrected wrong/typo CCIs (RHEL-09-651010/651015 CCI-001774 -> CCI-001744, RHEL-09-255010/255015 CCI-002322 -> CCI-002422, RHEL-09-271020/271025/271035 CCI-001985 -> CCI-001958, RHEL-09-232035 CCI-001439 -> CCI-001493, RHEL-09-251035 CCI-000366 -> CCI-000382, RHEL-09-412040 -> CCI-000054, RHEL-09-611145 CCI-002048 -> CCI-002038)

## Based on STIG V2R7 - May updates
Alignment
missing rule added
company naming
CONTRIBUTING.rst rebranded to Ansible-Lockdown Projects
fixed 7-digit STIG_ID typos in RHEL-09-211030 and RHEL-09-211040 goss tests
fixed STIG_ID metadata in RHEL-09-271095 goss (was incorrectly set to RHEL-09-271085)
fixed 7-digit .Vars typos and comamnd typo in RHEL-09-271100 and RHEL-09-271110 goss tests
fixed Rule_ID prefix (V- to SV-) and updated to V2R7 revision in RHEL-09-213100 goss
run_audit.sh: drop fragile `grep -w` from VERSION_ID detection (lesson #19) and add BENCHMARK_OS fallback when detection produces empty result (lesson #42)
Goss test titles aligned verbatim to V2R7 XCCDF for 12 controls where the audit title was cross-pasted, stale from a prior benchmark version, or contained a literal SV-ID: 213025 (kernel kexec->kernel pointer addresses), 215101 (SV-ID->Postfix package), 251045 conf (TCP syncookies->BPF JIT hardening), 271065 (15->10 minutes), 412035 (15->10 minutes), 412045 (concurrent sessions->log username on unsuccessful logon), 412070 (per-user umask->system default profile), 431016 (RHEL 8->RHEL 9), 432035 (privilege elevation->su command), 611040 (pam_faillock->password complexity in password-auth), 611045 (pam_faillock->password complexity in system-auth), 653015 (audit package->audit service enabled)
RHEL-09-271065 goss test: three bug fixes - (1) path appended .d suffix (was /etc/dconf/db/local/ would never exist; rem writes to local.d/), (2) section-header regex was a malformed character class /^\/[org\/...\]/ that matched literal "/" + one-of-set; corrected to /^\[org\/gnome\/desktop\/session\]$/, (3) content regex extended to accept the uint32 prefix produced by the rem and tightened max from 900 to 600 per XCCDF "greater than 600 is a finding".
RHEL-09-214025 goss title: added trailing period to align verbatim with V2R7 XCCDF.


## 2.7.0 Based on STIG V2R7 05 January 2026

Cat I
- 211010 - RuleID updated
- 211045 - Rewritten to use drop in file replacement
- 212020 - RuleID updated
- 214025 - RuleID updated
- 215060 - RuleID updated
- 671010 - RuleID updated
- 672020 - RuleID updated

Cat II

- 213010 - moved to drop in file
- 213015 - moved to drop in file
- 213020 - moved to drop in file
- 213025 - moved to drop in file
- 213030 - moved to drop in file
- 213035 - moved to drop in file
- 213070 - moved to drop in file
- 213075 - moved to drop in file
- 213080 - moved to drop in file
- 213085 - wont run if 213040 is true
- 213090 - wont run if 213040 is true
- 213095 - wont run if 213040 is true
- 213100 - wont run if 213040 is true
- 213105 - moved to drop in file
- 214030
- 215035 - no longer rsh-server now disable epel - new variable option
- 215045
- 215101
- 231105
- 231110
- 231115
- 231120
- 231200 - excluded vfat filesystem mount from search
- 232040 - Added group and change mode to symbolic
- 232240 - changed to capture any system user greater than UID 999
- 252040 - Extended variable option for NetworkManager DNS options default none
- 251035 - moved to drop in file
- 253010 - moved to drop in file
- 253015 - moved to drop in file
- 253020 - moved to drop in file
- 253025 - moved to drop in file
- 253030 - moved to drop in file
- 253040 - moved to drop in file
- 253045 - moved to drop in file
- 253050 - moved to drop in file
- 253055 - moved to drop in file
- 253060 - moved to drop in file
- 253070 - moved to drop in file
- 253075 - moved to drop in file
- 254010 - moved to drop in file
- 254105 - moved to drop in file
- 254020 - moved to drop in file
- 254025 - moved to drop in file
- 254030 - moved to drop in file
- 254035 - moved to drop in file
- 254040 - moved to drop in file
- 255100
- 255115 - added owner and group
- 255130
- 271065 - updated value to 10mins from 15min
- 411115 - Removed
- 412075 - Removed
- 412080 - changed timeout to 10mins
- 431016 ****NEEDS LOOKING AT*****
- 432025
- 611160
- 611170
- 611195 - rewrite - drop in file
- 611200 - rewrite - drop in file
- 611190 - rewritten to have check no longer manual
- 652025 - Improved test
- 652055 - rewritten and rainer script option added
- 653040
- 653090
- 653110
- 654101
- 654015
- 654020
- 654025
- 654065
- 654070
- 654075
- 654080
- 654096 - now 654097
- 654205
- 654210
- 654260 - removed

## 2.5.0 Based on STIG V2R5 07 August 2025

- Removed Requirements
  - RHEL-09-255055
  - RHEL-09-255060
  - RHEL-09-653115
  - RHEL-09-672025

- Added Requirements
  - RHEL-09-654096 - New rule to audit

- RuleID update for all listed
  - RHEL-09-212020
  - RHEL-09-213010
  - RHEL-09-213015
  - RHEL-09-213020
  - RHEL-09-213025
  - RHEL-09-213030
  - RHEL-09-213035
  - RHEL-09-213040
  - RHEL-09-213070
  - RHEL-09-213075
  - RHEL-09-213080
  - RHEL-09-213105
  - RHEL-09-231140
  - RHEL-09-232104
  - RHEL-09-232245
  - RHEL-09-411040
  - RHEL-09-412035
  - RHEL-09-251045
  - RHEL-09-253010
  - RHEL-09-253015
  - RHEL-09-253020
  - RHEL-09-253025
  - RHEL-09-253030
  - RHEL-09-253035
  - RHEL-09-253040
  - RHEL-09-253045
  - RHEL-09-253050
  - RHEL-09-253055
  - RHEL-09-253060
  - RHEL-09-253065
  - RHEL-09-253075
  - RHEL-09-254010
  - RHEL-09-254015
  - RHEL-09-254020
  - RHEL-09-254025
  - RHEL-09-254030
  - RHEL-09-254035
  - RHEL-09-254040
  - RHEL-09-215015
  - RHEL-09-215060
  - RHEL-09-215105
  - RHEL-09-231115
  - RHEL-09-232020
  - RHEL-09-232180
  - RHEL-09-232185
  - RHEL-09-232200
  - RHEL-09-232205
  - RHEL-09-251020
  - RHEL-09-251035
  - RHEL-09-252065
  - RHEL-09-432025
  - RHEL-09-432030
  - RHEL-09-611085
  - RHEL-09-611160
  - RHEL-09-611195
  - RHEL-09-611200
  - RHEL-09-651010
  - RHEL-09-651025
  - RHEL-09-652010
  - RHEL-09-652055
  - RHEL-09-653035
  - RHEL-09-653090
  - RHEL-09-653120
  - RHEL-09-654010
  - RHEL-09-654015
  - RHEL-09-654020
  - RHEL-09-654025
  - RHEL-09-654065
  - RHEL-09-654070
  - RHEL-09-654075
  - RHEL-09-654080
  - RHEL-09-654205
  - RHEL-09-654210
  - RHEL-09-654096
  - RHEL-09-654220
  - RHEL-09-672020

## V2r4

- RuleID for all listed
  - RHEL-09-212020 - ID
  - RHEL-09-212045 - title and requirements
  - RHEL-09-215060 - ID
  - RHEL-09-215101 - New control to install postfix
  - RHEL-09-232040 - ID and updated
  - RHEL-09-232200 - check files only
  - RHEL-09-232205 - ID
  - RHEL-09-255045 - ID
  - RHEL-09-255105 - All config files
  - RHEL-09-255110 - All config files
  - RHEL-09-255115 - title and requirement
  - RHEL-09-411045 - ID
  - RHEL-09-431016 - New control selinux
  - RHEL-09-611205 - rule removed
  - RHEL-09-232265 - rule removed
  - RHEL-09-654025 - ID updated
  - RHEL-09-671015 - ID updated

## V2r3

- RuleID Updates
- CCI Updates
- package removals/additions now dont skip if package present or not but run through giving correct state
- Upgraded several control to disruption_high
- authselect updates for faillock related controls
- var dictionaries renamed to allow easier overridding of variables
- RHEL-09-672010 - Becomes RHEL-09-215100
- RHEL-09-672020 - moved to CAT1 and approach changed to remediate inline with documentation
- RHEL-09-672030 - removed
- RHEL-09-171011 - Added
- RHEL-09-232103 - Added
- RHEL-09-232104 - Added
- RHEL-09-251025 - Added firewalld reload as issues seen for new connections
- RHEL-09-255064 - Added
- RHEL-09-255070 - Added
- RHEL-09-433016 - Added fapolicyd ading rules and testing - new var rhel9stig_allow_fapolicy_updates
- RHEL-09-610205 - title update
- RHEL-09-652035 - removed
- RHEL-09-653110 - added audit.rules
- RHEL-09-653130 - moved to 653xxx as 652035 no longer present
- RHEL-09-672035 - removed
- RHEL-09-672040 - removed
- RHEL-09-672045 - moved to 215105
