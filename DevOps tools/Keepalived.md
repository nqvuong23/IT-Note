### Concept

**VIP**: 
- không gắn chặt vào 1 NIC của server cụ thể, nó có thể di chuyển linh hoạt giữa nhiều máy chủ trong cùng một mạng LAN.
- Client sẽ trỏ tới IP này thay vì IP thực sự của server.
- Tại 1 thời điểm, chỉ có 1 máy chủ duy nhất (Active/Master Node) được phép bind IP ảo này vào card mạng.
- Nếu máy chủ Master gặp sự cố, VIP sẽ lập tức được thu hồi và gán sang cho máy chủ dự phòng (Backup/Passive).

**VRRP** (Virtual Router Redundancy Protocol):
- là giao thức mạng tiêu chuẩn hoạt động ở Layer 3
- được thiết kế để tự động chỉ định ai (các router/node trong mạng LAN) có quyền kiểm soát một hoặc nhiều Virtual Router (hoặc VIP).
- The two instances don't need **a separate central controller** to decide which node should own the VIP. They use VRRP election and state-transition rules to coordinate their roles.
- VRRP allows multiple systems to participate in providing a virtual IP address, with one system acting as the active owner at a time.
- **VRID (Virtual Router Identifier):** Mã định danh nhóm các router cùng quản lý một VIP (giá trị từ 1 đến 255). Các node cùng chia sẻ một VIP bắt buộc phải có cùng VRID.
- **VRRP instance:** A redundancy group defined by a VRID, interface, priority, and related settings.
- **Master Node**: Máy chủ đang giữ VIP và xử lý toàn bộ lưu lượng (traffic) gửi đến VIP. Node có độ ưu tiên cao nhất, chịu trách nhiệm giữ VIP và định kỳ gửi gói tin thông báo trạng thái.
- **Backup Node**: Máy chủ dự phòng, liên tục lắng nghe tín hiệu từ MASTER, sẵn sàng tiếp quản VIP nếu Master ngừng hoạt động.
- **Priority:** Thang điểm từ 1 đến 254 để xác định quyền ưu tiên trở thành Master (Node có priority cao nhất sẽ làm Master).
- **Virtual MAC Address:** Khi Master nắm giữ VIP, nó dùng một địa chỉ MAC ảo có dạng `00:00:5E:00:01:{VRID}` (đối với IPv4).

**Cơ chế hoạt động của giao thức VRRP:**
- **Advertisement Heartbeat:** Node Master định kỳ (mặc định 1 giây/lần) gửi gói tin Multicast VRRP (địa chỉ Multicast `224.0.0.18`, IP protocol `112`) tới mạng nội bộ để báo rằng nó vẫn sống.
- **Failover (Chuyển đổi dự phòng):** Nếu các node Backup không nhận được gói tin VRRP Advertisement sau khoảng thời gian `Master_Down_Interval` (thường bằng $3 \times \text{Advertisement Interval} + \text{Skew time}$), node Backup có Priority cao nhất sẽ tự động thăng cấp lên Master.
- **Gratuitous ARP (GARP):** Khi node mới lên làm Master, nó phát tán ngay một gói tin **GARP** ra toàn bộ switch/mạng LAN. Switch sẽ cập nhật bảng MAC table, và các client sẽ cập nhật bảng ARP cache để các packet gửi đến VIP lập tức chuyển hướng sang node Master mới.
- **Preemption:** Nếu node Master cũ hồi phục, tùy thuộc vào cấu hình **Preemption**:
    - **_Preempt mode (mặc định):_** Nếu priority của nó cao hơn, nó sẽ lập tức giành lại VIP. This behavior is called **failback**.
    - **_No-preempt mode:_** Node Backup vừa thăng cấp vẫn tiếp tục giữ VIP để tránh gián đoạn mạng không cần thiết (tránh hiện tượng flap).

```ad-note
Notice that the permanent IP addresses never change.

Keepalived doesn't change `lb02`'s permanent address to `lb01`'s address. It adds the shared VIP to `lb02` while removing it from `lb01`.
```

**Before failover:**

```
lb01: 192.168.10.11 + 192.168.10.100 (VIP)
lb02: 192.168.10.12
```

**After failover:**

```
lb01: 192.168.10.11
lb02: 192.168.10.12 + 192.168.10.100 (VIP)
```

