 # RHCE EX294 Practice Workbook — Three-Node Lab

Screenshot-based questions and worked solutions adapted to your existing VirtualBox lab: one control node and two managed nodes. The supplied screenshots cover Tasks 2–18; Task 1 was not supplied and is not invented.

## Lab topology

| VM | Hostname | Example IP | Role |
|---|---|---|---|
| RHEL-01 | control | 192.168.56.10 | Ansible control, Git, Apache artifact/repository server |
| RHEL-02 | node1 | 192.168.56.11 | Managed node |
| RHEL-03 | node2 | 192.168.56.12 | Managed node |

Replace these example IPs with your actual VirtualBox host-only IPs. Use the same RHEL major version on all nodes where possible. The exam's node1–node5 topology cannot be reproduced literally with only two managed nodes. For multi-host tasks, use node1/node2 as practice targets or add temporary VMs.

## 1. Initial lab preparation

Set hostnames on the respective VMs:

```bash
sudo hostnamectl set-hostname control   # on control
sudo hostnamectl set-hostname node1     # on node1
sudo hostnamectl set-hostname node2     # on node2
sudo systemctl enable --now sshd
```

Add name resolution on all three:

```bash
sudo tee -a /etc/hosts <<'EOF'
192.168.56.10 control
192.168.56.11 node1
192.168.56.12 node2
EOF
```

On control, install tools using your local repository:

```bash
sudo dnf install -y ansible-core git curl httpd
ansible --version
```

Create project:

```bash
mkdir -p ~/ansible/{inventory,group_vars,host_vars,playbooks,roles,collections,files,templates}
cd ~/ansible
```

`~/ansible/ansible.cfg`:

```ini
[defaults]
inventory = ./inventory/hosts
remote_user = student
roles_path = ./roles:/usr/share/ansible/roles
collections_path = ./collections:~/.ansible/collections:/usr/share/ansible/collections
host_key_checking = False

[privilege_escalation]
become = True
become_method = sudo
become_user = root
```

`~/ansible/inventory/hosts`:

```ini
[dev]
node1

[test]
node2

[managed]
node1
node2

[webservers]
node1
node2
```

Set up SSH from control:

```bash
ssh-keygen -t ed25519
ssh-copy-id student@node1
ssh-copy-id student@node2
```

Validate:

```bash
ansible-inventory --graph
ansible all -m ping
ansible-config dump --only-changed
```

Create an optional local HTTP artifact server on control:

```bash
sudo mkdir -p /var/www/html/files
sudo systemctl enable --now httpd
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

Place practice archives/templates under `/var/www/html/files/`. The exam URLs such as `http://localhost/files/balancer.tgz` refer to artifacts supplied by the exam. They are not automatically present in your lab.

Initialise Git:

```bash
cd ~/ansible
git init
git config user.name "RHCE Student"
git config user.email "student@example.invalid"
# Add your actual remote if available:
git remote add origin <YOUR_GIT_REMOTE_URL>
```

---

# Screenshot tasks and solutions

## Task 1
Not present in the supplied screenshots. No question or solution is fabricated.

## Task 2 — Install and configure Ansible on the control node

The screenshot asks for inventory groups `dev`, `test`, `prod`, `balancers`, and `webservers` where `prod` is a child of `webservers`, plus configuration paths and Git submission.

With two managed nodes, use this practice inventory:

```ini
[dev]
node1

[test]
node2

[prod]
node1
node2

[balancers]
control ansible_connection=local

[webservers:children]
prod

[managed]
node1
node2
```

`ansible.cfg`:

```ini
[defaults]
remote_user = student
inventory = /home/student/ansible/inventory
roles_path = /home/student/ansible/roles:/usr/share/ansible/roles
collections_path = /home/student/ansible/collections:/home/student/.ansible/collections:/usr/share/ansible/collections

[privilege_escalation]
become = True
become_method = sudo
become_user = root
```

Check the accepted collections setting on your Ansible version:

```bash
ansible-config list | grep -i COLLECTIONS_PATH
```

Verify and commit:

