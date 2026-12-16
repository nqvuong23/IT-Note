# Zabbix Overview

**Zabbix:**
- an enterprise-grade open-source distributed **monitoring platform**
- It monitors parameters across networks and IT infrastructure (from servers and applications to databases, virtual machines, and services) and then sends alerts when problems occur
- **storing** the historical data for analysis and trend **visualization**.

**Zabbix architecture:**
- Zabbix servers
- Host, host group
- item: one metric (`system.cpu.load`). It has a key, a type, and an interval.
- Database storage
- Web interface
- Proxy
- Agent: zabbix agent, zabbix agent 2
- Trigger: an expression over item data that turns into a Problem.
- Action: what happens when a trigger fires (send email, run a script).
- template: a reusable bundle of items + triggers + graphs you link to a host.


**Zabbix configure workflow**: abbix configuration is a chain. Every problem you hit later is a break in one of these links:

```
Host group  →  Host  →  Interface (IP:10050)  →  Template  →  Items  →  Triggers  →  Actions  →  Media  →  You
```

**Two collection modes:**
- **Passive check** — server connects _to_ the agent on port **10050** and asks. Agent config needs `Server=`.
- **Active check** — agent connects _to_ the server on port **10051** and pushes. Agent config needs `ServerActive=` and a `Hostname=` that **exactly matches the host name in the frontend**.

Zabbix server installation:
- Require tool: nginx/apache (webserver), mysql/postgres (database), php-fpm.

---
# Zabbix End-to-End Setup Guide

**Target version:** Zabbix 7.0 LTS / 7.4 (menu: `Data collection`, `Monitoring`, `Alerts`) **Goal:** central Zabbix server monitoring metrics from target servers running Zabbix agent2.

## Lab topology

|Role|Hostname|IP (example)|
|---|---|---|
|Zabbix server + frontend + its own agent2|`zbx-srv`|10.0.0.10|
|Target 1|`web01`|10.0.0.21|
|Target 2|`db01`|10.0.0.22|

Replace these with your own values throughout.

---
## Step 0 — The mental model (read this first)

Zabbix configuration is a chain. Every problem you hit later is a break in one of these links:

```
Host group  ->  Host  ->  Interface (IP:10050)  ->  Template  ->  Items  ->  Triggers  ->  Actions  ->  Media  ->  You
```

- **Item** = one metric (`system.cpu.load`). It has a _key_, a _type_, and an _interval_.
- **Trigger** = an expression over item data that turns into a Problem.
- **Template** = a reusable bundle of items + triggers + graphs you link to a host.
- **Action** = what happens when a trigger fires (send email, run a script).

Two collection modes matter a lot:

- **Passive check** — server connects _to_ the agent on port **10050** and asks. Agent config needs `Server=`.
- **Active check** — agent connects _to_ the server on port **10051** and pushes. Agent config needs `ServerActive=` and a `Hostname=` that **exactly matches the host name in the frontend**.

Most "no data" problems are: wrong direction, firewall, or `Hostname` mismatch.

---
## Step 1 — Verify the server side is healthy

On `zbx-srv`:

```bash
systemctl status zabbix-server zabbix-agent2 --no-pager
systemctl status nginx php-fpm   # or httpd, depending on your install
ss -lntp | grep -E '10050|10051'
```

You want `10051` listening (server) and `10050` listening (its own agent2).

Check the server log for a clean start:

```bash
tail -n 50 /var/log/zabbix/zabbix_server.log
```

A healthy start shows `Starting Zabbix Server`, the version, and `server #N started` lines. If you see `cannot connect to database` or `database is not upgraded`, fix that before anything else.

Open the ports:

```bash
# RHEL / Rocky / Alma
sudo firewall-cmd --permanent --add-port=10051/tcp
sudo firewall-cmd --permanent --add-port={80,443}/tcp
sudo firewall-cmd --reload

# Ubuntu / Debian
sudo ufw allow 10051/tcp
sudo ufw allow 80/tcp
```

If SELinux is enforcing on RHEL-family and the frontend errors out:

```bash
sudo setsebool -P httpd_can_connect_zabbix on
sudo setsebool -P httpd_can_network_connect_db on   # if DB is remote
```

---
## Step 2 — First login and frontend basics

Browse to `http://10.0.0.10/zabbix` (or `/` if the vhost root is Zabbix).

Default credentials: **Admin / zabbix** — change this immediately.

1. `Users -> Users -> Admin` — set a real password.
2. Top-right profile icon — set your **timezone** (e.g. `Asia/Ho_Chi_Minh`) and language. Wrong timezone makes graphs and problem timestamps confusing.
3. `Reports -> System information` — confirm "Zabbix server is running: **Yes**". If it says No, the frontend can't reach 10051 (check `$ZBX_SERVER` in `/etc/zabbix/web/zabbix.conf.php` and SELinux).

