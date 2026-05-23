# Gerrit Code Review – Ansible Playbooks for RHEL 7.9

This repository contains two independent Ansible playbooks for installing [Gerrit Code Review](https://www.gerritcodereview.com/) on **Red Hat Enterprise Linux 7.9**.

---

## Repository Structure

```
sow/
├── README.md          ← you are here
├── Gerrit2/           ← Gerrit 2.16.28  |  PostgreSQL 13 (ReviewDb)
└── Gerrit3/           ← Gerrit 3.8.4    |  NoteDb (no SQL database)
```

---

## Which folder should I use?

| | Gerrit2 | Gerrit3 |
|---|---|---|
| Gerrit version | 2.16.28 | 3.8.4 |
| Database | PostgreSQL 13 (ReviewDb) | NoteDb (Git-native) |
| SQL database required | Yes | No |
| Latest stable | No (EOL line) | Yes |
| Use when | You need a SQL-backed database | Standard / recommended setup |

---

## Gerrit2 – Gerrit 2.16.28 + PostgreSQL

**Path:** `Gerrit2/`  
**Full documentation:** [Gerrit2/README.md](Gerrit2/README.md)

Installs Gerrit 2.16.28 backed by **PostgreSQL 13** as the ReviewDb storage engine.
Gerrit 2.16.x is the **last release line** with PostgreSQL support — Gerrit 3.x removed it entirely.

### What gets installed

| Component | Version |
|---|---|
| Gerrit | 2.16.28 |
| Java | OpenJDK 11 |
| PostgreSQL | 13 (PGDG repo) |
| Database | `reviewdb` |

### Quick start

```bash
cd Gerrit2
ansible-galaxy collection install -r requirements.yml
# Edit inventory – set your server IP
vi inventory
ansible-playbook site.yml -e gerrit_db_password='YourSecret!'
```

---

## Gerrit3 – Gerrit 3.8.4 + NoteDb

**Path:** `Gerrit3/`  
**Full documentation:** [Gerrit3/README.md](Gerrit3/README.md)

Installs Gerrit 3.8.4 using **NoteDb** — Gerrit's native Git-backed storage.
No external database is required. NoteDb is the only supported backend in Gerrit 3.x.

### What gets installed

| Component | Version |
|---|---|
| Gerrit | 3.8.4 |
| Java | OpenJDK 11 |
| Database | NoteDb (built-in, no SQL) |

### Quick start

```bash
cd Gerrit3
ansible-galaxy collection install -r requirements.yml
# Edit inventory – set your server IP
vi inventory
ansible-playbook site.yml
```

---

## Common Prerequisites

Both playbooks require the following on the **Ansible control node**:

```bash
# Install Ansible
pip3 install --user ansible

# Verify
ansible --version   # must be >= 2.12
```

On the **RHEL 7.9 target host**:

- SSH enabled and accessible
- A user with passwordless `sudo`
- Python 3 installed (`yum install python3`)
- Internet access to download packages and Gerrit WAR

### Set up the target user

```bash
# On the target host as root
echo "ansible ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/ansible
chmod 440 /etc/sudoers.d/ansible
```

### Set up SSH key authentication

```bash
ssh-keygen -t ed25519 -f ~/.ssh/ansible_key
ssh-copy-id -i ~/.ssh/ansible_key.pub ansible@<SERVER_IP>
```

---

## Default Ports

| Service | Port | Protocol |
|---|---|---|
| Gerrit Web UI | 8080 | TCP |
| Gerrit SSH | 29418 | TCP |
| PostgreSQL (Gerrit2 only) | 5432 | TCP (localhost only) |

Both ports `8080` and `29418` are opened automatically in **firewalld**.