```bash
ansible-inventory --graph
ansible all -m ping
ansible-config dump --only-changed
git add ansible.cfg inventory
git commit -m "Configure Ansible and static inventory"
git push
```

The screenshot's five separate hosts are not all represented by this small lab; node1/node2 are reused for group exercises.

## Task 3 — Configure BaseOS and AppStream repositories

The exam asks for `repo.yml`, a GPG key import, and enabled `baseos-internal` and `appstream-internal` repositories. In your lab, control serves the ISO over HTTP and the playbook configures node1/node2. Adjust the URL to the actual ISO mount and RHEL version.

```yaml
---
- name: Configure local RHEL repositories
  hosts: managed
  become: true
  tasks:
    - name: Import Red Hat release key
      ansible.builtin.rpm_key:
        key: http://control/rhel10.0/x86_64/dvd/RPM-GPG-KEY-redhat-release
        state: present

    - name: Configure BaseOS
      ansible.builtin.yum_repository:
        name: baseos-internal
        description: Baseos Description
        baseurl: http://control/rhel10.0/x86_64/dvd/BaseOS
        enabled: true
        gpgcheck: true
        gpgkey: http://control/rhel10.0/x86_64/dvd/RPM-GPG-KEY-redhat-release
        state: present

    - name: Configure AppStream
      ansible.builtin.yum_repository:
        name: appstream-internal
        description: App Description
        baseurl: http://control/rhel10.0/x86_64/dvd/AppStream
        enabled: true
        gpgcheck: true
        gpgkey: http://control/rhel10.0/x86_64/dvd/RPM-GPG-KEY-redhat-release
        state: present
```

In the exam, use the exact provided URLs (`content.example.com`). In your lab, verify that `http://control/.../repodata/repomd.xml` is reachable. Do not turn off GPG checking to work around an incorrect key or URL.

```bash
ansible-playbook repo.yml
ansible managed -b -m command -a "dnf repolist"
git add repo.yml
git commit -m "Configure BaseOS and AppStream repositories"
git push
```

## Task 4 — Download roles using requirements.yml

Create `roles/requirements.yml`:

```yaml
---
- name: balancer
  src: http://control/files/balancer.tgz

- name: phpinfo
  src: http://control/files/phpinfo.tgz
```

Install and verify:

```bash
ansible-galaxy role install -r roles/requirements.yml -p roles
ansible-galaxy role list -p roles
```

The screenshot's URLs are `http://localhost/files/balancer.tgz` and `http://localhost/files/phpinfo.tgz`. In the lab, stage equivalent archives in control's Apache `/var/www/html/files/`. The screenshots do not contain the role archive contents.

```bash
git add roles/requirements.yml
git commit -m "Add role requirements"
git push
```

## Task 4 — Practical lab walkthrough: test in your three-node environment

The exam supplies `balancer.tgz` and `phpinfo.tgz`. Your practice lab may not contain those archives. This exercise creates two harmless sample roles, packages them as `.tgz` files, serves them over HTTP from the Ansible control node, and installs them with the same `requirements.yml` workflow. It tests role download and installation; it does not implement a real load balancer or PHP application.

### A. Confirm the control node and project

Run these commands on your Ansible control node:

```bash
hostname
ansible --version
ansible-galaxy --version
cd ~/ansible_project
pwd
```

Use your actual project directory if it is not `~/ansible_project`.

### B. Create two sample roles

```bash
mkdir -p /tmp/task4-build
ansible-galaxy role init /tmp/task4-build/balancer
ansible-galaxy role init /tmp/task4-build/phpinfo
```

Replace their task files with harmless debug tasks:

```bash
cat > /tmp/task4-build/balancer/tasks/main.yml <<'EOF'
---
- name: Confirm balancer role runs
  ansible.builtin.debug:
    msg: "Balancer role is installed and accessible"
EOF

cat > /tmp/task4-build/phpinfo/tasks/main.yml <<'EOF'
---
- name: Confirm phpinfo role runs
  ansible.builtin.debug:
    msg: "PHPInfo role is installed and accessible"
EOF
```

### C. Package the roles