```ad-warning
### What if HAProxy fails, but the VM is still running?
Consider a different failure:
- `lb01` is running.
- The Linux OS is healthy.
- Keepalived is running.
- HAProxy has crashed.

**What happens?** ==> Without additional configuration, Keepalived may continue to consider `lb01` the MASTER.

**Why**? Because **VRRP primarily coordinates the availability of the virtual router, not the health of every application running on that router**.

### The solution: Track service health
Keepalived can be configured to monitor conditions that affect the ability of a node to provide the service:
- Whether the HAProxy process is healthy.
- Whether HAProxy is listening on the required port.
- Whether a local health check can confirm that the intended service is functioning.

==> If the tracked condition fails, Keepalived can reduce the node's effective VRRP priority or take another configured action.
```

```ad-danger
### The dangerous scenario: Both nodes become MASTER
Consider this situation:
- `lb01` is MASTER.
- `lb02` is BACKUP.
- A network problem prevents the two nodes from exchanging VRRP advertisements.
- Both machines are still running.

**What happens?**
- `lb02` may stop receiving advertisements from `lb01` and conclude that the MASTER is unavailable. It may promote itself and acquire the VIP.
- Meanwhile, `lb01` may still believe it is MASTER because it has not received any indication that another node has taken over.
--> Now both nodes may attempt to own the same VIP. This situation is commonly called **split brain**.

**Visualizing the problem:**

                  CLIENTS
                     |
                     v
                  VIP .100
                     |
              Network behavior
                 uncertain
                     |
           +---------+---------+
           |                   |
           v                   v
      +----------+         +----------+
      |   lb01   |         |   lb02   |
      | MASTER   |         | MASTER   |
      | VIP .100 |         | VIP .100 |
      +----------+         +----------+
           |                   |
           +---------X---------+
              VRRP blocked
              
**Why is split brain dangerous?**
- The network's ARP mappings may change unpredictably. Some clients may reach `lb01`, while others reach `lb02`.
- For **stateless HTTP requests**, this can produce confusing behavior. For **stateful** applications or systems that perform writes, the consequences can be more serious.

==> Keepalived alone does not provide a general-purpose distributed consensus system or a guarantee that only one machine can act as MASTER under every network partition.
==> For production systems, the network design and failure-detection strategy must account for split-brain risks.

### How should you approach this?
For your two-VM lab:
1. Put both VMs on a network that supports VRRP communication.
2. Verify that VRRP advertisements reach both nodes.
3. Monitor the MASTER/BACKUP state and VIP ownership.
4. Test failures deliberately.
5. Investigate network partitions separately from complete VM failures.
```

**Keepalived**: 
- Là một open source tool đóng vai trò daemon chạy trên Linux, sử dụng giao thức **VRRP** và cung cấp thêm cơ chế **Health Checking**
- Trong khi VRRP chuẩn chỉ quan tâm đến việc _máy chủ/card mạng có bật hay không_, Keepalived kết hợp thêm các script giám sát để theo dõi trạng thái của các tiến trình cụ thể
- Keepalived implements VRRP and manages the VIP on the Linux network interface.
- **VRRP Stack:** Xử lý toàn bộ logic của giao thức VRRP (gửi/nhận multicast, bầu chọn Master/Backup, thêm/xóa VIP trên interface bằng `ip route`/`ip addr`).
- **Health Checkers:** Kiểm tra các server/tiến trình thông qua các phương thức: TCP connect, HTTP/HTTPS GET request, hoặc chạy một bash script tùy biến (`vrrp_script`).

**There are many different types of failure detection:**

| Failure                                      | Detection mechanism                                                    |
| -------------------------------------------- | ---------------------------------------------------------------------- |
| Load balancer VM crashes                     | Missing VRRP advertisements and master-down timeout                    |
| Keepalived process stops                     | Missing VRRP advertisements and master-down timeout                    |
| HAProxy process crashes                      | Service tracking, if configured                                        |
| HAProxy remains running but becomes unusable | Appropriate application-level health checks, if configured             |
| Network interface or path fails              | Interface tracking or suitable health checks, depending on the failure |

--> This is why a production-ready high-availability setup requires more than simply installing Keepalived on two machines.

---
### A simple architecture

