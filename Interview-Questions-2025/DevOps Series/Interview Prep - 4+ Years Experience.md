DevOps / SRE Interview Prep - 4+ Years Experience

A 50-day revised allocation with detailed notes, commands, interview questions and real-world scenarios. At 4+ years, interviewers expect depth + production stories, not definitions. For every topic, prepare one real incident or project you can narrate using STAR (Situation, Task, Action, Result).

Study Plan

#AreaDaysOutcome1Linux and Bash4Production troubleshooting and safe automation2Networking and DNS4Cloud, Kubernetes, load balancer, TLS and hybrid connectivity3Git, GitHub Actions and GitLab CI3Secure CI pipelines and branching strategies4AWS, Azure and GCP7AWS depth plus multi-cloud service mapping5Docker and container security3Optimized, signed, non-root images6Kubernetes9Production cluster operation and troubleshooting7Helm2Packaging, upgrades and rollback8GitOps with Argo CD2Controlled declarative delivery9Terraform and configuration tools5Safe infrastructure lifecycle management10Observability and SRE4Metrics, logs, traces, SLOs and incident response11DevSecOps security3Software supply-chain and runtime security12System design and disaster recovery2Highly available, recoverable platforms13Capstone and mock incidents2End-to-end validation 

Daily routine: 2h theory, 2h hands-on lab, 1h interview questions out loud, 30 min revision of yesterday.

Table of Contents

Linux and Bash

Networking and DNS

Git, GitHub Actions and GitLab CI

AWS, Azure and GCP

Docker and Container Security

Kubernetes

Helm

GitOps with Argo CD

Terraform and Configuration Tools

Observability and SRE

DevSecOps Security

System Design and Disaster Recovery

Capstone and Mock Incidents

Behavioral and Resume Tips

1. Linux and Bash

Outcome: Production troubleshooting and safe automation (4 days)

1.1 Core Concepts

Boot process

BIOS/UEFI -> bootloader (GRUB) -> kernel + initramfs -> systemd (PID 1) -> targets/services. If a server does not boot: use rescue mode, check /etc/fstab errors, journalctl -b -1 for previous boot logs.

Processes

States: R running, S sleeping, D uninterruptible (usually I/O wait, cannot be killed), Z zombie (finished but parent has not reaped), T stopped.

Zombie fix: you cannot kill a zombie; fix or restart the parent.

Signals: SIGTERM(15) graceful, SIGKILL(9) forced, SIGHUP(1) reload config, SIGINT(2) Ctrl+C.

Load average: average number of runnable + uninterruptible tasks over 1/5/15 min. Compare against CPU core count (nproc). High load with low CPU = I/O wait.

Memory

free -h: focus on available, not free. Linux uses spare RAM as page cache.

Swap usage and si/so columns in vmstat show memory pressure.

OOM killer picks a process by oom_score. Check dmesg -T | grep -i oom. In containers, cgroup limit hit gives OOMKilled (exit code 137).

Filesystem and storage

Inodes: a disk can be "full" with free space if inodes are exhausted (df -i).

Deleted file still holding space: process has it open. Find with lsof +L1, restart the process.

LVM: PV -> VG -> LV. Extend: lvextend -r -L +10G /dev/vg/lv (-r resizes the filesystem).

Hard link vs soft link: hard link shares the inode (same filesystem only); soft link is a pointer to a path.

Permissions: chmod 755, chown, special bits: SUID (4), SGID (2), sticky (1). umask default 022.

systemd

systemctl status nginx systemctl enable --now nginx systemctl daemon-reload # after editing unit files journalctl -u nginx -f --since "10 min ago" systemctl list-units --failed systemd-analyze blame # slow boot analysis 

Unit file essentials: [Unit] After= Requires=, [Service] ExecStart= Restart=on-failure User= LimitNOFILE=, [Install] WantedBy=multi-user.target.

cgroups and namespaces

Foundation of containers. Namespaces isolate (pid, net, mnt, uts, ipc, user). cgroups limit resources (cpu, memory, io).

1.2 Must-Know Commands