```bash
sudo mkdir -p /var/www/html/files
sudo tar -czf /var/www/html/files/balancer.tgz -C /tmp/task4-build/balancer .
sudo tar -czf /var/www/html/files/phpinfo.tgz -C /tmp/task4-build/phpinfo .
sudo ls -lh /var/www/html/files/
```

You should see both archives. The archive must contain role files such as `tasks/`, `defaults/`, and `meta/` at its top level, not inside an extra enclosing directory.

### D. Serve the archives over HTTP

For a quick lab test, start a temporary HTTP server on the control node and keep it running in a separate terminal:

```bash
python3 -m http.server 8000 --directory /var/www/html --bind 0.0.0.0
```

From another terminal on the control node, test the URLs:

```bash
curl -I http://localhost:8000/files/balancer.tgz
curl -I http://localhost:8000/files/phpinfo.tgz
```

Both should return `HTTP 200 OK`. If the HTTP server is on another machine, use that machine's reachable IP or hostname instead of `localhost`. Allow TCP/8000 through the firewall if remote access is required and firewalld is active. Stop the temporary server with `Ctrl+C` when finished.

### E. Create `roles/requirements.yml`

```bash
cd ~/ansible_project
mkdir -p roles
cat > roles/requirements.yml <<'EOF'
---
- name: balancer
  src: http://localhost:8000/files/balancer.tgz

- name: phpinfo
  src: http://localhost:8000/files/phpinfo.tgz
EOF
cat roles/requirements.yml
```

`localhost` is correct because both `ansible-galaxy` and the HTTP server run on the same control node. If the server is elsewhere, replace it with the server's reachable address.

### F. Install and verify

```bash
ansible-galaxy role install -r roles/requirements.yml -p roles
ansible-galaxy role list -p roles
find roles/balancer -maxdepth 2 -type f
find roles/phpinfo -maxdepth 2 -type f
```

The role list should show both roles under the project `roles` directory.

### G. Execute the installed roles (extra validation)

Execution is not required just to satisfy Task 4, but it proves Ansible can locate and run the roles:

```bash
cat > test_roles.yml <<'EOF'
---
- name: Test the downloaded roles
  hosts: localhost
  connection: local
  gather_facts: false
  roles:
    - balancer
    - phpinfo
EOF

ansible-playbook -i localhost, test_roles.yml
```

Expected result: both debug tasks run and the play recap reports `failed=0`. These sample roles do not configure actual load balancing, Apache, or PHP.

### H. Commit the requirements file

```bash
git add roles/requirements.yml
git commit -m "Add role requirements"
git push
```

A push requires a configured Git remote and network access.

### Troubleshooting checklist

- **HTTP 404:** Check the archive filename and that it exists under `/var/www/html/files/`.
- **Connection refused:** Check that the HTTP server is running and that the URL uses port `8000`.
- **Role not listed:** Inspect the installation output and run `ansible-galaxy role list -p roles`.
- **Archive layout issue:** Run `tar -tzf /var/www/html/files/balancer.tgz` and confirm `tasks/main.yml` is at the archive root.
- **Role already exists:** Inspect it first; use `--force` only if you intentionally want to overwrite it.

**Exam takeaway:** Add all supplied role archives to `roles/requirements.yml` and install them together with `ansible-galaxy role install -r roles/requirements.yml -p roles`. Task 4 installs existing roles; Task 5 creates a new role with `ansible-galaxy role init`.

---

## Task 5 — Create offline role apache

Create role:

```bash
cd ~/ansible
ansible-galaxy role init roles/apache
```

`roles/apache/tasks/main.yml`:

```yaml
---
- name: Install Apache
  ansible.builtin.dnf:
    name: httpd
    state: present

- name: Enable and start Apache
  ansible.builtin.service:
    name: httpd
    state: started
    enabled: true

- name: Deploy web page
  ansible.builtin.template:
    src: template.j2
    dest: /var/www/html/index.html
    owner: root
    group: root
    mode: "0644"
```

`roles/apache/templates/template.j2`:

```jinja2
Welcome to {{ ansible_fqdn }} ON {{ ansible_default_ipv4.address }}
```

`apache_role.yml`:

