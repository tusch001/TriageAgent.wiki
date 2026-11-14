### Alert validation

#### An alert reports six failed logins followed by a successful login for the same account. What does that establish, and what would you verify before escalating?

An alert tells you that a rule matched. Check the underlying events to see what they establish before deciding whether to escalate.

Useful commands:
```
sudo journalctl -u ssh -f
sudo last -n 20
sudo lastb
```
`last` reads `/var/log/wtmp` and shows recent logins, terminals, remote hosts, and session start times. It answers “who logged in successfully recently?” without reading sshd line by line.

*Simulated alert:*

| Time (UTC) | Account | Host | Source IP | Outcome |
|---|---|---|---|---|
| 09:14:01–09:14:28 | `alex` | `srv-01` | `198.51.100.24` | Six failures |
| 09:14:39 | `alex` | `srv-01` | `203.0.113.17` | One success |

**Contradicted at the source IP level**. The six failures came from 198.51.100.24. The success came 11 seconds after the last failure, from 203.0.113.17. Both used the account alex on srv-01.

**Who made the attempts is still unresolved**. alex is the account name in the logs. One person can use multiple IPs, and multiple people can share an IP.

#### Report

```
On [host], the account [account] had [number] failed SSH login attempts from [source IP], followed [time gap] later by a successful login from [source IP].
On srv-01, the account alex had 6 failed SSH login attempts from 198.51.100.24 followed 11s after the last failure by a successful login from 203.0.113.17.
```

### Corroborating a login

Corroboration means checking a separate source of evidence. The SSH logs show that `alex` authenticated from `203.0.113.17`. As an analyst, you now want to know whether that source fits the account’s expected access path.

#### Your next decision: What one log or record would you check to assess whether the successful login was expected, and what would you look for in it?

```
sudo last | grep alex
```

`last` is a reasonable first check. On `srv-01`, look for a session for `alex` from `203.0.113.17` around `09:14:39 UTC`. A matching entry corroborates that the host recorded a login session.

#### To assess whether the login was *expected*, suppose company policy requires SSH access through a bastion (a managed jump host). What would you look for in the bastion’s session logs?

A bastion entry for alex around `09:14:39 UTC` is a good starting point. Check whether it records a connection to `srv-01` and whether `203.0.113.17` is the bastion address that `srv-01` would see. Together, those details support that the SSH login followed the required path.

#### Suppose the bastion log shows `alex` signed in at `09:14:35 UTC`, but the entry has no destination field. What can you confirm, and what remains unresolved?

The bastion log records a sign-in for the account alex at 09:14:35 UTC. Whether that session opened the SSH connection to srv-01 four seconds later remains unresolved.

#### Suppose a bastion connection log records that the same session opened SSH to `srv-01 at 09:14:39 UTC`, and `203.0.113.17` is the bastion’s outbound IP. What does that corroborate about the successful login, and what remains unresolved about the six failures?

The successful login followed the expected bastion path. Whether the person using alex was authorized is still unresolved.
For the six failures, you know the account, host, time window, and source IP (`198.51.100.24`). The cause of those failures is still open.

### Check for a wider pattern

Search the SSH logs for `198.51.100.24` around the alert time across the hosts you monitor. Suppose you find failed attempts against 12 different accounts on three servers within two minutes.

### What hypothesis does that pattern support, and what would you check next to see whether any of those attempts led to access?