# CPU / load top -c ; htop ; uptime ; mpstat -P ALL 1 ; pidstat 1 # Memory free -h ; vmstat 1 ; smem -tk ; cat /proc/meminfo # Disk df -hT ; df -i ; du -xh / --max-depth=1 | sort -h ; iostat -xz 1 ; iotop lsblk ; blkid ; mount | column -t # Network ss -tulpn ; ss -s ; ip a ; ip r ; ip neigh ; tcpdump -i eth0 port 443 -nn # Process and files ps aux --sort=-%mem | head ; lsof -i :8080 ; lsof -p <pid> ; strace -p <pid> -f -tt # Logs journalctl -xe ; tail -f /var/log/syslog ; dmesg -T | tail # Text processing grep -rnE "ERROR|WARN" /var/log/app/ ; awk '{print $1}' access.log | sort | uniq -c | sort -nr | head sed -i 's/old/new/g' file ; cut -d: -f1 /etc/passwd ; xargs ; find / -type f -size +500M -mtime -7 # Performance deep dive perf top ; sar -u 1 5 ; sar -n DEV 1 ; ltrace ; bpftrace (advanced) 

1.3 Bash Scripting (Safe Automation)

#!/usr/bin/env bash set -euo pipefail # exit on error, undefined vars, pipe failures IFS=$'\n\t' log() { echo "[$(date +'%F %T')] $*" >&2; } cleanup() { rm -f "${TMPFILE:-}"; } trap cleanup EXIT # always runs TMPFILE=$(mktemp) : "${ENV:?ENV variable required}" # fail if unset # Retry with backoff retry() { local n=0 max=5 delay=2 until "$@"; do ((++n >= max)) && { log "failed after $max tries"; return 1; } sleep $((delay ** n)); done } # Prevent concurrent runs exec 200>/var/lock/myjob.lock flock -n 200 || { log "already running"; exit 1; } 

Best practices: quote variables ("$var"), use [[ ]], avoid parsing ls, use shellcheck, make scripts idempotent, support --dry-run, never rm -rf "$DIR/" with an unset $DIR.

1.4 Interview Questions

Q1. Server is slow. How do you troubleshoot? (USE method: Utilization, Saturation, Errors)

uptime -> load trend. 2. top/htop -> which process, CPU vs wa (I/O wait). 3. free -h, vmstat -> swapping? 4. iostat -xz -> disk %util, await. 5. ss -s, sar -n DEV -> network saturation. 6. dmesg, journalctl -> OOM, hardware errors. 7. strace/perf on the offending PID. 8. Check recent deploys/config changes.

Q2. Disk is 100% but du shows less. Why? Deleted file still open by a process (lsof +L1), or hidden under a mount point, or inode exhaustion (df -i). Fix: restart/truncate (: > /proc/<pid>/fd/<n>).

**Q3. Difference between process and thread? ** Process has its own address space; threads share memory within a process. Context switch of threads is cheaper.

Q4. What happens when you type ls and press Enter? Shell parses, checks alias/builtin/$PATH, fork() creates child, execve() loads binary, dynamic linker loads libs, runs, writes to stdout (a file descriptor), exits, parent wait()s.

Q5. Explain kill -9 vs kill -15. 15 allows cleanup handlers; 9 cannot be caught. Use 15 first.

Q6. How do you find which process uses port 8080? ss -tulpn | grep 8080 or lsof -i :8080.

Q7. What is a load average of 8 on a 4-core machine? Overloaded: on average 2x as many tasks want CPU as cores available (or heavy I/O wait). Investigate.

Q8. How to debug a hung process in D state? Likely NFS/disk issue. Check dmesg, cat /proc/<pid>/stack, storage health. Usually needs the underlying I/O resolved or reboot.

Q9. Explain file descriptors and "too many open files". Each open file/socket uses an FD. Check ulimit -n, /proc/<pid>/limits, lsof -p. Fix: raise LimitNOFILE in systemd unit, fix FD leak.

Q10. SSH hardening. Disable password auth and root login, key-only, AllowUsers, change default via firewall rules not obscurity, fail2ban, MFA, bastion/SSM Session Manager.

1.5 Scenario

"Application on a VM randomly dies at night." -> journalctl -u app --since yesterday, dmesg | grep -i kill (OOM), check cron jobs/logrotate at that time, memory trend in monitoring, add Restart=on-failure, set memory limits, alert on memory.

2. Networking and DNS

Outcome: Cloud, Kubernetes, load balancer, TLS and hybrid connectivity (4 days)

2.1 Core Concepts

OSI / TCP-IP quick map

L7 HTTP/DNS/TLS, L4 TCP/UDP, L3 IP/ICMP/routing, L2 Ethernet/ARP/VLAN.

TCP