```yaml
---
- name: Run Apache role on development group
  hosts: dev
  become: true
  roles:
    - apache
```

Run/test/commit:

```bash
ansible-playbook apache_role.yml
curl http://node1/
git add apache_role.yml roles/apache
git commit -m "Add Apache role"
git push
```

## Task 6 — Run balancer and phpinfo roles

The screenshot expects `roles.yml`, `balancer` on `balancers`, and `phpinfo` on `webservers`. It also expects round-robin output from node3/node4 and PHP information at `/hello.php`.

The exact role archives and their variables are not included in the screenshots. After installing the exam-provided roles, inspect them:

```bash
find roles/balancer roles/phpinfo -maxdepth 3 -type f
cat roles/balancer/README.md
cat roles/phpinfo/README.md
```

Lab mapping: use control as a local balancer and node1/node2 as web backends:

```ini
[balancers]
control ansible_connection=local

[webservers]
node1
node2
```

`roles.yml`:

```yaml
---
- name: Configure load balancer
  hosts: balancers
  become: true
  roles:
    - balancer

- name: Configure PHP information pages
  hosts: webservers
  become: true
  roles:
    - phpinfo
```

```bash
ansible-playbook roles.yml
git add roles.yml
git commit -m "Add balancer and phpinfo role playbook"
git push
```

Follow the role README/defaults for required backend variables; do not guess them. The one-control/two-managed topology is a practice adaptation, not the exam's separate node3/node4 backend topology.

## Task 7 — Install collections from tar archives

Create local collection path:

```bash
mkdir -p ~/ansible/collections ~/ansible/files
```

Download the archives supplied by the exam (or stage equivalent files in your lab):

```bash
curl -o ~/ansible/files/redhat-insights-1.0.7.tar.gz http://localhost/files/redhat-insights-1.0.7.tar.gz
curl -o ~/ansible/files/community-general-5.5.0.tar.gz http://localhost/files/community-general-5.5.0.tar.gz
```

Install and verify:

```bash
ansible-galaxy collection install ~/ansible/files/redhat-insights-1.0.7.tar.gz -p ~/ansible/collections
ansible-galaxy collection install ~/ansible/files/community-general-5.5.0.tar.gz -p ~/ansible/collections
ansible-galaxy collection list -p ~/ansible/collections
```

Use the exact tar filenames and destination directory specified in the task. The archives are not embedded in the screenshots.

## Task 8 — Install packages in multiple groups

The screenshot asks for `vsftpd` and `mariadb-server` on dev/test, the `RPM Development Tools` group on prod, and all packages updated on dev. Create `packages.yml` with separate plays:

```yaml
---
- name: Install packages on dev and test
  hosts: dev:test
  become: true
  tasks:
    - name: Install required packages
      ansible.builtin.dnf:
        name:
          - vsftpd
          - mariadb-server
        state: present

- name: Install RPM Development Tools on prod
  hosts: prod
  become: true
  tasks:
    - name: Install development tools group
      ansible.builtin.dnf:
        name: "@RPM Development Tools"
        state: present

- name: Update all packages on dev
  hosts: dev
  become: true
  tasks:
    - name: Update all packages
      ansible.builtin.dnf:
        name: "*"
        state: latest
```

Check group availability with `dnf group list`. Run and commit:

```bash
ansible-playbook packages.yml
git add packages.yml
git commit -m "Add package management plays"
git push
```

## Task 9 — SELinux web content directory

Screenshot requirements: `/deweb`, group `devops`, SELinux type `httpd_sys_content_t`, mode user rwx/group rwx/others rx plus setgid, index content `Development`, link `/var/www/html/deweb`.

`webcontent.yml`:

