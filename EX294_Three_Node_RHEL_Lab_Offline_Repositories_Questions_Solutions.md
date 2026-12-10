# RHCE EX294 v10 — Three-Node RHEL Lab
## Fresh VirtualBox setup, offline/local repositories, practical questions and solutions

> **Lab design:** Use the three RHEL virtual machines that are already installed in VirtualBox. One VM is the Ansible control node and the other two are managed nodes. No additional VM is required.
>
> **Important:** This is a practice workbook, not a claim about the exact live EX294 exam. Task wording and package/repository details can vary by RHEL minor release, enabled repositories, and installed Ansible collections.

---

# 1. Lab architecture

| VM | Hostname | Example IP | Function |
|---|---|---:|---|
| VM 1 | `control` | `192.168.56.10` | Ansible control node |
| VM 2 | `node1` | `192.168.56.11` | Managed node |
| VM 3 | `node2` | `192.168.56.12` | Managed node |

Use your actual IP addresses if they differ. The addresses above assume a VirtualBox **Host-only Adapter** network such as `192.168.56.0/24`.

Recommended VirtualBox networking:
- Adapter 1: NAT (optional, for internet access).
- Adapter 2: Host-only Adapter (stable VM-to-VM and host-to-VM connectivity).
- Ensure all three VMs use the same host-only network.
- Do not change network settings on a working VM without recording its current configuration.

## 1.1 Confirm addresses on each VM

Run on each VM:

```bash
hostnamectl
ip -br address
ip route
```

If you use NetworkManager, identify the connection:

```bash
nmcli connection show
nmcli device status
```

Configure static IPs only if your existing addresses are not stable. Example using a connection named `Wired connection 2`:

```bash
sudo nmcli connection modify "Wired connection 2" \
  ipv4.method manual \
  ipv4.addresses 192.168.56.10/24 \
  ipv4.never-default yes

sudo nmcli connection up "Wired connection 2"
```

Use `.11` on node1 and `.12` on node2. Replace the connection name with the one shown by `nmcli`. If you need a gateway or DNS on this interface, configure those values for your network; do not copy a guessed gateway.

## 1.2 Set hostnames

Run the matching command on each VM:

```bash
# VM 1
sudo hostnamectl set-hostname control

# VM 2
sudo hostnamectl set-hostname node1

# VM 3
sudo hostnamectl set-hostname node2
```

Add name resolution on all three VMs (and optionally your Windows host):

```bash
sudo tee -a /etc/hosts >/dev/null <<'EOF'
192.168.56.10 control
192.168.56.11 node1
192.168.56.12 node2
EOF
```

If you already have entries for these names, edit `/etc/hosts` rather than adding duplicates.

Test from control:

```bash
ping -c 2 node1
ping -c 2 node2
```

---

# 2. Prepare the control and managed nodes

## 2.1 Create a common automation account

On all three VMs:

```bash
sudo useradd -m -s /bin/bash ansible
sudo passwd ansible
sudo usermod -aG wheel ansible
```

For a disposable lab, configure passwordless sudo:

```bash
echo 'ansible ALL=(ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/ansible
sudo chmod 0440 /etc/sudoers.d/ansible
sudo visudo -cf /etc/sudoers.d/ansible
```

This is a lab convenience. In production, use an approved privilege-escalation policy.

## 2.2 Configure SSH from control to managed nodes

Log in to the control VM as `ansible`:

```bash
su - ansible
ssh-keygen -t ed25519 -N '' -f ~/.ssh/id_ed25519
ssh-copy-id ansible@node1
ssh-copy-id ansible@node2
```

If `ssh-copy-id` is unavailable, append the public key manually to `~ansible/.ssh/authorized_keys` on each managed node and set permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Test:

```bash
ssh ansible@node1 'hostname'
ssh ansible@node2 'hostname'
```

Do not disable SSH host-key checking globally as a first troubleshooting step. Accept and verify the host keys for your lab nodes.

## 2.3 Firewall and SSH

On node1 and node2:

```bash
sudo systemctl enable --now sshd
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
```

If the active zone blocks SSH, allow it in the correct zone:

```bash
sudo firewall-cmd --permanent --zone=public --add-service=ssh
sudo firewall-cmd --reload
```

Use the actual active zone instead of `public` if different.

---

# 3. Install Ansible on the control node

The control node is the only machine that needs Ansible Core for this lab.

## 3.1 If the control node has repository access

On control:

```bash
sudo dnf repolist
sudo dnf install -y ansible-core
ansible --version
```

If `ansible-core` is not found, check the RHEL release, enabled repositories, and subscription entitlement before proceeding.

## 3.2 If the control node is offline

Use one of the local-repository methods in Section 4. Once a valid local repository is configured:

```bash
sudo dnf clean all
sudo dnf repolist
sudo dnf install -y ansible-core
```

