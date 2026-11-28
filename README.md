# Mahboob Alam

**Systems & Backend Infra** — Go · Linux · AWS · Distributed Systems

Currently building hands-on cloud & distributed-systems lab environments at Poridhi.io. Previously backend engineering at NexBell Inc., where a zero-downtime auth migration, cut AWS cost by 35% and MySQL latency by 17% across 50+ stores.

[Portfolio](https://mahboob.engineer) · [LinkedIn](https://linkedin.com/in/i-mahboob-alam) · [Writing](https://medium.com/@imehboob) · [Email](mailto:connect.mahboobalam@gmail.com)

## Selected Systems Engineering

| Project | Domain | Architecture & Primitives |
|---|---|---|
| [Safebox](https://github.com/Mahboob-A/safebox) | Agent runtime isolation | Rootless Linux sandbox in Go; six namespaces (`CLONE_NEWUSER`, `CLONE_NEWNS`, `CLONE_NEWPID`, `CLONE_NEWNET`, `CLONE_NEWIPC`, `CLONE_NEWUTS`); Landlock LSM ABI v3 default-deny path policy; OverlayFS `userxattr` scratchpad with whiteout-based rollback; `PR_SET_NO_NEW_PRIVS`; `pasta`/`slirp4netns` userspace egress; PID 1 subreaping via `wait4`; 24.8 ms cold start across 1000 runs, under 1 ms rollback |
| [Algocode](https://github.com/Mahboob-A/Algocode) | Distributed code execution | Three independently deployable C++ judge services (Auth, Code Manager, RCE Engine) coordinated over RabbitMQ; ephemeral sibling Docker sandboxes with namespaces, cgroups, and a seccomp syscall allowlist; token-bucket rate limiting |
| [datalineage-doctor](https://github.com/Mahboob-A/datalineage-doctor) | Data observability | Automated lineage-graph traversal and blast-radius analysis over OpenMetadata; LLM-assisted root-cause analysis for data-quality incidents |
| [Movio](https://github.com/Mahboob-A/Movio) | Media pipeline | Distributed adaptive-bitrate VOD transcoding: FFmpeg workers emitting HLS/MPEG-DASH renditions, DRM packaging, S3 segment storage, CloudFront delivery |

## Technical Focus

- **Systems & Languages:** Go, Linux internals (namespaces, cgroups v2, Landlock, seccomp, netfilter/veth/bridges), Python, C/C++, Bash
- **Cloud & Infrastructure:** AWS (VPC, IAM, EC2, S3, CloudFront), Docker, Kubernetes, Terraform, Nginx
- **Data, Messaging & Observability:** PostgreSQL, MySQL, Redis, RabbitMQ, Prometheus, Grafana

## Technical Writing — *The Backend Diaries*

Linux networking, four parts, from the kernel to internet:

- [Part 1 — Namespaces and Virtual Interfaces](https://imehboob.medium.com/linux-networking-your-hands-on-guide-to-understand-how-docker-works-part-1-fbf2b6cef06f)
- [Part 2 — veth Pairs and Host Routing](https://imehboob.medium.com/linux-networking-communication-from-namespace-to-host-through-virtual-ethernet-part-2-a661521c9b5d)
- [Part 3 — Bridges and Default Gateways](https://imehboob.medium.com/linux-networking-bridge-and-default-gateway-for-one-way-outbound-communication-part-3-32e3ba1c9a84)
- [Part 4 — SNAT/MASQUERADE and Packet Forwarding](https://imehboob.medium.com/linux-networking-snat-and-packet-forwarding-to-connect-to-internet-from-namespace-part-4-558a505794bd)

### Latest Post

<!-- medium-latest-post:start -->
[Backup, Restore, and Disaster Recovery in PostgreSQL: The Complete Guide | Part 6](https://imehboob.medium.com/backup-restore-and-disaster-recovery-in-postgresql-the-complete-guide-part-6-045e5cbba27f)
<!-- medium-latest-post:end -->

## Current Engineering Focus

- Hardening rootless Go/Linux sandboxing and daemon concurrency control in Safebox
- Cloud-native runtime isolation for autonomous AI coding agents
- Kubernetes and AWS infrastructure backing distributed-systems lab environments