---
## Step 3 — Configure agent2 on a target server

On `web01`, edit `/etc/zabbix/zabbix_agent2.conf`. The three lines that matter:

```ini
Server=10.0.0.10
ServerActive=10.0.0.10
Hostname=web01
```

Supporting settings worth knowing now:

```ini
ListenPort=10050
LogFile=/var/log/zabbix/zabbix_agent2.log
LogFileSize=10            # MB before rotation
DebugLevel=3              # raise to 4 only while troubleshooting
RefreshActiveChecks=5m    # how often agent asks server for its active item list
Include=/etc/zabbix/zabbix_agent2.d/*.conf
```

Key points:

- `Server=` is an **allow-list of who may query this agent**. If you later add a proxy, add its IP here comma-separated.
- `Hostname=` must match the "Host name" field in the frontend character for character, or active checks silently never start.
- Put customizations in `/etc/zabbix/zabbix_agent2.d/custom.conf` rather than the main file — package upgrades won't clobber them.

Restart and open the port:

```bash
sudo systemctl restart zabbix-agent2
sudo systemctl enable zabbix-agent2
sudo tail -n 30 /var/log/zabbix/zabbix_agent2.log

# allow only the server to reach the agent
sudo firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=10.0.0.10/32 port port=10050 protocol=tcp accept'
sudo firewall-cmd --reload
```

Repeat for `db01` with `Hostname=db01`.

---
## Step 4 — Prove connectivity before touching the UI

This is the step people skip, and then they debug the wrong layer. From `zbx-srv`:

```bash
sudo dnf install zabbix-get    # or: apt install zabbix-get

zabbix_get -s 10.0.0.21 -k agent.ping
zabbix_get -s 10.0.0.21 -k agent.hostname
zabbix_get -s 10.0.0.21 -k system.cpu.load[all,avg1]
zabbix_get -s 10.0.0.21 -k vfs.fs.size[/,pfree]
```

Expected: `1`, `web01`, a float, a float.

|Result|Cause|
|---|---|
|`connection refused`|agent not running, or port blocked|
|`check access restrictions`|`Server=` on the agent doesn't include 10.0.0.10|
|hangs|firewall dropping silently|

Only move on once `zabbix_get` works. Then you _know_ the transport is fine, so anything failing later is configuration.

---
## Step 5 — Create the host group and host in the frontend

**Host group** — `Data collection -> Host groups -> Create host group`. Name it `Linux servers`. Groups scope permissions, actions, and dashboards, so don't dump everything into one group.

**Host** — `Data collection -> Hosts -> Create host`:

|Field|Value|
|---|---|
|Host name|`web01` — must equal agent's `Hostname=`|
|Visible name|leave blank, or a friendly label|
|Templates|`Linux by Zabbix agent`|
|Host groups|`Linux servers`|
|Interfaces|Add -> Agent -> IP `10.0.0.21`, Connect to **IP**, port `10050`|
|Monitored by|Server|
|Enabled|yes|

Click **Add**.

Pick **IP** over **DNS** unless you have reliable internal DNS. Mixed setups where resolution fails produce confusing intermittent gaps.

---
## Step 6 — Confirm data is flowing

1. `Data collection -> Hosts` — the **ZBX** tag next to `web01` should turn **green** within a minute. Hover it for the error text if it's red.
2. `Monitoring -> Latest data` — filter Host groups = `Linux servers`. You should see dozens of items with recent timestamps: CPU utilization, memory, filesystem usage, network traffic, system uptime.
3. Click **Graph** on any numeric item to see it plotted.

Grey ZBX = no items collected yet, wait one interval. Red = read the hover message, it's usually the exact error.

---
## Step 7 — Understand passive vs active, then switch

The `Linux by Zabbix agent` template uses **passive** checks. The sibling template `Linux by Zabbix agent active` uses active checks.

Practice the switch on `web01`:

1. `Data collection -> Hosts -> web01 -> Templates` tab.
2. **Unlink and clear** `Linux by Zabbix agent`. (Plain "Unlink" leaves orphaned items behind; "Unlink and clear" removes them and their history.)
3. Link `Linux by Zabbix agent active`. Update.
4. Watch the agent log. `active check configuration update from [10.0.0.10:10051] started to fail` means the server doesn't recognize `Hostname` — fix the mismatch. Success is silent; check Latest data.

**When to use which:**

- Active scales much better — the server isn't opening thousands of outbound connections, and it works through NAT or when the target has no inbound port open.
- Passive gives you immediate on-demand polling and is easier to debug with `zabbix_get`.
- Mixing both on one host is fine and common.