Failed and accepted SSH attempts appear as repeatable sshd lines in plain-text logs—the [grep command](https://www.golinuxcloud.com/grep-command-in-linux/) is the fastest way to pull them from auth.log or secure.

Useful commands:
```
# sudo apt install plocate
locate auth.log   # /var/log/auth.log
# cat /var/log/auth.log | grep 198.51.100.24  # CAVE: cat treats dots as wildcards!
sudo grep -F -- '198.51.100.24' /var/log/auth.log   # -F treats the dots as literal characters
cat /var/log/auth.log | grep 'session opened for user' | grep '2026-11-24T09:'
```

Filtering by source IP and time is a good start. The pattern of failures across 12 accounts on three servers supports a *password-spraying hypothesis*. The logs don’t tell you whether the same password was tried.

Two refinements for checking whether any attempt succeeded:

1. Match the IP literally. By default, grep treats each `.` as a wildcard. Use fixed-string matching for the IP.

```
sudo grep -F -- '198.51.100.24' /var/log/auth.log
```

2. Look for SSH authentication success. A session opened for user entry can come from another service and may omit the source IP. Look for sshd entries such as Accepted password or Accepted publickey, then check the source IP, account, host, and timestamp across all three servers. Use the timestamp format present in the logs.
```
sudo grep -F -- 'from 198.51.100.24 ' /var/log/auth.log |
  grep -F 'sshd' |
  grep -E 'Accepted (password|publickey) for '
```
If the log uses ISO timestamps like the ones in your example, append this filter for the `09:14` and `09:15` minute buckets. Use the date and time zone recorded in the log.
```
grep -E '^2026-11-24T09:1[45]:'
```

#### Suppose you find an Accepted publickey entry for `deploy` from `198.51.100.24` on one of those servers during the same window. What does that confirm, and what remains unresolved about the earlier failures?

The Accepted publickey entry confirms that SSH accepted key authentication for `deploy` from `198.51.100.24`. The earlier failures are separate events and may have targeted other accounts. The success entry alone leaves open whether a session opened and whether the same person made the earlier attempts.

Next check: Suppose you correlate a session opened for user `deploy` entry to that exact SSH connection. What new fact can you record in the case note?

```
At [timestamp and time zone], an SSH session opened on [destination host] for deploy after public-key authentication from `198.51.100.24`. Within the same two-minute window, that source IP was recorded in failed SSH attempts targeting 12 accounts across three servers. Who used the key and what the session accessed remain unknown.
```

### Verify the key

Suppose the SSH authentication log recorded the accepted key’s fingerprint. What inventory or record would you compare it against, and what would a match tell you about who used the key?

```
# cat /home/deploy/.ssh/authorized_keys | grep <fingerprint>
```
`authorized_keys` is a good place to check if `sshd` uses it for `deploy`. The file stores public keys, so compute their fingerprints before searching:
```
sudo ssh-keygen -E sha256 -lf /home/deploy/.ssh/authorized_keys |
  grep -F -- 'SHA256:REPLACE_WITH_LOGGED_FINGERPRINT'
```
A match shows that the key accepted in the log is listed in that file when you inspect it. A key comment can help you look up the registered owner in a key inventory. The identity of whoever used the key remains unresolved.


#### Suppose the inventory assigns the matching key to the deployment pipeline. What record would you check to see whether the pipeline was expected to connect to that server at the time of the alert?

(Git history can identify which commit was deployed.)

To check whether the pipeline connected to the server, start with the CI/CD job’s execution log.

Look for a deployment job running when the `deploy` session opened. Check whether the job log records an SSH step targeting the same server. If the platform records the runner’s outbound IP, compare it with `198.51.100.24`.

#### Suppose you find a deployment job running at the right time, but its log shows no target host. What can you record as confirmed, and what remains unresolved?

The job log confirms that a deployment job ran during the alert window. Whether that job opened the SSH session to the affected server remains unresolved. The key inventory identifies the pipeline as the key’s registered owner.

### Decide whether to escalate

The same source IP was recorded in failed SSH attempts against 12 accounts across three servers and in a successful deploy session. A deployment job ran at the same time, but its log gives no destination that ties it to the session.

#### Would you *close*, *monitor*, or *escalate* this alert? Give one reason based on the evidence and rate your confidence in that decision as low, medium, or high.

*Escalate with medium confidence*. The source IP appeared in failed SSH attempts against 12 accounts across three servers and in a successful deploy session. The CI/CD job ran during the same window, but the available logs haven’t tied it to that session. That combination warrants escalation. Whether the session was unauthorized remains unresolved.

### Count failed events

You’ve filtered logs manually. In Python, the same operation starts by checking one record at a time. Suppose four records have these status values in order:

1. failed
2. success
3. No status field
4. failed

Start with a count of zero. 
In plain English, say when you would add one, how you would handle the missing field, and what the final count would be.

Add *one* for each record whose status is exactly failed. A missing status leaves the outcome unknown. Your decision to leave the count unchanged for success was correct.

| Record | Status | Failed count after checking |
|---|---|---:|
| 1 | `failed` | 1 |
| 2 | `success` | 1 |
| 3 | Missing | 1 |
| 4 | `failed` | 2 |

If the next record has no status, what is the failed count after you check it? 2

### Read an optional field in Python

File `triage.py` · Package none · Section status lookup