```
                         CLIENT
                            |
                            | HTTP / HTTPS
                            v
                  +--------------------+
                  |        VIP         |
                  |  192.168.10.100    |
                  +--------------------+
                            |
                  Currently owned by
                            |
               +------------+------------+
               |                         |
               v                         v
     +-------------------+     +-------------------+
     |       lb01        |     |       lb02        |
     |                   |     |                   |
     | 192.168.10.11     |     | 192.168.10.12     |
     |                   |     |                   |
     | Keepalived        |<--->| Keepalived        |
     | HAProxy           | VRRP| HAProxy           |
     |                   |     |                   |
     |     MASTER        |     |      BACKUP       |
     +-------------------+     +-------------------+
               |                         |
               +------------+------------+
                            |
                     Backend network
                            |
                   +--------+--------+
                   |                 |
                   v                 v
             +-----------+     +-----------+
             |   web01   |     |   web02   |
             +-----------+     +-----------+
```

---
### Working directory

|Path|Purpose|
|---|---|
|`/etc/keepalived/keepalived.conf`|Main Keepalived configuration|
|`/etc/keepalived/scripts/`|Suggested location for custom health-check scripts|
|`/usr/sbin/keepalived`|Common location of the Keepalived executable on Ubuntu|
|`/usr/bin/systemctl`|System service management command|
|`/var/log/syslog`|Common system log location on Ubuntu; service messages may appear here depending on logging configuration|
|`journalctl`|Reads systemd journal logs, including Keepalived service logs|

---
### Complete Keepalived configuration template

- Template đủ dùng

```
global_defs {
    router_id LB01
}

vrrp_instance VI_1 {
    state MASTER

    interface ens33
    virtual_router_id 51
    priority 150
    advert_int 1
    
    authentication {
        auth_type PASS
        auth_pass <vrrp-pass>
    }

    virtual_ipaddress {
        192.168.10.100/24
    }
    
    track_script {
        chk_haproxy
    }
}

	vrrp_script chk_haproxy {
	    script "/usr/local/bin/chk_haproxy.sh"
	    interval 2
	    timeout 1
	    fall 2
	    rise 2
	    weight -20
}
```

- Template đầy đủ

