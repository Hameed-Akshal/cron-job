# Linux automation labs

Three Linux exercises for a **disposable Ubuntu 24.04 VM**: a verified MySQL restore, a scheduled health check with production-style failure handling, and a cron versus systemd comparison. Do not run the database setup or scheduler experiments on a production machine. The examples use synthetic data and localhost only.

## 1. Back up and verify a MySQL restore

**Goal:** run the backup with a read-only account, restore it to a separate test database, and make the drill fail when the restored data differs.

1. Install MySQL and create a private directory. Use a fresh VM: the following SQL creates two schemas with lab-specific names.

```bash
sudo apt-get update
sudo apt-get install -y mysql-server
sudo systemctl start mysql
install -d -m 700 "$HOME/linux-automation-lab"
cd "$HOME/linux-automation-lab"
sudo env MYSQL_HISTFILE=/dev/null mysql
```

2. In the MySQL shell, run the SQL below. Record the two generated passwords briefly in a password manager, not in files, shell history, or Git. Backups of real systems need their own scope and retention policy.

```sql
CREATE DATABASE cron_lab_source;
CREATE DATABASE cron_lab_restore;
CREATE TABLE cron_lab_source.inventory (
  id INT PRIMARY KEY,
  item VARCHAR(40) NOT NULL
) ENGINE=InnoDB;
INSERT INTO cron_lab_source.inventory VALUES (1, 'sensor'), (2, 'gateway');

CREATE USER 'cron_lab_backup'@'localhost' IDENTIFIED BY RANDOM PASSWORD;
GRANT SELECT ON cron_lab_source.* TO 'cron_lab_backup'@'localhost';

CREATE USER 'cron_lab_restore'@'localhost' IDENTIFIED BY RANDOM PASSWORD;
GRANT SELECT, CREATE, INSERT, DROP ON cron_lab_restore.* TO 'cron_lab_restore'@'localhost';
EXIT;
```

3. Configure two client login paths. Each command prompts for the matching generated password. Do this only under the lab VM's normal user. MySQL stores these in the user's obfuscated, not encrypted, client login file; restrict account and file access.

```bash
mysql_config_editor set --login-path=cron-lab-backup --host=localhost --user=cron_lab_backup --password
mysql_config_editor set --login-path=cron-lab-restore --host=localhost --user=cron_lab_restore --password
```

4. Save this as **backup-restore.sh**. It creates a private temporary dump, does not select a destination database from inside the dump, and compares sorted fixture rows after restoring. The flags are intentionally scoped to this single InnoDB table: no triggers, table locks, tablespace metadata, or GTID changes. Do not generalize this privilege set to arbitrary schemas.

```bash
#!/usr/bin/env bash
set -euo pipefail
umask 077
scratch=$(mktemp -d)
trap 'rm -rf -- "$scratch"' EXIT

query='SELECT id, item FROM inventory ORDER BY id'
mysql --login-path=cron-lab-backup --batch --skip-column-names cron_lab_source \
  -e "$query" > "$scratch/source.tsv"

mysqldump --login-path=cron-lab-backup --single-transaction --skip-lock-tables \
  --no-tablespaces --set-gtid-purged=OFF --skip-triggers --skip-add-locks \
  --skip-disable-keys cron_lab_source inventory > "$scratch/inventory.sql"
test -s "$scratch/inventory.sql"

mysql --login-path=cron-lab-restore cron_lab_restore < "$scratch/inventory.sql"
mysql --login-path=cron-lab-restore --batch --skip-column-names cron_lab_restore \
  -e "$query" > "$scratch/restored.tsv"
diff -u "$scratch/source.tsv" "$scratch/restored.tsv"
printf '%s\n' 'PASS: restoration matches the source fixture'
```

5. Run **bash backup-restore.sh**. Expect the PASS line and exit status 0. The source fixture is intentionally static while running the test. A production restore check should compare a consistent snapshot, validate schema and business invariants, retain monitored encrypted backups, and measure restore time.
6. Test denied write access: the command below must fail without changing the source (the WHERE clause also makes it a no-op if grants were misconfigured). If it succeeds, fix the account grants before calling the demo finished.

```bash
mysql --login-path=cron-lab-backup cron_lab_source \
  -e 'UPDATE inventory SET item = item WHERE id = 0'
```

7. Clean up demo resources when done. Only issue these exact DROP statements on the disposable lab VM.

```bash
sudo mysql <<'SQL'
DROP DATABASE cron_lab_restore;
DROP DATABASE cron_lab_source;
DROP USER 'cron_lab_restore'@'localhost', 'cron_lab_backup'@'localhost';
SQL
mysql_config_editor remove --login-path=cron-lab-backup
mysql_config_editor remove --login-path=cron-lab-restore
```

