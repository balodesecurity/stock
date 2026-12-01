# AlphaVest: AWS → Oracle Cloud migration (2026-12-01)

## Why
- The AWS account is on the **Free plan**. Usage was about $25/month, all paid by free credits.
- On 2026-12-01 only **$1.48 of credit** was left, and the plan expires on **2026-12-30**. After that, AWS closes the account unless it is upgraded to paid.
- Goal: hosting that costs nothing.
- **Vercel was ruled out** for four reasons:
  - Streamlit needs a server that stays running with WebSocket connections.
  - The cron jobs write to a SQLite file, which needs a disk that persists.
  - Some scraping jobs run for a long time.
  - The image is about 345 MB, close to Vercel's size limits.
- **Oracle Cloud Always Free** was chosen because the existing Docker + nginx + cron setup moves over unchanged.

## Cost cleanup done on AWS before the move
- Deleted 4 disks in us-east-1 that weren't attached to anything (128 + 32 + 1 + 1 GB, created 2026-07-03). They cost $12.80/month and nothing used them.

## New setup (live since ~2026-12-01 17:25 UTC)
```
Browser → Cloudflare (proxied, Flexible SSL) → 130.210.91.96:80
  → nginx (/etc/nginx/sites-available/alphavest) → 127.0.0.1:8501
  → Docker "stock-portal" (Streamlit, Google login)
       ↑ /home/ubuntu/derived_metrics_analysis.db (bind mount)
       ↑ /home/ubuntu/.streamlit/secrets.toml (bind mount)
  host crontab → /home/ubuntu/crons/*.sh → `docker exec stock-portal python ...`
```

| Item | Value |
|---|---|
| Provider | Oracle Cloud Free Tier, home region **India West (Mumbai)** `ap-mumbai-1` |
| Instance | `alphavest`, AD-1, **VM.Standard.E2.1.Micro** (Always Free, x86_64, 1 OCPU, 1 GB RAM) |
| Why not ARM A1.Flex | "Out of capacity" in Mumbai, which has only one availability domain. Retry later for 2 OCPU / 12 GB. |
| OS / disk | Ubuntu 22.04, 45 GB boot volume, 2 GB swapfile |
| Public IP | **130.210.91.96** (ephemeral: survives reboot and stop/start, changes only if the instance is recreated) |
| SSH | `ssh -i ~/.ssh/alphavest-oracle ubuntu@130.210.91.96` (dedicated RSA key made for this server) |
| Network | VCN `vcn-20261201-2218`, subnet `subnet-20261201-2218` (has internet gateway) |
| Open ports | **22, 80** (OCI security list and host iptables). 8501 is **not** exposed; the container binds to 127.0.0.1 |
| iptables gotcha | The Oracle Ubuntu image ends INPUT with a REJECT rule, so the port 80 ACCEPT must come *before* it. Saved to `/etc/iptables/rules.v4` |
| Cron (UTC) | `30 5 * * *` sync companies · `30 3-9 * * 1-5` prices · `30 6 * * 1-5` fundamentals + metrics |
| Logs | `/home/ubuntu/logs/*_cron.log` |

## DNS
- Cloudflare zone `alphavest.in`. There is only **one** record, the A record for `alphavest.in`, changed from `13.204.149.14` to **`130.210.91.96`** with proxy on.
- There is no `www` record.
- Verified: HTTPS returns 200, WebSocket returns 101 through Cloudflare, traffic reaches Oracle's nginx (not EC2), and the user confirmed Google login works.

## CI/CD
- `.github/workflows/deploy.yml` was rewritten in commit `f11a3b9` on `feature-admin-view`.
- It runs on a push to any non-`main` branch that changes Dockerfile, requirements, `*.py` or the streamlit config. It can also be started manually with **Run workflow** (`workflow_dispatch`).
- It builds a linux/amd64 image on the runner, streams it with `docker save | ssh 'docker load'` (no registry), then restarts the container on `127.0.0.1:8501` and runs `docker image prune`.
- GitHub secret **`ORACLE_SSH_KEY`** is set on `balodesecurity/stock`.
- The first run, `46699894085`, succeeded in about 4 minutes; most of that was the upload from the US runner to Mumbai.
- **gh CLI gotcha:** two accounts are logged in. `amitbalode82` has only *pull* access to `balodesecurity/stock`. To manage secrets or start workflows, switch with `gh auth switch -u balodesecurity`.

## Backups (all local, on the Mac)
`/Users/abalode/personnel/backups/`
- `db_backup_20261201_1634.db`: a consistent SQLite snapshot taken on EC2. It's what Oracle started from.
- `db_final_20261201_1718.db`: the snapshot taken at cutover, identical in data to the one above.
- `secrets_ec2.toml` (chmod 600), `ec2_crons.tgz`, `ec2_crontab_and_nginx.txt`, `ec2_nginx_html.tgz`