If the RHEL repositories available to your subscription do not contain `ansible-core`, do not assume BaseOS/AppStream alone will provide it. Enable the correct entitled Ansible Automation Platform or Ansible repository for your environment, or use an approved offline RPM bundle with all dependencies.

---

# 4. Offline repository / localrepo preparation

This section is deliberately central to the workbook. Many exam-style tasks ask you to configure a repository before installing packages. In a disconnected lab, you need a repeatable source of RPMs and repository metadata.

There are **three useful scenarios**:

1. **Mounted RHEL DVD/ISO** — best for practicing BaseOS and AppStream repository configuration.
2. **Directory of copied RPMs** — best for a small custom local repository.
3. **Offline RPM bundle plus dependencies** — useful when a required package is not on the installation ISO, but it must be assembled correctly on a connected system.

Do not mix these methods blindly. A DVD repository is not the same thing as a directory containing a few RPM files.

## 4.1 Scenario A — Use the RHEL installation ISO as a local repository

### Step A1: Obtain and attach the ISO

Use an RHEL installation ISO that matches the major release and architecture of your VMs (for example, RHEL 9 x86_64 for a RHEL 9 lab). Attach it to the VM through:

VirtualBox → VM Settings → Storage → Optical Drive → Choose a disk file.

If the ISO is already attached, do not attach a second copy.

### Step A2: Mount the ISO

On the VM that will act as the repository host (recommended: control):

```bash
sudo mkdir -p /mnt/rheliso
sudo mount -o loop,ro /path/to/rhel-9.x-x86_64-dvd.iso /mnt/rheliso
```

If VirtualBox exposes it as an optical device, identify it first:

```bash
lsblk -f
```

Then mount the correct device read-only, for example:

```bash
sudo mount -o ro /dev/sr0 /mnt/rheliso
```

Verify repository metadata exists:

```bash
ls /mnt/rheliso
find /mnt/rheliso -maxdepth 3 -type d \( -name repodata -o -name BaseOS -o -name AppStream \)
```

Typical RHEL DVD layout:

```text
/mnt/rheliso/
├── BaseOS/
│   └── repodata/
└── AppStream/
    └── repodata/
```

### Step A3: Create repository definitions

On each VM that should consume the ISO repository, create `/etc/yum.repos.d/rhel-dvd.repo` with paths appropriate to that VM's mount point:

```ini
[BaseOS]
name=RHEL BaseOS DVD
baseurl=file:///mnt/rheliso/BaseOS/
enabled=1
gpgcheck=0

[AppStream]
name=RHEL AppStream DVD
baseurl=file:///mnt/rheliso/AppStream/
enabled=1
gpgcheck=0
```

Create it:

```bash
sudo tee /etc/yum.repos.d/rhel-dvd.repo >/dev/null <<'EOF'
[BaseOS]
name=RHEL BaseOS DVD
baseurl=file:///mnt/rheliso/BaseOS/
enabled=1
gpgcheck=0

[AppStream]
name=RHEL AppStream DVD
baseurl=file:///mnt/rheliso/AppStream/
enabled=1
gpgcheck=0
EOF
```

**Security note:** `gpgcheck=0` is shown only to keep a disposable exam-style lab from getting blocked by an unconfigured key. For a secure setup, import the matching Red Hat signing key and set `gpgcheck=1` with the correct `gpgkey=` URL. Never disable package signature verification in production.

### Step A4: Refresh and verify

```bash
sudo dnf clean all
sudo dnf makecache
sudo dnf repolist
```

Test a package that is actually present on the ISO:

```bash
sudo dnf list available | head
sudo dnf install -y httpd
```

The exact package availability depends on the ISO and enabled content.

### Step A5: Make the mount persistent

For a physical/virtual optical drive, use `/etc/fstab` only after confirming the device identifier and that the ISO will remain attached. A more reliable VirtualBox practice is to keep the ISO attached and mount it through a systemd mount or a tested fstab entry.

Example for a stable optical device:

```fstab
/dev/sr0  /mnt/rheliso  iso9660  ro,nofail  0 0
```

Test before reboot:

```bash
sudo umount /mnt/rheliso
sudo mount -a
findmnt /mnt/rheliso
```

If the ISO is not attached at boot, `nofail` prevents it from blocking boot, but the repository will be unavailable until the ISO is attached and mounted.

## 4.2 Scenario B — Share the ISO repository from control to node1 and node2 over HTTP

This is the most useful three-node arrangement when only the control VM has the ISO attached.

### Step B1: Mount the ISO on control

Complete Scenario A steps A1 and A2 on control.

### Step B2: Install and configure Apache on control