3-way handshake: SYN -> SYN-ACK -> ACK. Teardown: FIN/ACK (4-way). TIME_WAIT held ~60s by the side closing first.

Retransmissions, congestion control, MTU/MSS (1500 typical; VPN/overlay reduces effective MTU, causing mysterious large-packet drops).

TCP vs UDP: reliability vs speed (DNS, QUIC/HTTP3, VoIP use UDP).

IP and subnetting

CIDR: /24 = 256 addresses (254 usable on-prem; AWS reserves 5). /16 = 65,536.

Private ranges: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16. Plan non-overlapping CIDRs for peering/VPN.

NAT: SNAT (outbound, many->one), DNAT (inbound port-forward).

DNS

Record types: A, AAAA, CNAME (alias, not at apex), MX, TXT, NS, SOA, SRV, PTR. Route53 has Alias records for apex.

Resolution: client -> stub resolver -> recursive resolver -> root -> TLD -> authoritative. Results cached by TTL.

Debug:

dig example.com +short dig @8.8.8.8 example.com A +trace dig -x 1.2.3.4 nslookup example.com resolvectl status 

Low TTL before migrations (lower it 24-48h ahead).

Split-horizon DNS: different answers internal vs external.

TLS / HTTPS

Handshake (TLS 1.3): ClientHello -> ServerHello + cert -> key exchange -> encrypted. Certificate chain validated up to trusted CA; SNI selects the cert.

mTLS: both sides present certs (service mesh, zero trust).

Debug: openssl s_client -connect host:443 -servername host, curl -vI https://host, check expiry: openssl x509 -noout -dates.

Common failures: expired cert, missing intermediate, SAN mismatch, wrong time.

Termination: at LB (offload) vs passthrough vs re-encrypt.

HTTP

Methods, status codes (2xx ok, 301/302 redirect, 4xx client, 5xx server: 502 bad gateway = upstream invalid response, 503 unavailable, 504 upstream timeout). HTTP/2 multiplexing, HTTP/3 over QUIC. Keep-alive, headers (X-Forwarded-For, Host).

Load balancing

L4 (NLB: TCP/UDP, very fast, static IPs, preserves source IP) vs L7 (ALB: path/host routing, WAF, headers).

Algorithms: round robin, least connections, IP hash, weighted.

Health checks, connection draining (deregistration delay), sticky sessions, cross-zone balancing.

Cloud networking

VPC: subnets (public: route to IGW; private: route via NAT), route tables, IGW, NAT Gateway, Security Groups (stateful, allow only) vs NACLs (stateless, allow+deny, ordered).

Connectivity: VPC Peering (non-transitive), Transit Gateway (hub-and-spoke, transitive), PrivateLink/VPC endpoints (Gateway for S3/DynamoDB, Interface for others), Site-to-Site VPN (IPsec, ~1.25 Gbps/tunnel), Direct Connect / ExpressRoute / Cloud Interconnect (dedicated link; keep VPN as backup).

Hybrid: BGP routing, on-prem DNS forwarding (Route53 Resolver inbound/outbound endpoints), overlapping CIDR problem.

Kubernetes networking (preview)

Pod-to-pod flat network via CNI, Services (ClusterIP, NodePort, LoadBalancer), kube-proxy iptables/IPVS, CoreDNS (svc.namespace.svc.cluster.local), NetworkPolicy, Ingress/Gateway API.

2.2 Commands

ping ; traceroute / mtr host ; curl -v -w "%{time_namelookup} %{time_connect} %{time_appconnect} %{time_total}\n" -o /dev/null -s URL nc -zv host 443 ; telnet host 80 ip route get 10.0.0.5 ; arp -n ; iptables -L -n -v ; nft list ruleset tcpdump -i any -nn host 10.0.0.5 and port 5432 -w out.pcap # open in Wireshark ss -ant state time-wait | wc -l 

2.3 Interview Questions

Q1. What happens when you type google.com in the browser? DNS resolution (cache -> resolver -> authoritative), TCP handshake, TLS handshake, HTTP request, possibly via CDN/LB, server response, browser renders. Mention caching and each layer where failure can occur.

Q2. Security Group vs NACL? SG: instance/ENI level, stateful, allow rules only. NACL: subnet level, stateless (need return-traffic rules incl. ephemeral ports), allow+deny, evaluated in order.

Q3. Pod can't reach the internet from a private subnet. Why? Check route table -> NAT Gateway, NAT in a public subnet with EIP, SG/NACL egress, CoreDNS resolution, NetworkPolicy egress.