```
====================================================================
# 1. GLOBAL DEFINITIONS
====================================================================
global_defs {
    # --- Email notifications (optional; needs a reachable SMTP relay) -----
    notification_email {
        admin@example.com                     # CHANGE ME (one address per line)
        noc@example.com
    }
    notification_email_from keepalived@lb1.example.com   # CHANGE ME
    smtp_server 127.0.0.1                     # SMTP relay IP or hostname
    smtp_connect_timeout 30                   # seconds

    # --- Identity -----------------------------------------------------------
    router_id LB1                             # unique per node  [BACKUP: LB2]

    # --- VRRP behaviour -----------------------------------------------------
    vrrp_skip_check_adv_addr                  # skip address checks if adverts come from same router (less CPU)
    # vrrp_strict                             # strict RFC compliance. WARNING: adds iptables DROP rules
                                              # on the VIP (VIP stops answering ping/TCP), disallows
                                              # unicast & auth. Leave commented unless you know you need it.
    vrrp_garp_interval 0                      # delay (s) between gratuitous ARPs per interface
    vrrp_gna_interval 0                       # delay (s) between unsolicited NA (IPv6)
    vrrp_garp_master_delay 5                  # send 2nd GARP burst N seconds after becoming MASTER
    vrrp_garp_master_repeat 5                 # number of GARPs per burst
    # vrrp_version 2                          # 2 (default, IPv4 + auth) or 3 (IPv4/IPv6, no auth)
    # vrrp_iptables                           # name of iptables chain for vrrp_strict (default INPUT)
    # vrrp_mcast_group4 224.0.0.18            # multicast group (default 224.0.0.18)

    # --- Script security ----------------------------------------------------
    script_user root                          # user to run scripts as (better: a dedicated user)
    enable_script_security                    # refuse scripts writable by non-root users

    # --- Performance / scheduling (keepalived >= 2.x) -----------------------
    # max_auto_priority 50                    # run with realtime priority (reduces false failovers on busy hosts)
    # vrrp_no_swap                            # lock memory, prevent swapping
    # checker_no_swap

    # --- Misc ---------------------------------------------------------------
    # lvs_id LVS_LB1                          # legacy name for router_id in LVS context
    # dynamic_interfaces                      # allow interfaces that don't exist at startup
    # vrrp_notify_fifo /run/keepalived_vrrp.fifo
}

====================================================================
# 2. VRRP SCRIPTS
====================================================================
vrrp_script chk_haproxy {
    script "/etc/keepalived/check_service.sh haproxy"   # or: "/usr/bin/curl -fsS -m 2 -o /dev/null http://127.0.0.1/health"
    interval 2          # run every 2 s
    timeout 3           # script considered failed if it runs longer than 3 s
    weight -60          # reduce priority by 60 on failure
    fall 3              # 3 consecutive failures => FAIL
    rise 2              # 2 consecutive successes => OK
    user root           # user (and optional group) to run as
    # init_fail         # assume failed at startup until first success
}

====================================================================
# 3. PROCESS TRACKING 
====================================================================
vrrp_track_process track_haproxy {
    process haproxy         # process name as in /proc/<pid>/comm
    # param_match initial   # match on command-line parameters as well
    quorum 1                # minimum number of running processes
    # quorum_max 4          # maximum allowed
    weight -60
    delay 2                 # seconds to wait before acting on a change
    # fork_delay 1
    # terminate_delay 1
}

====================================================================
# 4. VRRP INSTANCE
====================================================================
vrrp_instance VI_1 {
    # --- Role & priority ----------------------------------------------------
    state MASTER                    # initial state  [BACKUP: state BACKUP]
    priority 150                    # 1-254, highest wins  [BACKUP: priority 100]
    # nopreempt                     # don't take VIP back when recovering (only valid with state BACKUP
                                    # on ALL nodes). Prevents flapping.
    # preempt_delay 300             # wait N seconds after startup before preempting

    # --- Network ------------------------------------------------------------
    interface eth0                  # CHANGE ME: interface that sends VRRP adverts
    virtual_router_id 51            # 1-255, MUST be identical on all nodes of this instance and
                                    # unique per L2 segment (other clusters on same VLAN must differ)
    advert_int 1                    # advertisement interval (seconds)

    # --- Unicast mode (use in clouds / networks that block multicast) -------
    # Remove this block to use multicast (default).
    unicast_src_ip 10.0.0.11        # this node's IP  [BACKUP: 10.0.0.12]
    unicast_peer {
        10.0.0.12                   # other node(s)   [BACKUP: 10.0.0.11]
        # 10.0.0.13
    }
    # mcast_src_ip 10.0.0.11        # multicast source IP (if not using unicast)

    # --- Authentication (VRRPv2 only; max 8 chars; must match on all nodes) -
    authentication {
        auth_type PASS              # PASS or AH
        auth_pass S3cr3tPw          # CHANGE ME (only first 8 characters are used)
    }

    # --- Virtual IPs --------------------------------------------------------
    # Syntax: <IP>/<prefix> [brd <IP>] [dev <iface>] [scope <scope>] [label <label>]
    virtual_ipaddress {
        10.0.0.100/24 dev eth0 label eth0:vip1     # CHANGE ME
        # 10.0.0.101/24 dev eth0 label eth0:vip2
        # 2001:db8::100/64 dev eth0                # IPv6 needs a separate instance with vrrp_version 3
    }

    # VIPs added on failover but NOT included in VRRP adverts
    # (use when you have more than ~20 VIPs)
    # virtual_ipaddress_excluded {
    #     10.0.1.100/24 dev eth1
    # }

    # Routes / policy rules installed only while MASTER
    # virtual_routes {
    #     0.0.0.0/0 via 10.0.0.1 dev eth0
    #     192.168.50.0/24 via 10.0.0.254 dev eth0 metric 100
    # }
    # virtual_rules {
    #     from 10.0.0.100 table 100
    # }

    # --- What to track ------------------------------------------------------
    track_interface {
        eth0 weight -60             # link down => priority -60 (omit weight => FAULT state)
        # eth1
    }

    track_script {
        chk_haproxy
        chk_maintenance
        # chk_nginx_http
    }

    # track_process {
    #     track_haproxy
    # }

    # track_file { ... }            # track a numeric value in a file (see vrrp_track_file)

    # --- Gratuitous ARP tuning ---------------------------------------------
    garp_master_delay 5             # delay for 2nd GARP burst after becoming MASTER
    garp_master_refresh 60          # resend GARP every N seconds while MASTER (helps stale switches)
    garp_master_refresh_repeat 2

    # --- Notifications ------------------------------------------------------
    # Called with state transitions. Script receives: $1=INSTANCE|GROUP $2=name $3=state $4=priority
    notify_master "/etc/keepalived/notify.sh MASTER"
    notify_backup "/etc/keepalived/notify.sh BACKUP"
    notify_fault  "/etc/keepalived/notify.sh FAULT"
    notify_stop   "/etc/keepalived/notify.sh STOP"
    # notify "/etc/keepalived/notify_all.sh"     # single script for every transition
    smtp_alert                      # send email on state change (uses global_defs settings)

    # --- Misc ---------------------------------------------------------------
    # dont_track_primary            # ignore errors on the main interface
    # use_vmac vrrp.51              # use a virtual MAC (RFC style) on a macvlan interface
    # vmac_xmit_base
    # accept                        # accept packets to VIP when not address owner (needed with vrrp_strict)
}

====================================================================
# 5. SYNC GROUP (optional)
====================================================================
# vrrp_sync_group VG_1 {
#     group {
#         VI_EXTERNAL
#         VI_INTERNAL
#     }
#     notify_master "/etc/keepalived/notify.sh MASTER"
#     notify_backup "/etc/keepalived/notify.sh BACKUP"
#     notify_fault  "/etc/keepalived/notify.sh FAULT"
#     smtp_alert
#     # track_script { chk_haproxy }    # group-level tracking
# }

====================================================================
# 6. VIRTUAL SERVER GROUP (optional, LVS)
====================================================================
# virtual_server_group VSG_WEB {
#     10.0.0.100 80
#     10.0.0.100 8080
#     # 10.0.0.110-120 80              # IP range
#     # fwmark 1                       # firewall mark
# }

====================================================================
# 7. VIRTUAL SERVERS (LVS / IPVS load balancing)
====================================================================

# --- HTTP service with HTTP_GET health check -------------------------------
virtual_server 10.0.0.100 80 {
    delay_loop 6                    # health-check interval (seconds)
    lb_algo wrr                     # weighted round robin
    lb_kind DR                      # direct routing
    protocol TCP
    persistence_timeout 0           # seconds of client stickiness (0 = none, e.g. 300 for sessions)
    # persistence_granularity 255.255.255.0
    # ha_suspend                    # suspend checks when VIP not on this node
    # alpha                         # assume all real servers down at startup until checked
    # omega                         # run quorum_down when the service is removed
    # quorum 1                      # min total weight of live servers
    # quorum_up   "/etc/keepalived/notify.sh QUORUM_UP"
    # quorum_down "/etc/keepalived/notify.sh QUORUM_DOWN"

    sorry_server 10.0.0.50 80       # used when ALL real servers are down
    # sorry_server_inhibit

    real_server 10.0.0.21 80 {
        weight 3
        inhibit_on_failure          # set weight 0 on failure instead of removing (keeps existing conns)
        notify_up   "/etc/keepalived/notify.sh RS_UP 10.0.0.21"
        notify_down "/etc/keepalived/notify.sh RS_DOWN 10.0.0.21"

        HTTP_GET {
            url {
                path /health
                status_code 200
                # digest 9b3a0c85a887a256d6939da88aabd8cd   # md5 of body: genhash -s 10.0.0.21 -p 80 -u /health
            }
            # url {                 # multiple URLs: all must pass
            #     path /api/ping
            #     status_code 200
            # }
            connect_port 80
            # bindto 10.0.0.11      # source IP for checks
            # virtualhost www.example.com   # Host: header
            connect_timeout 3
            retry 3                 # (older versions: nb_get_retry)
            delay_before_retry 2
        }
    }

    real_server 10.0.0.22 80 {
        weight 3
        inhibit_on_failure
        HTTP_GET {
            url {
                path /health
                status_code 200
            }
            connect_timeout 3
            retry 3
            delay_before_retry 2
        }
    }
}

# --- HTTPS service with SSL_GET health check -------------------------------
virtual_server 10.0.0.100 443 {
    delay_loop 6
    lb_algo sh                      # source hashing (natural stickiness for TLS)
    lb_kind DR
    protocol TCP
    persistence_timeout 300

    real_server 10.0.0.21 443 {
        weight 1
        SSL_GET {
            url {
                path /health
                status_code 200
            }
            connect_timeout 3
            retry 3
            delay_before_retry 2
        }
    }

    real_server 10.0.0.22 443 {
        weight 1
        SSL_GET {
            url {
                path /health
                status_code 200
            }
            connect_timeout 3
            retry 3
            delay_before_retry 2
        }
    }
}

# --- Generic TCP service (e.g. MySQL) with TCP_CHECK + MISC_CHECK ----------
virtual_server 10.0.0.100 3306 {
    delay_loop 5
    lb_algo lc                      # least connections
    lb_kind NAT
    protocol TCP
    persistence_timeout 0

    real_server 10.0.0.31 3306 {
        weight 1
        TCP_CHECK {
            connect_port 3306
            connect_timeout 3
            retry 3
            delay_before_retry 2
        }
    }

    real_server 10.0.0.32 3306 {
        weight 1
        # Custom script check: exit 0 = up, 1 = down,
        # with misc_dynamic exit 2-255 sets weight to (exit code - 2)
        MISC_CHECK {
            misc_path "/etc/keepalived/check_mysql.sh 10.0.0.32"
            misc_timeout 5
            # misc_dynamic
            user root
        }
    }
}

# --- UDP service (e.g. DNS) -------------------------------------------------
# virtual_server 10.0.0.100 53 {
#     delay_loop 10
#     lb_algo rr
#     lb_kind DR
#     protocol UDP
#
#     real_server 10.0.0.41 53 {
#         weight 1
#         DNS_CHECK {
#             type A
#             name example.com
#             connect_timeout 3
#             retry 2
#         }
#     }
# }

# --- Using a virtual_server_group -----------------------------------------
# virtual_server group VSG_WEB {
#     delay_loop 6
#     lb_algo rr
#     lb_kind DR
#     protocol TCP
#     real_server 10.0.0.21 80 { weight 1  TCP_CHECK { connect_timeout 3 } }
# }
```