```bash
sudo dnf install -y httpd
sudo mkdir -p /var/www/html/rhel9
sudo mount --bind /mnt/rheliso /var/www/html/rhel9
sudo systemctl enable --now httpd
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

If `httpd` is not available from the mounted ISO, use the local RPM repository method in Scenario C or an approved package source. Do not assume every package is present on every ISO.

Check locally:

```bash
curl -I http://localhost/rhel9/
```

### Step B3: Allow managed nodes to reach control

From node1 and node2:

```bash
curl -I http://control/rhel9/
```

If name resolution is not configured, use the control VM's actual IP address:

```bash
curl -I http://192.168.56.10/rhel9/
```

### Step B4: Configure HTTP repository on node1 and node2

On both managed nodes:

```bash
sudo tee /etc/yum.repos.d/rhel-dvd-http.repo >/dev/null <<'EOF'
[BaseOS]
name=RHEL BaseOS via control
baseurl=http://control/rhel9/BaseOS/
enabled=1
gpgcheck=0

[AppStream]
name=RHEL AppStream via control
baseurl=http://control/rhel9/AppStream/
enabled=1
gpgcheck=0
EOF

sudo dnf clean all
sudo dnf makecache
sudo dnf repolist
```

Test:

```bash
sudo dnf install -y httpd
```

This approach avoids attaching the ISO to every managed VM. It also creates a useful repository-server exercise.

**Important:** A bind mount is not automatically persistent across reboot. Add a tested mount unit or fstab entry for the ISO and bind mount if you want the HTTP repository to survive reboot. For a temporary exam lab, remounting after reboot is acceptable if you understand why.

## 4.3 Scenario C — Create a custom local repository from copied RPMs

Use this when the task asks you to create a local repository from RPM files in a directory.

### Step C1: Create a repository directory

```bash
sudo mkdir -p /srv/localrepo
```

Copy the required RPM files into it. Example:

```bash
sudo cp /path/to/rpms/*.rpm /srv/localrepo/
```

Do not copy only the main RPM if dependencies are required. Obtain the full dependency closure from a connected RHEL system with matching release, architecture, and repositories.

### Step C2: Install createrepo_c

The `createrepo_c` utility is needed to generate repository metadata. Install it from an available entitled repository or from a prepared RPM bundle with dependencies:

```bash
sudo dnf install -y createrepo_c
```

If the machine is fully offline, this command works only if the configured local source contains `createrepo_c` and all dependencies. If it does not, prepare that RPM bundle on a connected system first.

### Step C3: Generate metadata

```bash
sudo createrepo_c /srv/localrepo
```

Verify:

```bash
ls -l /srv/localrepo/repodata/
```

### Step C4: Define the repository

```bash
sudo tee /etc/yum.repos.d/localrepo.repo >/dev/null <<'EOF'
[localrepo]
name=Custom Local RPM Repository
baseurl=file:///srv/localrepo/
enabled=1
gpgcheck=0
EOF
```

Refresh and verify:

```bash
sudo dnf clean all
sudo dnf makecache
sudo dnf repolist
```

Install a package that exists in the directory:

```bash
sudo dnf install -y <package-name>
```

Replace `<package-name>` with a real package in the repository. Do not type the angle-bracket placeholder literally.

### Step C5: Update metadata after adding RPMs

Whenever you add or remove RPM files:

```bash
sudo createrepo_c --update /srv/localrepo
sudo dnf clean metadata
sudo dnf makecache
```

## 4.4 Scenario D — Prepare an offline RPM bundle on a connected RHEL system

This is the right approach when the package required by a question is not on the installation ISO.

On a connected system that matches the target RHEL major/minor release and architecture:

```bash
sudo dnf install -y dnf-plugins-core createrepo_c
mkdir -p ~/offline-bundle/rpms
```

Use `dnf download` with dependency resolution if the plugin is available:

```bash
dnf download --resolve --alldeps \
  --destdir ~/offline-bundle/rpms \
  <package-name>
```

Some environments use a different plugin package or command availability. Confirm with:

```bash
dnf download --help
```

Copy the entire `rpms` directory to the offline repository host, then generate metadata:

```bash
createrepo_c ~/offline-bundle/rpms
```

On the offline target, expose the directory and configure a `file://` or HTTP repository pointing to it.

**Do not assume a single RPM is enough.** The bundle must include all dependencies not already installed or available from another enabled repository. Keep package source and target compatible by RHEL release, architecture, and module stream where relevant.

## 4.5 Repository troubleshooting checklist

```bash
cat /etc/redhat-release
uname -m
sudo dnf repolist -v
sudo dnf clean all
sudo dnf makecache
findmnt /mnt/rheliso
ls -l /mnt/rheliso/BaseOS/repodata/
curl -I http://control/rhel9/
```

Common causes:
- ISO not attached or mounted.
- Incorrect `baseurl` path (trailing slash and directory case matter).
- Repository metadata missing.
- RHEL release or architecture mismatch.
- HTTP blocked by firewall or Apache not running.
- A package is not included in the ISO.
- Missing dependencies in a custom RPM repository.
- `createrepo_c` itself is unavailable offline.
- Repository definitions point to the wrong host or mount point.

---

# 5. Ansible project layout

On control, as `ansible`:

```bash
mkdir -p ~/ex294-lab/{inventory,playbooks,roles,group_vars,host_vars,files,templates,vars}
cd ~/ex294-lab
```

Create `ansible.cfg`:

```ini
[defaults]
inventory = ./inventory/hosts
remote_user = ansible
roles_path = ./roles:/usr/share/ansible/roles
host_key_checking = True
retry_files_enabled = False
forks = 10
interpreter_python = auto_silent

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

Create `inventory/hosts`:

```ini
[control]
control ansible_connection=local

[dev]
node1

[test]
node2

[webservers]
node1 node2

[rhel]
node1
node2

[managed:children]
dev
test
```

Create `group_vars/all.yml`:

```yaml
---
lab_admin_group: wheel
web_package: httpd
web_service: httpd
web_root: /var/www/html
```

Verify:

```bash
ansible-inventory --graph
ansible all -m ping
ansible managed -m command -a 'hostname'
```

If the ping fails, verify SSH, user, sudo, DNS/hosts, and Python availability on the managed nodes.

---

# 6. Collections and roles

Create `requirements.yml`:

```yaml
---
collections:
  - name: ansible.posix
  - name: community.general
  - name: redhat.rhel_system_roles
```

Install from an online source if available:

```bash
ansible-galaxy collection install -r requirements.yml
```

For a disconnected lab, download collections on a connected machine and transfer the collection tarballs or use a private Automation Hub/mirror. Install a local collection tarball:

```bash
ansible-galaxy collection install /path/to/collection-name-version.tar.gz
```

Check the exact collection name/version and compatibility before the exam. RHEL system roles may be supplied through subscription content or a separately available package; do not assume `redhat.rhel_system_roles` can be installed from every public Galaxy configuration.

Check installed content:

```bash
ansible-galaxy collection list
ansible-galaxy role list
```

---

# 7. Practical questions and solutions

Each task is designed for the two managed nodes. Run playbooks from `~/ex294-lab`.

## Question 1 — Configure inventory and validate connectivity

**Task:** Create groups `dev`, `test`, and `webservers`. Put node1 in `dev` and `webservers`; put node2 in `test` and `webservers`. Verify connectivity.

**Solution:** Use the inventory in Section 5.

```bash
ansible-inventory --graph
ansible all -m ping
```

## Question 2 — Configure BaseOS and AppStream from an ISO

**Task:** Attach a matching RHEL DVD ISO to control, mount it at `/mnt/rheliso`, and configure BaseOS and AppStream repositories.

**Solution:** Follow Section 4.1. Verify:

```bash
dnf repolist
dnf makecache
```

## Question 3 — Configure a central HTTP repository

**Task:** Serve the mounted ISO from control over HTTP. Configure node1 and node2 to use it.

**Solution:** Follow Section 4.2. Verify from each managed node:

```bash
curl -I http://control/rhel9/
dnf repolist
dnf makecache
```

## Question 4 — Create a custom repository from RPM files

**Task:** Create `/srv/localrepo`, copy a package and its required dependencies, generate metadata, and configure a repository named `localrepo`.

**Solution:** Follow Section 4.3. The key commands are:

```bash
createrepo_c /srv/localrepo
```

Repository definition:

```ini
[localrepo]
name=Custom Local RPM Repository
baseurl=file:///srv/localrepo/
enabled=1
gpgcheck=0
```

## Question 5 — Install packages by group

**Task:** Install `httpd` on webservers and `tree` on dev nodes.

Create `playbooks/packages.yml`:

```yaml
---
- name: Install web server package
  hosts: webservers
  become: true
  tasks:
    - name: Install httpd
      ansible.builtin.dnf:
        name: httpd
        state: present

- name: Install tree on development nodes
  hosts: dev
  become: true
  tasks:
    - name: Install tree
      ansible.builtin.dnf:
        name: tree
        state: present
```

Run:

```bash
ansible-playbook playbooks/packages.yml
```

If the lab is offline, ensure the configured repositories contain the packages and dependencies first.

## Question 6 — Start and enable Apache

**Task:** Install Apache on both managed nodes and ensure it is enabled and running.

Create `playbooks/apache.yml`:

```yaml
---
- name: Configure Apache
  hosts: webservers
  become: true
  tasks:
    - name: Install Apache
      ansible.builtin.dnf:
        name: httpd
        state: present

    - name: Enable and start Apache
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true

    - name: Allow HTTP through firewalld
      ansible.posix.firewalld:
        service: http
        permanent: true
        immediate: true
        state: enabled
```

Run:

```bash
ansible-playbook playbooks/apache.yml
```

If firewalld is not installed or active, handle that as a separate prerequisite task.

## Question 7 — Deploy a custom index page using a template

**Task:** Create an index page showing the managed node's hostname and environment.

Create `templates/index.html.j2`:

```html
<html>
  <body>
    <h1>RHCE Practice Lab</h1>
    <p>Host: {{ inventory_hostname }}</p>
    <p>Environment: {{ lab_environment }}</p>
  </body>
</html>
```

Create `group_vars/dev.yml`:

```yaml
---
lab_environment: development
```

Create `group_vars/test.yml`:

```yaml
---
lab_environment: testing
```

Create `playbooks/web-content.yml`:

```yaml
---
- name: Deploy web content
  hosts: webservers
  become: true
  tasks:
    - name: Deploy index page
      ansible.builtin.template:
        src: ../templates/index.html.j2
        dest: /var/www/html/index.html
        owner: root
        group: root
        mode: '0644'
```

Run:

```bash
ansible-playbook playbooks/web-content.yml
```

## Question 8 — Create users from variables

**Task:** Create users from a variable list and add them to the wheel group.

Create `vars/users.yml`:

```yaml
---
lab_users:
  - name: devuser
    groups: wheel
  - name: testuser
    groups: wheel
```

Create `playbooks/users.yml`:

```yaml
---
- name: Create lab users
  hosts: managed
  become: true
  vars_files:
    - ../vars/users.yml
  tasks:
    - name: Create users
      ansible.builtin.user:
        name: "{{ item.name }}"
        groups: "{{ item.groups }}"
        append: true
        state: present
      loop: "{{ lab_users }}"
```

Run:

```bash
ansible-playbook playbooks/users.yml
```

For exam-style password tasks, use a precomputed SHA-512 hash or Ansible Vault to protect the plaintext. Do not store plaintext passwords in an unencrypted vars file.

## Question 9 — Encrypt variables with Ansible Vault

**Task:** Create an encrypted variable file containing a secret value and use it in a playbook.

```bash
ansible-vault create vars/secret.yml
```

Enter:

```yaml
---
vault_message: "This value is protected by Ansible Vault"
```

Create `playbooks/vault-test.yml`:

```yaml
---
- name: Read encrypted variable
  hosts: managed
  vars_files:
    - ../vars/secret.yml
  tasks:
    - name: Display the protected value
      ansible.builtin.debug:
        var: vault_message
```

Run:

```bash
ansible-playbook playbooks/vault-test.yml --ask-vault-pass
```

Practise `ansible-vault edit`, `view`, `encrypt`, `decrypt`, and `rekey`.

## Question 10 — Create a Jinja2 hosts report

**Task:** Generate `/etc/lab-hosts-report` on each managed node containing its hostname and all managed hosts' addresses.

Create `templates/hosts-report.j2`:

```jinja2
This host: {{ inventory_hostname }}
{% for host in groups['managed'] %}
{{ host }} {{ hostvars[host]['ansible_host'] | default(hostvars[host]['inventory_hostname'] | default(host)) }}
{% endfor %}
```

For this template, set explicit `ansible_host` values in inventory if your inventory names do not resolve through `/etc/hosts`.

Create `playbooks/hosts-report.yml`:

```yaml
---
- name: Deploy hosts report
  hosts: managed
  become: true
  tasks:
    - name: Gather facts
      ansible.builtin.setup:

    - name: Create report
      ansible.builtin.template:
        src: ../templates/hosts-report.j2
        dest: /etc/lab-hosts-report
        owner: root
        group: root
        mode: '0644'
```

Run:

```bash
ansible-playbook playbooks/hosts-report.yml
```

## Question 11 — Schedule a cron job

**Task:** Add a cron job on node1 that writes the date to `/var/log/lab-cron.log` every five minutes.

Create `playbooks/cron.yml`:

```yaml
---
- name: Configure cron
  hosts: dev
  become: true
  tasks:
    - name: Create cron job
      ansible.builtin.cron:
        name: "RHCE lab timestamp"
        minute: "*/5"
        user: root
        job: "/usr/bin/date >> /var/log/lab-cron.log 2>&1"
        state: present