```yaml
---
- name: Configure development web content
  hosts: dev
  become: true
  tasks:
    - name: Create devops group
      ansible.builtin.group:
        name: devops
        state: present

    - name: Create web directory with setgid
      ansible.builtin.file:
        path: /deweb
        state: directory
        owner: root
        group: devops
        mode: "2775"

    - name: Define SELinux context
      community.general.sefcontext:
        target: "/deweb(/.*)?"
        setype: httpd_sys_content_t
        state: present

    - name: Apply SELinux context
      ansible.builtin.command:
        cmd: restorecon -RFv /deweb
      changed_when: false

    - name: Create index page
      ansible.builtin.copy:
        content: "Development\n"
        dest: /deweb/index.html
        owner: root
        group: devops
        mode: "0664"

    - name: Link directory into Apache document root
      ansible.builtin.file:
        src: /deweb
        dest: /var/www/html/deweb
        state: link
```

`community.general.sefcontext` requires the collection. If unavailable, check `ansible-doc` and use `semanage fcontext` plus `restorecon` with the required package installed. Verify:

```bash
ansible-playbook webcontent.yml
ansible dev -b -m command -a "ls -ldZ /deweb"
git add webcontent.yml
git commit -m "Configure development web content"
git push
```

## Task 10 — Hardware report

Screenshot requirements: get `hwreport.txt` from the supplied URL, save `/root/hwreport.txt`, use `NONE` when information is unavailable, run `hwreport.yml` on all nodes.

The screenshot's template is an exam-provided artifact; its exact fields are not visible. Download it on control and inspect it before writing the playbook. If it is a Jinja template, use `template`; if static, use `copy`.

Example only, if the provided file is a template:

```yaml
---
- name: Deploy hardware report
  hosts: managed
  become: true
  tasks:
    - name: Generate hardware report
      ansible.builtin.template:
        src: hwreport.txt
        dest: /root/hwreport.txt
        owner: root
        group: root
        mode: "0600"
```

Use `default('NONE', true)` in template expressions for missing values. Do not invent the required report fields; follow the supplied file.

```bash
ansible-playbook hwreport.yml
ansible managed -b -m command -a "cat /root/hwreport.txt"
git add hwreport.yml
git commit -m "Add hardware report playbook"
git push
```

## Task 11 — Set /etc/issue by group

Create `group_vars/dev.yml`, `group_vars/test.yml`, `group_vars/prod.yml`:

```yaml
# group_vars/dev.yml
issue_text: "Development"
```

```yaml
# group_vars/test.yml
issue_text: "Test"
```

```yaml
# group_vars/prod.yml
issue_text: "Production"
```

`issue.yml`:

```yaml
---
- name: Set issue banner by inventory group
  hosts: managed
  become: true
  tasks:
    - name: Configure issue file
      ansible.builtin.copy:
        content: "{{ issue_text }}\n"
        dest: /etc/issue
        owner: root
        group: root
        mode: "0644"
```

Make sure each target host belongs to the intended group. If a host belongs to several groups, variable precedence can affect which `issue_text` wins.

```bash
ansible-playbook issue.yml
ansible managed -b -m command -a "cat /etc/issue"
git add issue.yml group_vars
git commit -m "Configure issue banners"
git push
```

## Task 12 — Create /etc/myhosts from hosts.j2

The screenshot supplies `hosts.j2`; download it to the controller's project `templates/` directory, inspect it, and use it as a template. Do not download it to the managed node and then pass that path as `template.src`—the source is read on the controller.

```bash
curl -o ~/ansible/templates/hosts.j2 http://localhost/files/hosts.j2
```

`host.yml`:

```yaml
---
- name: Generate custom hosts file
  hosts: dev
  become: true
  tasks:
    - name: Deploy generated hosts file
      ansible.builtin.template:
        src: templates/hosts.j2
        dest: /etc/myhosts
        owner: root
        group: root
        mode: "0644"
```

A sample Jinja line for an inventory host is:

```jinja2
{{ hostvars[item].ansible_default_ipv4.address }} {{ hostvars[item].ansible_fqdn }} {{ hostvars[item].ansible_hostname }}
```

For `hostvars` facts to be available, gather facts for the relevant hosts first. The exact supplied template controls the required output format.

```bash
ansible-playbook host.yml
cat /etc/myhosts
git add host.yml templates/hosts.j2
git commit -m "Generate custom hosts file"
git push
```

## Task 13 — Create encrypted vault.yml

Screenshot variables: `pw_developer = lamdev`, `pw_manager = lammgr`; encrypt with the displayed password and store it in `secret.txt`.