Q4. 502 vs 503 vs 504? 502: upstream returned an invalid response/connection refused. 503: no healthy targets/overloaded. 504: upstream timed out (check idle timeouts mismatch between LB and app).

Q5. Intermittent timeouts to a DB. Check SG, conntrack table full (conntrack -S), TIME_WAIT/ephemeral port exhaustion, DNS TTL/stale IP, MTU issues, connection pool config, NAT gateway port exhaustion (ErrorPortAllocation metric).

Q6. How do you connect on-prem to AWS with HA? Two Direct Connect links in different locations (or DX + VPN backup) terminating on a Transit Gateway/Virtual Private Gateway, BGP with AS-path prepending/local pref, redundant on-prem routers, BFD for fast failover.

Q7. How does DNS-based failover work? Route53 health checks + failover/weighted/latency records; limited by TTL and resolver caching, so not instant.

Q8. TLS certificate expired in production. Immediate steps and prevention. Renew/replace cert, reload LB/ingress, verify chain. Prevent: cert-manager + Let's Encrypt/ACM auto-renewal, expiry alerts at 30/14/7 days, inventory.

Q9. What is CORS? Browser mechanism restricting cross-origin requests; server returns Access-Control-Allow-Origin headers. Not a server-side security control.

Q10. Anycast vs unicast, and what is a CDN doing? Anycast advertises same IP from many locations, routing to nearest. CDN caches content at edge, reduces latency and origin load, adds DDoS/WAF.

3. Git, GitHub Actions and GitLab CI

Outcome: Secure CI pipelines and branching strategies (3 days)

3.1 Git Deep Dive

Objects: blob, tree, commit, tag. Branch = pointer to commit. HEAD = current ref.

merge vs rebase: merge preserves history (merge commit); rebase rewrites for linear history. Never rebase shared/public branches.

Squash merge: clean mainline, loses granular history.

reset vs revert: reset --hard moves branch (rewrites history; local only), revert creates a new commit undoing changes (safe on shared branches).

cherry-pick, stash, bisect (find the breaking commit), reflog (recover lost commits).

git log --oneline --graph --all git rebase -i HEAD~5 # squash, reword, drop git bisect start; git bisect bad; git bisect good v1.2 git reflog ; git reset --hard HEAD@{3} git push --force-with-lease # safer than --force git commit --amend ; git restore --staged file git secrets / gitleaks detect # secret scanning 

Branching strategies

StrategyUse whenTrunk-based (short-lived branches, feature flags)Mature CI/CD, high deploy frequency (preferred for DevOps)GitFlow (develop, release, hotfix)Scheduled releases, multiple supported versionsGitHub FlowSimple, main always deployable, PR-basedEnvironment branchesGenerally discouraged; causes drift 

Protections: required reviews, CODEOWNERS, status checks, signed commits, linear history, no force push to main.

Undo a secret pushed to the repo: rotate the secret first (assume compromised), then remove from history (git filter-repo / BFG), force push, invalidate caches/forks.

3.2 CI/CD Concepts

CI: merge frequently, automated build + test. Continuous Delivery: always releasable, manual approval to prod. Continuous Deployment: fully automatic.

Pipeline stages: lint -> unit test -> build -> SAST/secret scan -> package (image) -> image scan -> push to registry -> deploy dev -> integration/e2e -> deploy staging -> approval -> prod -> smoke test -> rollback.

Principles: build once, deploy the same artifact everywhere; immutable, versioned artifacts (tag by git SHA); fast feedback; pipeline as code.

Deployment strategies: rolling, blue/green (instant switch/rollback, double cost), canary (gradual with metrics), recreate, shadow, feature flags.

DORA metrics: deployment frequency, lead time for changes, change failure rate, MTTR.

3.3 GitHub Actions

name: ci on: push: { branches: [main] } pull_request: permissions: # least privilege for GITHUB_TOKEN contents: read id-token: write # for OIDC to cloud concurrency: group: ci-${{ github.ref }} cancel-in-progress: true jobs: test: runs-on: ubuntu-latest strategy: matrix: { node: [18, 20] } steps: - uses: actions/checkout@<full-commit-sha> # pin by SHA, not tag - uses: actions/setup-node@<sha> with: { node-version: ${{ matrix.node }}, cache: npm } - run: npm ci && npm test build: needs: test if: github.ref == 'refs/heads/main' runs-on: ubuntu-latest environment: production # approvals + env secrets steps: - uses: actions/checkout@<sha> - uses: aws-actions/configure-aws-credentials@<sha> with: role-to-assume: arn:aws:iam::123456789012:role/gha-deploy aws-region: ap-south-1 - run: docker build -t app:${{ github.sha }} . 