```

Run:

```bash
ansible-playbook playbooks/cron.yml
```

Verify:

```bash
crontab -l
```

## Question 12 — Create a shared directory with setgid

**Task:** Create `/srv/project` owned by root and group wheel, with setgid and group write permissions.

Create `playbooks/shared-dir.yml`:

```yaml
---
- name: Configure shared directory
  hosts: managed
  become: true
  tasks:
    - name: Create shared directory
      ansible.builtin.file:
        path: /srv/project
        state: directory
        owner: root
        group: wheel
        mode: '2775'
```

Verify:

```bash
stat -c '%A %a %U %G %n' /srv/project
```

## Question 13 — Configure time synchronization

**Task:** Use the RHEL system role for time synchronization if it is installed.

Check:

```bash
ansible-galaxy collection list
ansible-doc -t role redhat.rhel_system_roles.timesync
```

A common role pattern is:

```yaml
---
- name: Configure time synchronization
  hosts: managed
  become: true
  vars:
    timesync_ntp_servers:
      - hostname: time.example.invalid
        iburst: true
  roles:
    - redhat.rhel_system_roles.timesync
```

**Adaptation required:** `time.example.invalid` is a non-routable placeholder. Replace it with an NTP server reachable in your lab. Confirm the installed role's variable names and supported providers using `ansible-doc`; role interfaces can differ by release.

## Question 14 — Configure SELinux with a persistent file context

**Task:** Ensure SELinux is enforcing and label `/webdata` as Apache content.

Create `playbooks/selinux-webdata.yml`:

```yaml
---
- name: Configure SELinux content context
  hosts: webservers
  become: true
  tasks:
    - name: Ensure SELinux is enforcing
      ansible.posix.selinux:
        policy: targeted
        state: enforcing

    - name: Create web data directory
      ansible.builtin.file:
        path: /webdata
        state: directory
        owner: root
        group: root
        mode: '0755'

    - name: Set persistent SELinux file context
      community.general.sefcontext:
        target: '/webdata(/.*)?'
        setype: httpd_sys_content_t
        state: present

    - name: Apply SELinux file context
      ansible.builtin.command:
        cmd: restorecon -Rv /webdata
      changed_when: false