## 2. Run a health check with locking, bounded retries and alerts

**Goal:** a second invocation does not overlap, HTTP failures have bounded retries, and an independent schedule can detect a missed successful check.

1. Install tools and start a static localhost endpoint in a separate terminal:

```bash
sudo apt-get install -y cron curl util-linux coreutils python3 shellcheck bats
install -d -m 700 "$HOME/linux-automation-lab"
cd "$HOME/linux-automation-lab"
mkdir -p web
printf '%s\n' 'ok' > web/health
python3 -m http.server 18080 --bind 127.0.0.1 --directory web
```

2. Save this as **run-health.sh**. It never clears a valid heartbeat on failure. All status lines go to stdout so either cron or systemd can capture them. A busy lock returns 75; a completed check returns 0; a failed retry budget returns 1.

```bash
#!/usr/bin/env bash
set -euo pipefail
umask 077
state_dir=${STATE_DIR:-"$HOME/.local/state/linux-automation-lab"}
health_url=${HEALTH_URL:-http://127.0.0.1:18080/health}
mkdir -p -- "$state_dir"

log() { printf 'ts=%s event=%s\n' "$(date -u +%FT%TZ)" "$1"; }
exec 9>"$state_dir/health.lock"
if ! flock -n 9; then
  log skipped_lock_busy
  exit 75
fi
for attempt in 1 2 3; do
  if timeout --kill-after=1s 5s curl --fail --silent --show-error \
      --max-time 4 --output /dev/null -- "$health_url"; then
    stamp=$(mktemp "$state_dir/.last-success.XXXXXX")
    trap 'rm -f -- "$stamp"' EXIT
    date +%s > "$stamp"
    mv -f -- "$stamp" "$state_dir/last-success"
    log health_ok
    exit 0
  fi
  log "retry_${attempt}_failed"
  if (( attempt < 3 )); then sleep "$attempt"; fi
done
log health_failed
exit 1
```

3. Save this as **check-freshness.sh**. This is the alert check, not a notifier integration: send its nonzero result to a monitor, or have cron deliver the output if local mail is configured. An independent host is needed to detect an outage of the scheduling host itself.

```bash
#!/usr/bin/env bash
set -euo pipefail
state_dir=${STATE_DIR:-"$HOME/.local/state/linux-automation-lab"}
max_age=${MAX_AGE_SECONDS:-180}
if ! [[ $max_age =~ ^[1-9][0-9]{0,8}$ ]]; then
  printf '%s\n' 'ERROR: invalid MAX_AGE_SECONDS' >&2
  exit 2
fi
if ! IFS= read -r last 2>/dev/null < "$state_dir/last-success" ||
   ! [[ $last =~ ^[1-9][0-9]{0,11}$ ]]; then
  printf '%s\n' 'ALERT: no valid success heartbeat' >&2
  exit 1
fi
age=$(( $(date +%s) - last ))
if (( age < 0 || age > max_age )); then
  printf 'ALERT: heartbeat age=%ss (limit=%ss)\n' "$age" "$max_age" >&2
  exit 1
fi
printf 'OK: heartbeat age=%ss\n' "$age"
```

4. Run **bash run-health.sh** followed by **bash check-freshness.sh**. Expect **event=health_ok** and **OK**. Stop the endpoint with Ctrl-C and rerun the job. Expect **event=health_failed** and exit 1. With no fresh successes, the watchdog alerts once the age exceeds 180 seconds. Start the endpoint again before the next lab.
5. Save **health.bats** next to the two scripts. The tests use a stubbed curl and isolated temp directories, not a real server.

```bash
#!/usr/bin/env bats

setup() {
  export STATE_DIR="$BATS_TEST_TMPDIR/state"
  mkdir -p "$STATE_DIR" "$BATS_TEST_TMPDIR/bin"
  export PATH="$BATS_TEST_TMPDIR/bin:$PATH"
  cat > "$BATS_TEST_TMPDIR/bin/curl" <<'SH'
#!/usr/bin/env bash
exit "${CURL_EXIT:-0}"
SH
  chmod +x "$BATS_TEST_TMPDIR/bin/curl"
}

@test "success creates a readable heartbeat" {
  run bash "$BATS_TEST_DIRNAME/run-health.sh"
  [ "$status" -eq 0 ]
  [[ "$output" == *event=health_ok* ]]
  run bash "$BATS_TEST_DIRNAME/check-freshness.sh"
  [ "$status" -eq 0 ]
}

@test "second invocation does not overlap" {
  exec 8>"$STATE_DIR/health.lock"
  flock -n 8
  run bash "$BATS_TEST_DIRNAME/run-health.sh"
  [ "$status" -eq 75 ]
  [ ! -e "$STATE_DIR/last-success" ]
}

@test "failed probes do not create a heartbeat" {
  export CURL_EXIT=22
  run bash "$BATS_TEST_DIRNAME/run-health.sh"
  [ "$status" -eq 1 ]
  [[ "$output" == *event=health_failed* ]]
  [ ! -e "$STATE_DIR/last-success" ]
}

@test "old heartbeat triggers a missed-run alert" {
  printf '%s\n' "$(( $(date +%s) - 181 ))" > "$STATE_DIR/last-success"
  run bash "$BATS_TEST_DIRNAME/check-freshness.sh"
  [ "$status" -eq 1 ]
  [[ "$output" == *ALERT* ]]
}
```