**Configuration block structure:** Keepalived's configuration file is organized into blocks. Each block controls a particular part of its behavior.

| Block                  | Purpose                                                                                           |
| ---------------------- | ------------------------------------------------------------------------------------------------- |
| `global_defs`          | Global settings, such as router identification and script-security options                        |
| `vrrp_instance`        | Defines VRRP instance(s) holding the VIP(s), including its interface, priority, state, and VIP    |
| `vrrp_script`          | Defines a health-check script that can be tracked by a VRRP instance                              |
| `virtual_server`       | Configures Keepalived's separate LVS/IPVS-based load-balancing functionality + real server checks |
| `virtual_server_group` | group VIPs for LVS (optional)                                                                     |
| `vrrp_sync_group`      | fail over several instances together (optional)                                                   |
| `vrrp_track_process`   | track a process directly (keepalived >= 2.0.11)                                                   |

-> we'll mainly use `global_defs`, `vrrp_instance`, and optionally `vrrp_script`.

**The most important directives:**

| Directive           | Meaning                                                                                              | Example             |
| ------------------- | ---------------------------------------------------------------------------------------------------- | ------------------- |
| `state`             | Initial preferred state of the instance                                                              | `MASTER`, `BACKUP`  |
| `interface`         | Network interface associated with the VRRP instance and VIP                                          | `ens33`             |
| `virtual_router_id` | Identifies the VRRP group (VRID)                                                                     | `51`                |
| `priority`          | Preference for becoming MASTER                                                                       | `150`               |
| `advert_int`        | Interval between VRRP advertisements, in seconds                                                     | `1`                 |
| `authentication`    | Legacy VRRP authentication settings                                                                  | `PASS`              |
| `virtual_ipaddress` | Defines the VIP addresses managed by the instance                                                    | `192.168.10.100/24` |
| `unicast_peer`      | Defines peers for unicast VRRP advertisements when using unicast mode                                | `192.168.10.12`     |
| `track_script`      | Associates a health-check script with the VRRP instance                                              | `chk_haproxy`       |
| `nopreempt`         | Prevents a higher-priority BACKUP from preempting an existing MASTER under the applicable conditions | `nopreempt`         |

---
### Useful Command

```shell
# ## Validate the configuration
sudo keepalived --config-test -f /etc/keepalived/keepalived.conf

# Enable and restart Keepalived
sudo systemctl enable keepalived
sudo systemctl restart keepalived

# Chech the service
sudo systemctl status keepalived
```