Create plaintext:

```yaml
pw_developer: lamdev
pw_manager: lammgr
```

Encrypt with a password file (use the exact password shown in your task; screenshot text appears as `P@ssw0rd`):

```bash
printf '%s\n' 'P@ssw0rd' > secret.txt
chmod 600 secret.txt
ansible-vault encrypt vault.yml --vault-password-file secret.txt
ansible-vault view vault.yml --vault-password-file secret.txt
```

The screenshot explicitly asks for `secret.txt`; in real environments, keeping the vault password beside the encrypted vault reduces security. Follow the exercise requirement for practice.

```bash
git add vault.yml secret.txt
git commit -m "Add encrypted vault variables"
git push
```

## Task 14 — Create users from user_list.yml and Vault

Download and inspect the supplied user file first:

```bash
curl -o user_list.yml http://localhost/files/user_list.yml
cat user_list.yml
```

The screenshot requires developer users in group `opsdev` on dev/test, manager users in `opsmgr` on prod, password hashes from `pw_developer`/`pw_manager`, and `when` conditions. The actual variable/list key names must come from the supplied file. Example assumes a list called `users`, with fields `name` and `job`:

```yaml
---
- name: Create developer accounts
  hosts: dev:test
  become: true
  vars_files:
    - user_list.yml
    - vault.yml
  tasks:
    - name: Create opsdev group
      ansible.builtin.group:
        name: opsdev
        state: present

    - name: Create developer users
      ansible.builtin.user:
        name: "{{ item.name }}"
        groups: opsdev
        append: true
        password: "{{ pw_developer | password_hash('sha512') }}"
        state: present
      loop: "{{ users }}"
      when: item.job == 'developer'

- name: Create manager accounts
  hosts: prod
  become: true
  vars_files:
    - user_list.yml
    - vault.yml
  tasks:
    - name: Create opsmgr group
      ansible.builtin.group:
        name: opsmgr
        state: present

    - name: Create manager users
      ansible.builtin.user:
        name: "{{ item.name }}"
        groups: opsmgr
        append: true
        password: "{{ pw_manager | password_hash('sha512') }}"
        state: present
      loop: "{{ users }}"
      when: item.job == 'manager'
```

Adjust `users`, `name`, and `job` to the real keys in the downloaded file. Check `password_hash` filter dependencies in the environment.

```bash
ansible-playbook users.yml --vault-password-file secret.txt
git add users.yml
git commit -m "Create users from variable data and Vault"
git push
```

## Task 15 — Rekey encrypted variable file

Download the supplied file:

```bash
curl -o solaris.yml http://localhost/files/solaris.yml
```

Interactive rekey: old password `cisco`, new password `redhat`:

```bash
ansible-vault rekey solaris.yml
```

Verify using the new password:

```bash
ansible-vault view solaris.yml
```

Commit:

```bash
git add solaris.yml
git commit -m "Rekey Solaris variables"
git push
```

## Task 16 — Cron job for student

`crontab.yml`:

```yaml
---
- name: Schedule EX294 progress log
  hosts: managed
  become: true
  tasks:
    - name: Run logger every two minutes for student
      ansible.builtin.cron:
        name: "EX294 progress"
        user: student
        minute: "*/2"
        job: 'logger "EX294 in progress"'
        state: present
```

```bash
ansible-playbook crontab.yml
ansible managed -b -m command -a "crontab -u student -l"
git add crontab.yml
git commit -m "Add student cron job"
git push
```

The screenshot does not clearly state the target group; use the exact group from the complete task statement. `managed` is the practical two-node lab choice.

## Task 17 — Logical volume

Requirements: VG `research`, LV `data`, requested 1500 MiB, ext4; if unavailable, use 800 MiB; if VG absent, display `volume group does not exist`; do not mount.

Check actual storage on both managed nodes before running:

```bash
lsblk
pvs
vgs
lvs
```

The VG must exist and have adequate free extents. The task does not ask you to create a VG or mount the LV.

Example control flow (requires `community.general` for `lvol`; inspect module docs in your environment):