```

Run only after confirming the required collections are installed. Verify:

```bash
getenforce
ls -Zd /webdata
```

## Question 15 — Create an LVM logical volume

**Task:** On node2, use a spare disk to create a volume group `vgdata`, logical volume `lvdata` of 500 MiB, filesystem XFS, mounted persistently at `/data`.

**Safety:** First identify the spare disk. Never assume `/dev/sdb` is unused.

On node2:

```bash
lsblk -f
sudo pvs
sudo vgs
sudo lvs
```

For practice, add a second virtual disk to node2 through VirtualBox before running the task. Suppose the verified empty disk is `/dev/sdb`.

Create `playbooks/lvm.yml`:

```yaml
---
- name: Create LVM data volume
  hosts: test
  become: true
  tasks:
    - name: Create volume group
      community.general.lvg:
        vg: vgdata
        pvs: /dev/sdb
        state: present

    - name: Create logical volume
      community.general.lvol:
        vg: vgdata
        lv: lvdata
        size: 500m
        state: present

    - name: Create XFS filesystem
      community.general.filesystem:
        fstype: xfs
        dev: /dev/vgdata/lvdata

    - name: Create mount point
      ansible.builtin.file:
        path: /data
        state: directory
        mode: '0755'

    - name: Mount filesystem persistently
      ansible.posix.mount:
        path: /data
        src: /dev/vgdata/lvdata
        fstype: xfs
        opts: defaults
        state: mounted