For learning, do one host each way so you've felt the difference.

---
## Step 8 — Build your own item and trigger

Templates do everything for you, which is great operationally and bad pedagogically. Create one by hand.

**Item** — `Data collection -> Hosts -> web01 -> Items -> Create item`:

|Field|Value|
|---|---|
|Name|`SSH service state`|
|Type|`Zabbix agent`|
|Key|`net.tcp.service[ssh]`|
|Type of information|`Numeric (unsigned)`|
|Update interval|`1m`|
|History|`7d`|
|Trends|`365d`|

Add, then check `Monitoring -> Latest data` — you should get `1` (up).

Useful keys to experiment with (type into the Key field, or test with `zabbix_get`):

```
agent.ping                          # 1 if alive
system.cpu.util[,user]              # CPU % in user mode
system.cpu.load[all,avg5]           # 5-min load average
vm.memory.size[pavailable]          # % memory available
vfs.fs.size[/var,pfree]             # % free on /var
proc.num[nginx]                     # count of nginx processes
net.if.in[eth0,bytes]               # interface counter
system.uptime
log[/var/log/secure,"Failed password"]   # log monitoring (active check only)
```

**Trigger** — `Data collection -> Hosts -> web01 -> Triggers -> Create trigger`:

|Field|Value|
|---|---|
|Name|`SSH is down on {HOST.NAME}`|
|Severity|`High`|
|Expression|`last(/web01/net.tcp.service[ssh])=0`|

Use the **Expression constructor** ("Add" button next to the field) rather than typing — it teaches you the function syntax.

Test it for real:

```bash
# on web01 — only on a VM you can console into!
sudo systemctl stop sshd
```

Within ~1 minute, `Monitoring -> Problems` shows the High problem. Start sshd again and it resolves automatically.

**Trigger functions worth learning next** — this is where Zabbix gets powerful:

```
avg(/web01/system.cpu.util,5m)>90                 # sustained, not a spike
min(/web01/vfs.fs.size[/,pfree],10m)<10           # low disk for 10 min
nodata(/web01/agent.ping,5m)=1                    # agent stopped reporting
change(/web01/system.uptime)<0                    # host rebooted
```

Note `avg(...,5m)` over `last(...)` — the single biggest difference between a noisy monitoring system and a useful one.

---
## Step 9 — Make it alert you

A trigger nobody sees is useless. Three pieces:

### 9a. Media type

`Alerts -> Media types -> Email`. Fill SMTP host, port, from address, auth. For Gmail: `smtp.gmail.com`, port 465, SSL, app password. Click **Test** and send yourself one. **Enable** the media type — it's disabled by default.

### 9b. User media

`Users -> Users -> Admin -> Media` tab -> Add -> Type `Email`, your address, severities `Warning` and above, period `1-7,00:00-24:00`.

Also check `Users -> Users -> Admin -> Permissions`: a user receives alerts only for hosts in groups they have at least read access to. Super admins see everything, so this bites you when you create a normal user later.

### 9c. Trigger action

`Alerts -> Actions -> Trigger actions -> Create action`:

- _Action_ tab: Name `Notify on problems`. Condition: `Trigger severity >= Warning`.
- _Operations_ tab:
    - **Operations**: Send message to users `Admin` via `Email`.
    - **Recovery operations**: Notify all involved — so you get the "Resolved" mail too.
- Enabled.

Stop sshd again and watch the mail land. `Reports -> Action log` shows every delivery attempt and the SMTP error if it failed.

---
## Step 10 — Visualize

- **Dashboard**: `Dashboards -> Create dashboard`. Start with _Problems_, _Graph_ (classic, pointed at `web01: CPU utilization`), _Host availability_, and _Top hosts_. Dashboards support multiple pages and auto-rotation — handy for a wall display.
- **Graphs**: `Data collection -> Hosts -> web01 -> Graphs` to combine several items on one chart (e.g. all filesystem free-space items together).
- **Maps**: `Monitoring -> Maps` — draw your topology with host icons that change color on problems. Worth doing once.

---
## Step 11 — Scale it: don't click 50 hosts by hand

Once two hosts work manually, learn the automation. This is the actual skill.

### Autoregistration

New agents announce themselves and get configured automatically.

1. On the agent, add to `/etc/zabbix/zabbix_agent2.d/custom.conf`:
    
    ```ini
    HostMetadataItem=system.uname
    ```
    
    (or `HostMetadata=linux-prod` for a static tag you control)
