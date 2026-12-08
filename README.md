<p align="center"><img src="https://delegaris.co.uk/images/logo-light.png" alt="Delegaris" height="64"></p>

<p align="center"><strong>Cloud infrastructure access, without cloud console access.</strong><br>
Free, self-hosted, from <a href="https://goodhallsolutions.co.uk">Goodhall Solutions</a>.</p>

---

Delegaris is a free, self-hosted portal that lets people without AWS console access start, stop and keep on EC2, RDS and other AWS resources across any number of accounts, within role-based rules written against Active Directory or Entra ID groups. People sign in with the directory account they already have, see only what an access rule gives them, and schedules are run by Delegaris itself or by the scheduler you already have in AWS.

- **Schedules Delegaris runs itself** (no AWS scheduler needed), each in its own time zone, with exceptions and bank holidays, or alongside Instance Scheduler and Quick Setup
- **Keep on past the schedule**, **book ahead** (one machine or several, once or weekly), and **server groups** that start in order
- Read-only **Networks** (VPCs, subnets, clashing ranges, a free range finder) and **S3 bucket** settings pages
- **Access rules** as a grid by account (Yes, Ask or No for each action), **approvals** by approvers or machine owners, in the UI or Slack, and **requests for access**
- **EC2, RDS, Aurora, DocumentDB, Neptune, Auto Scaling, ECS, EKS, Redshift, SageMaker, Lightsail and App Runner**
- **Remote Desktop** files for Windows machines, **cost estimates**, **Slack and Teams**, **reports**, a full **activity log**, **API tokens**, **Kerberos single sign-on** and **two-step sign-in**, **high availability**

Website: [delegaris.co.uk](https://delegaris.co.uk) · Documentation: [docs.delegaris.co.uk](https://docs.delegaris.co.uk) · [Security and trust](https://delegaris.co.uk/security)

Delegaris is free to use, including commercially, under the [Delegaris Free Licence](LICENSE). The application source is not published: this repository holds the installer, the IAM templates and policies, the demo, the licence and the releases.

## Install

### Docker

```bash
docker run -d --name delegaris -p 8080:8080 -v delegaris-data:/data \
  -e PUBLIC_URL=http://localhost:8080 -e LOCAL_ADMIN_PASSWORD=change-me \
  goodhallsolutions/delegaris:latest
```

Then open http://localhost:8080 and sign in as `admin`. The image is built for x86_64 (amd64); on arm64 servers such as AWS Graviton, use the Linux package below. For a real deployment use Docker Compose: see [Quick start: Docker Compose](https://docs.delegaris.co.uk/quick-start/docker-compose).

### Linux, without Docker

Ubuntu 22.04/24.04, Debian 12, RHEL/Rocky/Alma 9 or Amazon Linux 2023, on x86_64 or arm64:

```bash
curl -fsSL https://github.com/Goodhall-Solutions-ltd/Delegaris/releases/latest/download/install.sh | sudo bash
```

It installs a systemd service with its own Python, and prints the address and a generated administrator password. Running it again upgrades. Upgrading from 0.x? Read [Upgrading to 1.0](https://docs.delegaris.co.uk/operations/upgrading#upgrading-to-10) first. See [Quick start: Linux](https://docs.delegaris.co.uk/quick-start/linux), and [Uninstalling](https://docs.delegaris.co.uk/quick-start/uninstalling) to remove it.

### Try it without AWS

The [`demo`](demo) folder runs Delegaris against a simulated AWS with two accounts of sample machines and three ready-made sign-ins. It needs only Docker:

```bash
git clone https://github.com/Goodhall-Solutions-ltd/Delegaris.git
cd delegaris/demo
docker compose up
```

Then open http://localhost:8080 and sign in as `admin` / `admin`, `dev` / `dev` or `lead` / `lead`. See [Try the demo](https://docs.delegaris.co.uk/quick-start/try-the-demo).

## AWS permissions

Delegaris reaches each account through a narrow role you create there. The [`iam`](iam) folder has:

- `member-account-role.yaml`: the role for each account you manage (CloudFormation, with a switch per service)
- `hub-role.yaml`: the role Delegaris itself runs as, on EC2
- `policies/`: the same permissions as plain IAM JSON, for the console, Terraform or the CDK

See [Setting up IAM by hand](https://docs.delegaris.co.uk/aws/iam-by-hand).

## Downloads

Every [release](https://github.com/Goodhall-Solutions-ltd/Delegaris/releases) has:

| File | What it is |
|---|---|
| `install.sh`, `uninstall.sh` | The Linux installer and uninstaller |
| `delegaris-linux-x86_64.tar.gz` | The Linux package for Intel and AMD |
| `delegaris-linux-aarch64.tar.gz` | The Linux package for arm64 (AWS Graviton and the like) |
| `*.sha256` | Checksums, checked by the installer |

The Docker image is [`goodhallsolutions/delegaris`](https://hub.docker.com/r/goodhallsolutions/delegaris) on Docker Hub.

## Versions and upgrades

From 1.0.0, 1.0.x releases fix problems and 1.x releases add features. Upgrading from any earlier version, 0.x included, keeps your accounts, rules, schedules, bookings, settings and activity log. Through every 1.x release, the `DelegarisSchedule` tag and the schedule tags you use, the `DelegarisRole` role name and the IAM templates, the environment variables, the API and the webhooks stay as they are. Only a 2.0 may change them, and a 1.x release says so first. A new feature may need a permission the role does not have yet: the release notes say which, and nothing that worked before stops working without it, except that a service ticked for an account whose role cannot list it makes every start and stop of every Delegaris schedule fail. Take a backup before upgrading, as going back to an older version is not supported. See [Upgrading](https://docs.delegaris.co.uk/operations/upgrading).

**Upgrading to 1.0** changes how Delegaris schedules start and stop machines. Before upgrading, clear every "could not be read" line on Resources, and check the role of any account with GovCloud or China regions. Update the role in each account with Auto Scaling or EKS switched on: without the 1.0 role, starting and stopping an Auto Scaling group on its launch template's Latest or Default version fails, and an EKS node group's start cannot wait for a node in service. Upgrade every copy at once, away from a schedule time. Straight after, read the AWS schedulers again or check each schedule's hours, and check the schedules Run in Delegaris made before 1.0 from AWS schedules that only start or only stop their machines, run only on certain dates or use an Instance Scheduler option. Schedules and server groups leave alone the machine Delegaris runs on where it recognises it, which the top of the Accounts page names; where it names none, with copies on separate machines, and for the ECS service of a task on the EC2 launch type, keep those off them yourself. See [Upgrading to 1.0](https://docs.delegaris.co.uk/operations/upgrading#upgrading-to-10).

## Help and feedback

- Found a problem, or want something it does not do? [Open an issue](https://github.com/Goodhall-Solutions-ltd/Delegaris/issues/new/choose).
- A security problem? Please do not open an issue: see [SECURITY.md](SECURITY.md).
- Help setting it up, or with AWS more generally: [Goodhall Solutions](https://goodhallsolutions.co.uk).

## Licence

Delegaris is free to use, including commercially, under the [Delegaris Free Licence](LICENSE). The source code is not published; this repository holds the releases, the installer, the IAM templates and the demo. Open-source components inside Delegaris keep their own licences, listed in `THIRD-PARTY-NOTICES` in every download.

Copyright © 2026 Goodhall Solutions Ltd.