```

Run:

```bash
ansible-playbook playbooks/lvm.yml
```

Verify:

```bash
lsblk -f
pvs
vgs
lvs
findmnt /data
```

**Do not run against a disk containing data.** If `community.general` is unavailable, use the built-in `lvg`/`lvol` modules from the installed collection if available, or install the required collection before the exercise.

## Question 16 — Create a partition and mount it

**Task:** On node1, use a verified spare disk to create a 1 GiB partition, format it XFS, and mount it at `/archive`.

Add a spare virtual disk to node1 and identify it:

```bash
lsblk -f
```

Assume only after verification that the empty disk is `/dev/sdb`.

Create `playbooks/partition.yml`:

```yaml
---
- name: Partition and mount archive disk
  hosts: dev
  become: true
  tasks:
    - name: Create partition
      community.general.parted:
        device: /dev/sdb
        number: 1
        state: present
        part_start: 1MiB
        part_end: 1025MiB
        label: gpt

    - name: Create XFS filesystem
      community.general.filesystem:
        fstype: xfs
        dev: /dev/sdb1

    - name: Create mount point
      ansible.builtin.file:
        path: /archive
        state: directory

    - name: Mount archive filesystem persistently
      ansible.posix.mount:
        path: /archive
        src: /dev/sdb1
        fstype: xfs
        opts: defaults
        state: mounted
```

Verify:

```bash
lsblk -f
findmnt /archive
```

This is destructive to the selected disk. Confirm the disk identity before running. For repeatable practice, use a newly added blank VirtualBox disk.

## Question 17 — Build a role for Apache

**Task:** Create a role named `web` that installs Apache, deploys a template, and starts the service.

Create the role skeleton:

```bash
ansible-galaxy role init roles/web
```

Edit `roles/web/tasks/main.yml`:

```yaml
---
- name: Install Apache
  ansible.builtin.dnf:
    name: httpd
    state: present