2. In the frontend: `Alerts -> Actions -> Autoregistration actions -> Create action`.
    - Condition: `Host metadata contains Linux`
    - Operations: `Add host`, `Add to host group: Linux servers`, `Link to template: Linux by Zabbix agent active`
3. Restart the agent on a fresh machine — it appears in Hosts fully configured within a couple of minutes.

### Low-level discovery (LLD)

Already working for you invisibly: the Linux template auto-creates filesystem and network-interface items per device. Read `Data collection -> Templates -> Linux by Zabbix agent -> Discovery rules -> Mounted filesystem discovery` and its **Item prototypes**. Understanding `{#FSNAME}` macros here is what lets you monitor anything dynamic.

### Macros

Look at the template's Macros tab, then override one at host level: `Data collection -> Hosts -> web01 -> Macros -> Inherited and host macros`. Change `{$VFS.FS.PUSED.MAX.CRIT}` to `85` for a host with a small disk. This is how you tune thresholds without cloning templates.

---
## Step 12 — Encrypt agent traffic (PSK)

By default agent traffic is plaintext. Secure one host for practice:

```bash
# on web01
sudo openssl rand -hex 32 | sudo tee /etc/zabbix/zabbix_agent2.psk
sudo chown zabbix:zabbix /etc/zabbix/zabbix_agent2.psk
sudo chmod 600 /etc/zabbix/zabbix_agent2.psk
```

Add to the agent config:

```ini
TLSConnect=psk
TLSAccept=psk
TLSPSKIdentity=PSK-web01
TLSPSKFile=/etc/zabbix/zabbix_agent2.psk
```

Restart the agent. In the frontend: `Hosts -> web01 -> Encryption` tab -> Connections to host `PSK`; Connections from host `PSK`; PSK identity `PSK-web01`; PSK = paste the hex string. Update.

Data keeps flowing, now encrypted. Use a **different PSK per host** — a shared one defeats the purpose.

---
## Troubleshooting: work the chain top-down

|Symptom|Check, in this order|
|---|---|
|ZBX icon red|Hover for the message. Then `zabbix_get` from the server. Then agent `Server=` line. Then firewall.|
|ZBX green, no data in Latest data|Items disabled? Update interval very long? Host disabled?|
|Active checks never arrive|`Hostname=` != frontend host name. Check agent log for "configuration update ... failed". Port 10051 reachable from target.|
|Trigger never fires|Test the expression in the constructor; check item's _Type of information_ matches the data (text item + numeric comparison = silently broken).|
|Problem appears, no email|`Reports -> Action log` shows the exact failure. Then: media type enabled? user media severity range? user has permission on that host group? action enabled and condition matching?|
|Frontend: "Zabbix server is not running"|`$ZBX_SERVER` in `/etc/zabbix/web/zabbix.conf.php`; SELinux booleans; server actually listening on 10051.|

Logs you'll live in:

```bash
tail -f /var/log/zabbix/zabbix_server.log       # server
tail -f /var/log/zabbix/zabbix_agent2.log       # agent

# raise detail temporarily, then put it back:
zabbix_server -R log_level_increase
zabbix_agent2 -R log_level_increase
```

Also watch `Reports -> System information` and `Monitoring -> Latest data` on the `Zabbix server` host itself — it self-monitors queue size, cache usage, and unsupported items. A growing "Zabbix queue" means the server can't keep up with polling: add pollers, or move to active checks.

---

## Practice sequence

Do these in order, on throwaway VMs:

1. Add `db01` passively, `web01` actively. Diff the behavior when you block port 10050 on each.
2. Write a trigger that fires only when CPU is above 80% for 5 continuous minutes, and prove it with `stress-ng --cpu 4`.
3. Fill a disk to 92% with `fallocate` and watch the templated disk trigger fire; then raise `{$VFS.FS.PUSED.MAX.WARN}` on that host and watch it resolve.
4. Create a user `viewer` in a group with read-only access to `Linux servers` only. Log in as them, confirm they can't see or edit anything else.
5. Build a `UserParameter` custom metric: add `UserParameter=mysql.conn,mysql -e "show status like 'Threads_connected'" | awk 'NR==2{print $2}'` to the agent, restart, run `zabbix_get -k mysql.conn`, then make an item for it.
6. Set up autoregistration and spin up a third VM — it should configure itself with zero clicks.
7. Export a host to YAML (`Data collection -> Hosts -> select -> Export`), read it, change something, re-import. This is how real teams version-control Zabbix config.

---

## Reference

- Version matrix and downloads: https://www.zabbix.com/download_sources
- Agent item keys: https://www.zabbix.com/documentation/current/en/manual/config/items/itemtypes/zabbix_agent
- Trigger functions: https://www.zabbix.com/documentation/current/en/manual/config/triggers/expression