`/Users/abalode/personnel/backups/aws_20261201/` is the full AWS backup taken before teardown:
- `ec2/home_ec2-user.tgz`: all of `/home/ec2-user` (DB, snapshots, logs, crons, secrets)
- `ec2/system_config.tgz`: `/etc/nginx`, `/usr/share/nginx/html`, cron spool
- `ec2/container_crontab_nginxlog.txt`: `docker inspect`, crontab, the last 5,000 nginx access log lines
- `ecr/stock-portal_latest.tar.gz`: the Docker image EC2 ran, saved with `docker save`. Restore with `gunzip -c … | docker load`.
- `ecr/images.json`, `ecr/lifecycle.json`
- `ssm/stock-portal_secrets-toml.toml` (chmod 600): the SSM SecureString `/stock-portal/secrets-toml`
- `iam/`: the `stock-portal-ec2-role` definition and its policies, plus the two EKS roles
- `config/`: instance, security group and EIP JSON, user_data.sh, and a full copy of `terraform/` including the state
- `s3/`: bucket `123myaws123bucket123dfgdgf` was **empty** (0 objects)

## AWS resources found (inventory across all regions, 2026-12-01)
Managed by Terraform (`terraform/`, local state), to be destroyed:
- EC2 `i-0e84f65e1c1b066ef` (t3.micro, ap-south-1) and its 8 GB disk `vol-03218d9c6b70472dd`
- Elastic IP `13.204.149.14` (`eipalloc-06d7d05e72b9a7976`) and its association
- ECR repo `stock-portal` and its lifecycle policy
- Security group `sg-0e8c352ee721cbbb6`
- IAM role `stock-portal-ec2-role`, its instance profile, the ECR read-only attachment and the inline SSM policy

Not managed by Terraform:
- SSM parameter `/stock-portal/secrets-toml` (ap-south-1)
- S3 bucket `123myaws123bucket123dfgdgf` (empty, created 2026-07-02)
- IAM roles `AmazonEKSAutoClusterRole` and `AmazonEKSAutoNodeRole` (free; probably from the July EKS experiment)
- IAM user `amitbalode.work`, which the CLI uses (keep until teardown is finished)

## Status / next steps
- [x] Oracle VM, firewall, Docker/nginx/cron/swap
- [x] Data, secrets, crons, nginx config copied; DB integrity checked
- [x] deploy.yml moved to Oracle, secret set, first run green
- [x] DNS cutover, Google login confirmed by the user
- [x] Full AWS backup (see above)
- [~] `terraform destroy`: **partly done** (the user interrupted it). Already gone: the EC2 instance (terminated), Elastic IP and its association, the ECR repo (12 images deleted first; backed up) and its lifecycle policy, and the IAM role's policy attachment and inline policy. **Still left (all free):** IAM role `stock-portal-ec2-role`, its instance profile, security group `sg-0e8c352ee721cbbb6`, and the terminated instance still in state. To finish: `cd terraform && terraform plan -destroy && terraform destroy`
- [ ] Delete the SSM parameter `/stock-portal/secrets-toml`, the empty S3 bucket, and the EKS roles (no EKS clusters exist): waiting on the user
- [ ] Remove GitHub secrets `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `EC2_SSH_KEY`: waiting on the user
- [x] `.github/workflows/full-sync.yml` now targets Oracle and runs the 3 cron scripts over SSH with `ORACLE_SSH_KEY`
- [x] `CLAUDE.md` "Docker & Cloud Deployment" rewritten for Oracle; DB size corrected to ~127 MB
- [ ] Compare the first daytime price-cron success rate on Oracle with EC2 (60–88%). A manual run after hours on Oracle got 49.6%.
- [ ] Optional: retry an ARM A1.Flex instance (2 OCPU / 12 GB) when Mumbai has capacity
- [ ] Optional: restrict port 80 to Cloudflare IP ranges

## Incidents / lessons
- **EC2 has no `sqlite3` binary.** Snapshot through the container instead: `docker exec stock-portal python -c "...sqlite3 backup API..."` and then `docker cp`.
- During cutover, a script without proper error checks copied an **empty** DB over Oracle's live DB. It was restored from `derived_metrics_analysis.pre_cutover.db` within about a minute, and only the bare IP was affected (DNS hadn't been switched yet). Fix: verify each step explicitly before overwriting anything.
- **Single-file bind mounts:** replace the DB with `cp` into the existing file (keeps the inode) while the container is stopped. Using `mv` would leave the container pointing at the old file.