- name: Deploy index page
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
    owner: root
    group: root
    mode: '0644'
  notify: Restart Apache

- name: Enable and start Apache
  ansible.builtin.service:
    name: httpd
    state: started
    enabled: true
```

Create `roles/web/templates/index.html.j2`:

```html
<h1>Managed by Ansible</h1>
<p>Server: {{ inventory_hostname }}</p>
```

Create `roles/web/handlers/main.yml`:

```yaml
---
- name: Restart Apache
  ansible.builtin.service:
    name: httpd
    state: restarted
```

Create `playbooks/use-web-role.yml`:

```yaml
---
- name: Apply web role
  hosts: webservers
  become: true
  roles:
    - web
```

Run:

```bash
ansible-playbook playbooks/use-web-role.yml
```

## Question 18 — Use a rescue block for a controlled failure

**Task:** Demonstrate `block`, `rescue`, and `always` while recording a failed validation without stopping the remaining play.

Create `playbooks/rescue.yml`:

```yaml
---
- name: Demonstrate block rescue and always
  hosts: managed
  become: true
  tasks:
    - name: Validate a deliberately missing lab file
      block:
        - name: Check required file
          ansible.builtin.stat:
            path: /etc/rhce-lab-required
          register: required_file

        - name: Fail if required file is absent
          ansible.builtin.fail:
            msg: "Required lab file is missing"
          when: not required_file.stat.exists

      rescue:
        - name: Record validation failure
          ansible.builtin.copy:
            dest: /var/tmp/rhce-validation.txt
            content: "Validation failed; rescue completed.\n"
            owner: root
            group: root
            mode: '0644'

      always:
        - name: Report that validation sequence finished
          ansible.builtin.debug:
            msg: "Validation block finished on {{ inventory_hostname }}"
```

A successful rescue marks the block as recovered for play continuation, but it does not mean the original validation passed. Preserve the failure evidence in a file or fact if the workflow needs to distinguish recovered failure from true success.

## Question 19 — Create a hardware report

**Task:** Gather facts and create `/var/tmp/hardware-report.txt` with hostname, distribution, memory, and processor count.

Create `templates/hardware-report.j2`:

```jinja2
Hostname: {{ ansible_facts.hostname }}
Distribution: {{ ansible_facts.distribution }} {{ ansible_facts.distribution_version }}
Memory MB: {{ ansible_facts.memtotal_mb }}
CPU count: {{ ansible_facts.processor_vcpus | default('unknown') }}
```

Create `playbooks/hardware-report.yml`:

```yaml
---
- name: Generate hardware report
  hosts: managed
  become: true
  gather_facts: true
  tasks:
    - name: Write report
      ansible.builtin.template:
        src: ../templates/hardware-report.j2
        dest: /var/tmp/hardware-report.txt
        owner: root
        group: root
        mode: '0644'
```

Run and verify:

```bash
ansible-playbook playbooks/hardware-report.yml
ansible managed -m command -a 'cat /var/tmp/hardware-report.txt'
```

## Question 20 — Configure group-specific `/etc/issue`

**Task:** Set different login banners for dev and test nodes.

Create `group_vars/dev.yml`:

```yaml
---
issue_text: "Development system. Authorized access only."
```

Create `group_vars/test.yml`:

```yaml
---
issue_text: "Testing system. Authorized access only."
```

Create `playbooks/issue.yml`:

```yaml
---
- name: Configure login banner
  hosts: managed
  become: true
  tasks:
    - name: Set issue file
      ansible.builtin.copy:
        content: "{{ issue_text }}\n"
        dest: /etc/issue
        owner: root
        group: root
        mode: '0644'
```

Run:

```bash
ansible-playbook playbooks/issue.yml
```

## Question 21 — Verify services and configuration after reboot

**Task:** Reboot managed nodes and verify Apache and the `/data` or `/archive` mount where configured.

Reboot one node at a time:

```bash
ansible node1 -b -m reboot
ansible node2 -b -m reboot
```

Then:

```bash
ansible managed -m ping
ansible webservers -b -m command -a 'systemctl is-enabled httpd'
ansible webservers -b -m command -a 'systemctl is-active httpd'
ansible managed -b -m command -a 'findmnt'
```

Only verify mounts on the host where the storage task was performed.

---

# 8. Offline repository automation playbook

This is an additional integrated exercise: configure a repository on managed nodes using a repository server hosted on control.

**Prerequisites:**
- Control serves the RHEL ISO under `http://control/rhel9/`.
- Node1 and node2 can resolve and reach `control`.
- Repository path matches the actual ISO layout.
- HTTP is allowed through the control VM firewall.

