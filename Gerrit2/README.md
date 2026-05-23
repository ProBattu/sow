# Gerrit 2.16.28 – Ansible Playbook for RHEL 7.9
### Backend: PostgreSQL 13 (ReviewDb)

Automated installation of [Gerrit 2.16.28](https://www.gerritcodereview.com/) on Red Hat Enterprise Linux 7.9 using Ansible, backed by **PostgreSQL 13** as the ReviewDb database.

---

## Table of Contents

1. [Overview](#overview)
2. [Project Structure](#project-structure)
3. [Prerequisites](#prerequisites)
4. [Configuration Reference](#configuration-reference)
5. [Quick Start](#quick-start)
6. [Step-by-Step Walkthrough](#step-by-step-walkthrough)
7. [Post-Installation Tasks](#post-installation-tasks)
8. [Useful Commands](#useful-commands)
9. [Troubleshooting](#troubleshooting)

---

## Overview

| Item | Value |
|---|---|
| Gerrit version | 2.16.28 |
| Database backend | PostgreSQL 13 (ReviewDb) |
| Target OS | RHEL / CentOS 7.9 |
| Java | OpenJDK 11 |
| Service manager | systemd |
| HTTP port | 8080 |
| SSH port | 29418 |
| Default auth | `DEVELOPMENT_BECOME_ANY_ACCOUNT` |

> **Why Gerrit 2.16?**
> Gerrit 3.x removed PostgreSQL/ReviewDb support entirely — NoteDb (Git-backed) is the only option from 3.0 onward.
> Gerrit 2.16.28 is the **last release** with full PostgreSQL support.

---

## Project Structure

```
Gerrit2/
├── ansible.cfg                          # Ansible settings
├── inventory                            # Host inventory
├── requirements.yml                     # Galaxy collections
├── site.yml                             # Main playbook entry point
├── group_vars/
│   └── all.yml                          # All tunable variables
└── roles/
    └── gerrit/
        ├── defaults/main.yml            # Default variable values
        ├── vars/main.yml                # Internal role constants
        ├── handlers/main.yml            # Restart/reload handlers
        ├── tasks/
        │   ├── main.yml                 # Task orchestration
        │   ├── prerequisites.yml        # EPEL, packages, gerrit OS user, ulimits
        │   ├── install_java.yml         # OpenJDK 11
        │   ├── install_postgresql.yml   # PostgreSQL 13: install, init, DB + user
        │   ├── install_gerrit.yml       # Download WAR, pre-seed config, gerrit init
        │   ├── configure_gerrit.yml     # gerrit.config + secure.config
        │   ├── selinux.yml              # SELinux port labels and file context
        │   ├── service.yml              # systemd unit + health check
        │   └── firewall.yml             # firewalld rules
        └── templates/
            ├── gerrit.config.j2         # Main config (includes [database] section)
            ├── secure.config.j2         # Secrets: DB password, token keys (0600)
            └── gerrit.service.j2        # systemd unit (Requires: postgresql)
```

---

## Prerequisites

### Ansible Control Node

| Requirement | Version |
|---|---|
| Ansible | ≥ 2.12 |
| Python | ≥ 3.8 |

```bash
pip3 install --user ansible
```

### RHEL 7.9 Target Host

| Requirement | Notes |
|---|---|
| Root / sudo access | Ansible uses `become: yes` |
| SSH enabled | `systemctl start sshd` |
| Python 3 | `yum install python3` |
| Internet access | To download Gerrit WAR, Java, and PostgreSQL packages |

---

## Configuration Reference

All variables live in `group_vars/all.yml` and can be overridden with `-e key=value`.

### Gerrit

| Variable | Default | Description |
|---|---|---|
| `gerrit_version` | `2.16.28` | Gerrit WAR version |
| `gerrit_home` | `/opt/gerrit` | Installation base directory |
| `gerrit_site_dir` | `/opt/gerrit/review_site` | Gerrit site directory |
| `gerrit_user` | `gerrit` | OS user that runs Gerrit |
| `gerrit_http_port` | `8080` | HTTP port |
| `gerrit_ssh_port` | `29418` | SSH port |
| `gerrit_auth_type` | `DEVELOPMENT_BECOME_ANY_ACCOUNT` | Auth mode |
| `gerrit_jvm_heap_min` | `256m` | JVM `-Xms` |
| `gerrit_jvm_heap_max` | `1024m` | JVM `-Xmx` |

### PostgreSQL

| Variable | Default | Description |
|---|---|---|
| `gerrit_db_pg_version` | `13` | PostgreSQL major version (PGDG) |
| `gerrit_db_host` | `localhost` | Database host |
| `gerrit_db_port` | `5432` | Database port |
| `gerrit_db_name` | `reviewdb` | ReviewDb database name |
| `gerrit_db_user` | `gerrit` | Database user |
| `gerrit_db_password` | `Ch@ngeMe_Str0ng!` | **Change before running!** |

> **Security:** Always pass the DB password at runtime:
> ```bash
> ansible-playbook site.yml -e gerrit_db_password='MySecret123!'
> ```

---

## Quick Start

```bash
# 1. Install Galaxy collections
ansible-galaxy collection install -r requirements.yml

# 2. Set your server IP
vi inventory

# 3. Dry run
ansible-playbook site.yml --check --diff -e gerrit_db_password='MySecret!'

# 4. Deploy
ansible-playbook site.yml -e gerrit_db_password='MySecret!'
```

---

## Step-by-Step Walkthrough

### Step 1 – Prepare the control node

```bash
pip3 install --user ansible
ansible-galaxy collection install -r requirements.yml
```

### Step 2 – Configure inventory

Edit `inventory` and set your server IP:

```ini
[gerrit_servers]
gerrit01 ansible_host=<YOUR_SERVER_IP> ansible_user=ansible
```

Add passwordless sudo for the `ansible` user on the target:

```bash
echo "ansible ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/ansible
chmod 440 /etc/sudoers.d/ansible
```

### Step 3 – Set up SSH key auth

```bash
ssh-keygen -t ed25519 -f ~/.ssh/ansible_key
ssh-copy-id -i ~/.ssh/ansible_key.pub ansible@<SERVER_IP>
ansible gerrit_servers -m ping
```

### Step 4 – Review variables

Edit `group_vars/all.yml` — at minimum change:

```yaml
gerrit_canonical_url: "http://your-server:8080"
gerrit_admin_email:   "admin@company.com"
gerrit_auth_type:     "HTTP"          # change from DEVELOPMENT for production
gerrit_db_password:   "YourSecret!"  # or pass via -e at runtime
```

### Step 5 – Run the playbook

```bash
ansible-playbook site.yml -e gerrit_db_password='YourSecret!'
```

The playbook executes in this order:

| # | Task group | What it does |
|---|---|---|
| 1 | **Prerequisites** | Installs git, wget, curl, policycoreutils, firewalld; creates `gerrit` OS user; sets `nofile` limits to 65536 |
| 2 | **Java** | Installs `java-11-openjdk-devel`; sets alternatives; writes `/etc/profile.d/java.sh` |
| 3 | **PostgreSQL** | Adds PGDG repo; installs `postgresql13-server`; runs `initdb`; configures `pg_hba.conf`; creates `reviewdb` DB and `gerrit` user |
| 4 | **Gerrit install** | Downloads `gerrit-2.16.28.war`; pre-seeds `gerrit.config` and `secure.config` with DB credentials; runs `gerrit init --batch` which creates the ReviewDb schema |
| 5 | **Configuration** | Re-deploys `gerrit.config` and `secure.config` from Jinja2 templates |
| 6 | **SELinux** | Labels HTTP port (`http_port_t`) and SSH port (`ssh_port_t`); sets file context on `/opt/gerrit` |
| 7 | **Service** | Deploys `gerrit.service` systemd unit (`Requires: postgresql-13`); waits for HTTP port; runs HTTP health check |
| 8 | **Firewall** | Opens `8080/tcp` and `29418/tcp` in firewalld |

---

## Post-Installation Tasks

### Create the first admin account

1. Open `http://<SERVER_IP>:8080`
2. With `DEVELOPMENT_BECOME_ANY_ACCOUNT`, register user `admin` — this user automatically becomes administrator
3. Switch `gerrit_auth_type` to `HTTP` and re-run the playbook

### Add Git remote

```bash
git remote add gerrit ssh://<admin>@<SERVER_IP>:29418/<project>.git
git push gerrit HEAD:refs/for/main
```

### Install the commit-msg hook

```bash
gitdir=$(git rev-parse --git-dir)
scp -p -P 29418 <admin>@<SERVER_IP>:hooks/commit-msg "${gitdir}/hooks/"
```

### Create a project via SSH

```bash
ssh -p 29418 admin@<SERVER_IP> gerrit create-project my-project --empty-commit
```

---

## Useful Commands

| Command | Description |
|---|---|
| `systemctl status gerrit` | Gerrit service status |
| `systemctl restart gerrit` | Restart Gerrit |
| `journalctl -u gerrit -f` | Follow live logs |
| `systemctl status postgresql-13` | PostgreSQL status |
| `psql -U gerrit -d reviewdb -h 127.0.0.1` | Connect to ReviewDb |
| `ssh -p 29418 admin@<host> gerrit version` | Gerrit version via SSH |
| `firewall-cmd --list-ports` | List open ports |

### Run specific parts with tags

```bash
ansible-playbook site.yml --tags postgresql   # re-run DB setup only
ansible-playbook site.yml --tags configure    # re-deploy config only
ansible-playbook site.yml --tags service      # restart service only
ansible-playbook site.yml --tags firewall     # update firewall rules only
```

---

## Troubleshooting

### Gerrit fails to start

```bash
journalctl -u gerrit -n 100 --no-pager
# Verify PostgreSQL is running
systemctl status postgresql-13
# Test DB connection manually
psql -U gerrit -d reviewdb -h 127.0.0.1 -W
```

### ReviewDb schema missing

```bash
# Re-run init manually as gerrit user
sudo -u gerrit java -jar /opt/gerrit/gerrit.war init --batch -d /opt/gerrit/review_site
```

### Port not reachable

```bash
firewall-cmd --list-ports
ausearch -m avc -ts recent   # SELinux denials
```

### Permission errors

```bash
chown -R gerrit:gerrit /opt/gerrit/review_site
```