```yaml
---
- name: Create data logical volume
  hosts: managed
  become: true
  tasks:
    - name: Check research volume group
      ansible.builtin.command: vgs research
      register: vg_check
      changed_when: false
      failed_when: false

    - name: Report missing volume group
      ansible.builtin.debug:
        msg: "volume group does not exist"
      when: vg_check.rc != 0

    - name: Try requested 1500 MiB size
      community.general.lvol:
        vg: research
        lv: data
        size: 1500m
        state: present
      register: lv_primary
      failed_when: false
      when: vg_check.rc == 0

    - name: Use 800 MiB fallback
      community.general.lvol:
        vg: research
        lv: data
        size: 800m
        state: present
      register: lv_fallback
      when:
        - vg_check.rc == 0
        - lv_primary is failed

    - name: Create ext4 filesystem
      ansible.builtin.filesystem:
        fstype: ext4
        dev: /dev/research/data
      when:
        - vg_check.rc == 0
        - (lv_primary is succeeded) or (lv_fallback is succeeded)
```

The fallback and formatting conditions should be syntax-checked against your installed Ansible version. Do not add a mount task.

```bash
ansible-playbook lv.yml
ansible managed -b -m command -a "lvs"
ansible managed -b -m command -a "blkid /dev/research/data"
git add lv.yml
git commit -m "Create research data logical volume"
git push
```

## Task 18 — RHEL timesync system role

The screenshot requires the `timesync` role, all managed nodes, active NTP provider, server `classroom.lab.example.com`, `iburst`, and Git submission.

Discover installed role name and documentation:

```bash
ansible-galaxy role list
ansible-doc -t role -l | grep -i timesync
systemctl is-active chronyd
systemctl is-active ntpd
```

A common role playbook pattern is:

```yaml
---
- name: Configure time synchronization
  hosts: managed
  become: true
  vars:
    timesync_ntp_servers:
      - hostname: classroom.lab.example.com
        iburst: true
  roles:
    - rhel-system-roles.timesync
```

Use the exact role name and provider variables documented by the installed RHEL system roles package. Some environments use a namespaced role name; do not assume it is identical across versions.

```bash
ansible-playbook timesync.yml
timedatectl
chronyc sources -v
git add timesync.yml
git commit -m "Configure timesync role"
git push
```

---

# Quick reference and exam workflow

```bash
# Inventory and configuration
ansible-inventory --graph
ansible-inventory --list --yaml
ansible-config dump --only-changed
ansible --version

# Test and validate
ansible all -m ping
ansible-playbook --syntax-check playbook.yml
ansible-playbook playbook.yml --list-hosts
ansible-playbook playbook.yml --list-tasks

# Documentation
ansible-doc -l
ansible-doc -s MODULE
ansible-doc MODULE
ansible-doc -t inventory -l
ansible-navigator doc -t module MODULE

# Roles and collections
ansible-galaxy role install -r roles/requirements.yml -p roles
ansible-galaxy role list -p roles
ansible-galaxy collection install ARCHIVE.tar.gz -p collections
ansible-galaxy collection list -p collections

# Vault
ansible-vault create vault.yml
ansible-vault encrypt vault.yml
ansible-vault view vault.yml
ansible-vault rekey FILE

# Git
git status
git add FILE
git commit -m "Meaningful message"
git push
```

## Lab-vs-exam differences to remember

| Exam | Three-node practice lab |
|---|---|
| node1–node5 | node1/node2 only; reuse groups carefully |
| localhost `/files/` artifacts | Stage equivalent artifacts on control Apache |
| `/home/admin/ansible` | Use your actual project path, e.g. `/home/student/ansible` |
| Exam's RHEL 10 content URL | Use your actual mounted ISO version/path |
| Supplied balancer/phpinfo role archives | Archives are not in screenshots; obtain or build equivalents |
| Supplied hwreport.txt, hosts.j2, user_list.yml, solaris.yml | Download/stage the actual file before writing the solution |

Before every task: inspect supplied files, check module/role documentation, verify inventory/group targeting, run syntax-check, execute, verify system state, then commit and push the required files.