6. Run these commands locally and use the same commands in GitHub Actions if you later check these extracted scripts into the repo. This guide does not enable CI or install schedulers automatically.

```bash
bash -n run-health.sh
bash -n check-freshness.sh
shellcheck backup-restore.sh run-health.sh check-freshness.sh
bats health.bats
```

## 3. Compare cron with a persistent systemd timer

**Goal:** schedule the same health job in two ways, compare logs, and observe what happens when a scheduled window is missed. Run one scheduler at a time. Keep the localhost server up. These examples assume a normal interactive VM user with a working **systemctl --user** manager.

1. Check **systemctl --user status** and the cron daemon (**systemctl status cron**); install/start cron in the lab VM if needed. With **crontab -e**, add these two marked entries to your user table, preserving other lines. Ubuntu cron supplies HOME; the explicit PATH below serves both scripts. Schedule the watchdog separately from the job.

```cron
* * * * * /usr/bin/env PATH=/usr/bin:/bin /usr/bin/bash "$HOME/linux-automation-lab/run-health.sh" >> "$HOME/linux-automation-lab/cron.log" 2>&1 # linux-automation-lab
*/2 * * * * /usr/bin/env PATH=/usr/bin:/bin /usr/bin/bash "$HOME/linux-automation-lab/check-freshness.sh" >> "$HOME/linux-automation-lab/cron.log" 2>&1 # linux-automation-lab
```

2. Check **crontab -l** and **tail -n 10 ~/linux-automation-lab/cron.log** after the next minute. In this dedicated VM only, stop cron with **sudo systemctl stop cron**, wait across two minute boundaries, and start it with **sudo systemctl start cron**. The every-minute check should resume at the next match; ordinary cron does not replay the missed slots. Remove only the two marked lines with **crontab -e** before the systemd demo.
3. Create **~/.config/systemd/user/**, then save the following two files there.

**cron-lab-health.service**

```ini
[Unit]
Description=Linux automation lab health check

[Service]
Type=oneshot
ExecStart=/usr/bin/bash %h/linux-automation-lab/run-health.sh
TimeoutStartSec=30s
NoNewPrivileges=yes
```

**cron-lab-health.timer**

```ini
[Unit]
Description=Run the Linux automation lab health check every minute

[Timer]
OnCalendar=*-*-* *:*:00
Persistent=true
AccuracySec=1s

[Install]
WantedBy=timers.target
```

4. Reload, start, and inspect. The timer targets the matching service automatically. With the cron lines removed, you can still run the freshness script manually.

```bash
systemctl --user daemon-reload
systemctl --user enable --now cron-lab-health.timer
systemctl --user list-timers cron-lab-health.timer
systemctl --user status cron-lab-health.timer
journalctl --user -u cron-lab-health.service --since '10 minutes ago'
```

5. After at least one successful trigger, stop the timer using **systemctl --user stop cron-lab-health.timer**. Wait across two minute boundaries and start it with **systemctl --user start cron-lab-health.timer**. Inspect the journal: for this calendar timer, **Persistent=true** causes a catch-up run on reactivation if at least one firing was missed; it does not run once per missed minute. The user manager must be running. Do not enable lingering merely to run this test.
6. Turn off the lab schedule. Verify the two marked cron entries are absent, then disable and remove only these user units:

```bash
systemctl --user disable --now cron-lab-health.timer
systemctl --user stop cron-lab-health.service
rm -f -- "$HOME/.config/systemd/user/cron-lab-health.service" \
  "$HOME/.config/systemd/user/cron-lab-health.timer"
systemctl --user daemon-reload
```

Stop the Python server in its terminal with Ctrl-C. Keep the lab scripts and logs for your portfolio write-up, or remove just the lab directory after reviewing its contents. Record the tested versions, failure output and catch-up timestamps rather than claiming behavior you did not observe.

## References

- [MySQL: mysqldump options and required privileges](https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html)
- [systemd.timer: calendar timers and Persistent](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)