Key points

OIDC federation to AWS/Azure/GCP: no long-lived cloud keys in secrets.

Pin third-party actions to commit SHA (supply-chain safety). Use Dependabot to update.

Secrets: repo/org/environment level; never echo; beware pull_request_target and untrusted PR code (script injection via ${{ github.event.* }}).

Reusable workflows (workflow_call), composite actions, caching (actions/cache), artifacts, self-hosted runners (ephemeral, isolated, never for public repos), matrix builds.

3.4 GitLab CI

stages: [test, build, deploy] variables: DOCKER_TLS_CERTDIR: "/certs" default: cache: { key: "$CI_COMMIT_REF_SLUG", paths: [node_modules/] } test: stage: test image: node:20 script: [npm ci, npm test] rules: - if: $CI_PIPELINE_SOURCE == "merge_request_event" - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH deploy_prod: stage: deploy environment: { name: production } script: ./deploy.sh when: manual rules: - if: $CI_COMMIT_BRANCH == "main" 

Concepts: runners (shared/specific, docker/k8s executor), include, extends, needs (DAG), protected variables/branches, artifacts vs cache, child/parent pipelines, rules vs only/except, environments and review apps, container registry, built-in SAST/DAST/dependency scanning.

3.5 Interview Questions

Q1. Rebase vs merge; which do you use and why? Rebase local feature branches to stay current and linear; merge/squash into main via PR. Never rebase shared history.

Q2. How do you secure a CI/CD pipeline? OIDC instead of static creds, least-privilege tokens, pinned actions/images, secret scanning, SAST/SCA/image scan gates, signed artifacts + SBOM, protected branches/environments with approvals, ephemeral runners, no secrets in logs, separate build and deploy permissions, audit logs.

Q3. Pipeline got slow (40 min). Optimize? Cache dependencies/layers, parallelize jobs, split tests (sharding), run only affected tests, use needs DAG, smaller base images, larger/ephemeral runners, Docker BuildKit cache, fail fast.

Q4. Flaky tests? Quarantine and track, retry only as a stopgap, fix root causes (timing, shared state, external deps), mock externals, deterministic data.

Q5. How do you do rollback? Redeploy previous immutable artifact, helm rollback/Argo revert, blue/green switch back, feature flag off. DB migrations must be backward-compatible (expand/contract pattern).

Q6. How to handle DB schema changes with zero downtime? Expand -> migrate -> contract: add nullable column, deploy code writing both, backfill, switch reads, then remove old column in a later release.

Q7. Monorepo vs polyrepo CI? Monorepo: path filters, affected-only builds (Nx/Bazel), shared tooling; polyrepo: independent pipelines, more duplication, use reusable templates.

4. AWS, Azure and GCP

Outcome: AWS depth plus multi-cloud service mapping (7 days)

4.1 Service Mapping Cheat Sheet

CapabilityAWSAzureGCPVMEC2Virtual MachinesCompute EngineAutoscale VMsAuto Scaling GroupVM Scale SetsManaged Instance GroupContainers (managed K8s)EKSAKSGKEServerless containersFargate / App RunnerContainer Apps / ACICloud RunFunctionsLambdaAzure FunctionsCloud FunctionsObject storageS3Blob StorageCloud StorageBlock storageEBSManaged DisksPersistent DiskFile storageEFS / FSxAzure FilesFilestoreVirtual networkVPCVNetVPC (global)Load balancer L7 / L4ALB / NLBApp Gateway / Load BalancerHTTP(S) LB / Network LBDNSRoute 53Azure DNSCloud DNSCDNCloudFrontAzure Front Door / CDNCloud CDNIdentityIAMEntra ID + RBACCloud IAMSecretsSecrets Manager / SSM PSKey VaultSecret ManagerKMSKMSKey VaultCloud KMSRelational DBRDS / AuroraAzure SQL / DB for PostgreSQLCloud SQL / AlloyDB / SpannerNoSQLDynamoDBCosmos DBFirestore / BigtableCacheElastiCacheAzure Cache for RedisMemorysto