Create `playbooks/configure-http-repo.yml`:

```yaml
---
- name: Configure RHEL DVD repositories from control
  hosts: managed
  become: true
  tasks:
    - name: Configure BaseOS and AppStream repositories
      ansible.builtin.yum_repository:
        file: rhel-dvd-http
        name: "{{ item.name }}"
        description: "{{ item.description }}"
        baseurl: "{{ item.baseurl }}"
        enabled: true
        gpgcheck: false
      loop:
        - name: BaseOS
          description: RHEL BaseOS served by control
          baseurl: http://control/rhel9/BaseOS/
        - name: AppStream
          description: RHEL AppStream served by control
          baseurl: http://control/rhel9/AppStream/

    - name: Refresh DNF metadata
      ansible.builtin.command:
        cmd: dnf makecache
      changed_when: false
```

Run:

```bash
ansible-playbook playbooks/configure-http-repo.yml
ansible managed -b -m command -a 'dnf repolist'
```

If your RHEL release's `yum_repository` module does not accept one of these parameters, check its installed documentation:

```bash
ansible-doc ansible.builtin.yum_repository
```

For secure environments, configure the correct signing key and enable GPG checking instead of using `gpgcheck: false`.

---

# 9. Suggested four-hour mock exam

| Time | Exercise |
|---:|---|
| 0–20 min | Inventory, SSH, Ansible configuration |
| 20–45 min | Configure local or HTTP repositories |
| 45–70 min | Package installation and service management |
| 70–100 min | Variables, templates, handlers |
| 100–130 min | Roles and collection use |
| 130–155 min | Vault and user management |
| 155–185 min | Storage: partition, filesystem, LVM, mount |
| 185–210 min | SELinux, cron, permissions |
| 210–230 min | Facts, reports, validation |
| 230–240 min | Re-run playbooks and verify persistence |

Use the actual exam duration and rules published for your exam booking; this is a self-practice schedule only.

---

# 10. Lab reset and safety

Before destructive exercises:
1. Shut down the VM.
2. Take a VirtualBox snapshot.
3. Add a separate virtual disk for storage tasks.
4. Boot and identify the disk with `lsblk -f`.
5. Confirm the target disk has no data you need.
6. Run the playbook against only the intended host.
7. Verify filesystem, mount, and persistence.

Useful commands:

```bash
lsblk -f
blkid
findmnt
pvs
vgs
lvs
df -hT
getenforce
systemctl status sshd
dnf repolist -v
ansible-inventory --graph
ansible all -m ping
```

Do not use a production or work VM for destructive LVM/partition practice.

---

# 11. Troubleshooting quick reference

| Symptom | First checks |
|---|---|
| `No package ... available` | `dnf repolist -v`; check package exists in ISO/repository |
| `Failed to download metadata` | Mount, `baseurl`, `repodata`, DNS, firewall, HTTP |
| `createrepo_c: command not found` | Install tool from an available source or prepare its offline dependency bundle |
| SSH unreachable | `ip -br a`, `/etc/hosts`, `sshd`, firewall, VirtualBox adapter |
| Ansible Python error | `python3 --version`; set `ansible_python_interpreter` if needed |
| `sudo` asks for password | Check `/etc/sudoers.d/ansible` and `visudo -c` |
| Collection/module not found | `ansible-galaxy collection list`; `ansible-doc <module>` |
| Role variable not accepted | Read installed role documentation and defaults |
| LVM task fails | Verify free disk, PV/VG/LV state, and target device |
| SELinux blocks content | `getenforce`, `ls -Z`, `ausearch`, persistent `semanage fcontext` |

---

# 12. Final readiness checklist

- [ ] Three RHEL VMs communicate over the same VirtualBox network.
- [ ] Control can SSH to node1 and node2 without an interactive password.
- [ ] Ansible Core is installed on control.
- [ ] Inventory groups and host variables are correct.
- [ ] `ansible all -m ping` succeeds.
- [ ] A DVD ISO repository works.
- [ ] A central HTTP repository works from both managed nodes.
- [ ] A custom repository can be generated with `createrepo_c`.
- [ ] Package installation works without internet when the package and dependencies are present locally.
- [ ] Playbooks use variables, templates, handlers, loops, and conditionals.
- [ ] A role can be created and applied.
- [ ] Vault create/edit/view/rekey operations work.
- [ ] User/group and cron tasks work.
- [ ] SELinux and firewall tasks work.
- [ ] LVM, filesystem, mount, and reboot persistence are verified on a disposable disk.
- [ ] You can troubleshoot repository, SSH, collection, and storage failures.

## Recommended order

Start with Sections 1–5 and do not move to the question set until `ansible all -m ping` succeeds. Then complete Questions 2–5 to validate your offline package source before practising the remaining automation tasks.
