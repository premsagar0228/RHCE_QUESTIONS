# EX294 (RHCE) — Recurring Practice Questions & Solutions
## Pattern analysis and hands-on workbook

**Prepared from the supplied PDFs:** *RHCE 9 (EX 294) Exam Sample Paper Solution*, *RHCE-print.pdf*, and the supplied *EX294 Clean Study Guide*.  
**Purpose:** consolidate recurring practical task patterns into a clean practice workbook with worked examples.

> **Important scope note:** These are practice questions reconstructed from the supplied study material, not leaked or guaranteed live exam questions. The PDFs contain mixed RHEL/Ansible versions and some inconsistent or malformed sample solutions. The examples below preserve the source tasks but use cleaned YAML where needed. Verify collection names, role paths, module availability and exam environment instructions in your own lab.

## 1. Executive summary — recurring patterns

The strongest repeated patterns across the supplied papers are:

1. Control-node configuration: `ansible.cfg`, static inventory, groups and child groups.
2. Repository and package management: BaseOS/AppStream, package installation, package groups and updates.
3. RHEL system roles: timesync and SELinux.
4. Apache role: packages, service, firewall and Jinja2-generated web page.
5. Ansible Galaxy: requirements files, role installation and role use.
6. Ansible Vault: create, encrypt, use password file and rekey.
7. User and group management: loop through supplied YAML data, conditional placement and SHA-512 password hashing.
8. Jinja2 and facts: hosts file and hardware report generation, including absent-device handling.
9. Storage automation: LVM, partitions, filesystems, fallback sizing and conditional mounts.
10. File and cron automation: group-specific `/etc/issue` or MOTD, SGID directories, symbolic links and cron jobs.
11. Load balancer and PHP role integration.

These are recurrence observations from the supplied practice documents, not official exam weightings.

## 2. Pattern matrix

| Topic | Evidence in supplied material | Priority for practice |
|---|---|---|
| Inventory and ansible.cfg | Repeated control-node setup tasks | Very high |
| Package and repository management | Repositories and group-based package tasks | Very high |
| Timesync / SELinux roles | Both appear as system-role exercises; sometimes alternatives | Very high |
| Apache role and web content | Role creation, template, service and firewall | Very high |
| Vault and user management | Vault create/rekey and data-driven users | Very high |
| Facts and Jinja2 templates | hosts file and hardware report | High |
| LVM and partitioning | Conditional capacity/fallback exercises | High |
| Galaxy requirements | Download and use supplied roles | High |
| Cron and file permissions | Repeated smaller tasks | Medium |
| Load balancing | Role-based balancer and PHP backend integration | Medium |

## 3. Practice environment assumptions

The sample papers commonly use one control node and five managed nodes, with groups such as `dev`, `test`, `prod`, and `balancers`. Use the hostnames, usernames, paths, URLs, IP addresses and values explicitly provided in your own practice task. The examples below use generic lab values.

Suggested working directory:

```text
/home/student/ansible/
├── ansible.cfg
├── inventory
├── playbooks/
├── roles/
├── collections/
├── vars/
└── templates/
```

Before running a playbook, check connectivity and syntax:

```bash
ansible all -m ping
ansible-inventory --graph
ansible-playbook --syntax-check playbook.yml
ansible-playbook playbook.yml
```

For an AAP/ansible-navigator lab, use the execution command and execution environment required by that environment, for example:

```bash
ansible-navigator run playbook.yml -m stdout
```

---

# 4. Questions and worked solutions

## Q1. Install and configure Ansible on the control node

**Question**

Install the required Ansible packages. Create a static inventory with:
- `node1` in `dev`
- `node2` in `test`
- `node3` and `node4` in `prod`
- `node5` in `balancers`
- `prod` as a child of `webservers`

Configure `/home/student/ansible/ansible.cfg` to use the inventory, roles directory and collections directory under `/home/student/ansible/`.

**Solution**

```bash
sudo dnf install -y ansible-core python3-pip
mkdir -p /home/student/ansible/{roles,collections}
cd /home/student/ansible
```

`inventory`:

```ini
[dev]
node1

[test]
node2

[prod]
node3
node4

[balancers]
node5

[webservers:children]
prod
```

`ansible.cfg`:

```ini
[defaults]
inventory = /home/student/ansible/inventory
roles_path = /home/student/ansible/roles
collections_path = /home/student/ansible/collections
remote_user = student
host_key_checking = False

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

Validate:

```bash
ansible-inventory --graph
ansible all --list-hosts
ansible all -m ping
ansible --version
```

**Pattern tested:** inventory syntax, child groups, configuration precedence and connectivity.

## Q2. Configure BaseOS and AppStream repositories using an ad-hoc script

**Question**

Create a shell script that uses Ansible's `yum_repository` module to configure two repositories on all managed nodes:

- BaseOS: `file:///mnt/BaseOS/`
- AppStream: `file:///mnt/AppStream/`
- Enable GPG checking and use the Red Hat release GPG key.
- Ensure both repositories are enabled.

**Solution**

Create `yum-repo.sh`:

```bash
#!/bin/bash
set -e

ansible all -b -m ansible.builtin.yum_repository -a \
'file=external.repo name=BaseOS description="Base OS Repo" baseurl=file:///mnt/BaseOS/ gpgcheck=yes gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release enabled=yes state=present'

ansible all -b -m ansible.builtin.yum_repository -a \
'file=external.repo name=AppStream description="AppStream Repo" baseurl=file:///mnt/AppStream/ gpgcheck=yes gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release enabled=yes state=present'
```

Run and verify:

```bash
chmod +x yum-repo.sh
./yum-repo.sh
ansible all -b -m command -a 'dnf repolist all'
```

**Pattern tested:** ad-hoc commands, privilege escalation, repository module arguments and shell scripting.

## Q3. Install packages and update selected host groups

**Question**

Create `packages.yml`:
- Install `php` and `mariadb-server` on `dev`, `test` and `prod`.
- Install the Development Tools package group on `dev` only.
- Update all packages on `dev` only.

**Solution**

```yaml
---
- name: Install application packages
  hosts: dev,test,prod
  become: true
  tasks:
    - name: Install PHP and MariaDB
      ansible.builtin.dnf:
        name:
          - php
          - mariadb-server
        state: present

- name: Install development tools and update dev hosts
  hosts: dev
  become: true
  tasks:
    - name: Install Development Tools group
      ansible.builtin.dnf:
        name: "@Development Tools"
        state: present

    - name: Update all packages
      ansible.builtin.dnf:
        name: "*"
        state: latest
```

Run:

```bash
ansible-playbook packages.yml
```

**Pattern tested:** package module, package groups, host targeting and latest-state updates.

## Q4. Configure time synchronisation using the RHEL system role

**Question**

Install the RHEL system roles package. Create `timesync.yml` to configure the requested managed hosts to use NTP server `172.25.254.250` with `iburst` enabled.

**Solution**

Install the role package using the package source available in the lab:

```bash
sudo dnf install -y rhel-system-roles
```

`timesync.yml`:

```yaml
---
- name: Configure time synchronisation
  hosts: all
  become: true
  vars:
    timesync_ntp_servers:
      - hostname: 172.25.254.250
        iburst: true
  roles:
    - rhel-system-roles.timesync
```

Run and verify:

```bash
ansible-playbook timesync.yml
ansible all -b -m command -a 'timedatectl'
```

**Note:** the role's fully qualified name and installation path can differ by RHEL release and package version. Inspect the installed role and use the name/path available in the exam environment.

## Q5. Configure SELinux using the RHEL system role

**Question**

Use the SELinux system role to configure the requested hosts in enforcing mode. A related variation in the supplied material asks for permissive mode and then a second playbook changed to enforcing.

**Solution**

Install the role package if it is not already present:

```bash
sudo dnf install -y rhel-system-roles
```

`selinux.yml`:

```yaml
---
- name: Configure SELinux
  hosts: all
  become: true
  vars:
    selinux_state: enforcing
  roles:
    - rhel-system-roles.selinux
```

Run and verify:

```bash
ansible-playbook selinux.yml
ansible all -b -m command -a 'getenforce'
```

For the permissive variation, change `selinux_state` to `permissive`. Confirm whether the task asks for runtime mode, persistent configuration, or both.

## Q6. Create an Apache role with a Jinja2 index page

**Question**

Create a role named `apache` under `/home/student/ansible/roles` that:
- Installs `httpd` and `firewalld`.
- Enables and starts both services.
- Opens HTTP access in the firewall.
- Uses `index.html.j2` to create `/var/www/html/index.html`.
- The page must show the managed host's FQDN and IP address.
- Apply the role to `webservers`.

**Solution**

Create the role:

```bash
cd /home/student/ansible
ansible-galaxy role init roles/apache
```

`roles/apache/tasks/main.yml`:

```yaml
---
- name: Install web server and firewall packages
  ansible.builtin.dnf:
    name:
      - httpd
      - firewalld
    state: present

- name: Enable and start services
  ansible.builtin.service:
    name: "{{ item }}"
    state: started
    enabled: true
  loop:
    - firewalld
    - httpd

- name: Allow HTTP through the firewall
  ansible.posix.firewalld:
    service: http
    state: enabled
    permanent: true
    immediate: true

- name: Deploy the index page
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
    owner: root
    group: root
    mode: "0644"
```

`roles/apache/templates/index.html.j2`:

```jinja2
Welcome to {{ ansible_facts.fqdn }} on {{ ansible_facts.default_ipv4.address }}
```

`httpd.yml`:

```yaml
---
- name: Configure Apache webservers
  hosts: webservers
  become: true
  roles:
    - apache
```

Run and validate:

```bash
ansible-playbook httpd.yml
curl http://node3
```

**Pattern tested:** role structure, packages, service, firewall, templates and facts.

## Q7. Install Galaxy roles from a requirements file and use them

**Question**

Create a requirements file that downloads two supplied role archives and assigns the required role names. Install them into the roles directory. Create a playbook that applies the balancer role to `balancers` and the PHP application role to `webservers`.

**Solution**

Example `roles/requirements.yml` (replace URLs and names with the exact task values):

```yaml
---
- src: http://content.example.com/rh294/role1.tar.gz
  name: balancer

- src: http://content.example.com/rh294/role2.tar.gz
  name: phphello
```

Install:

```bash
ansible-galaxy role install -r roles/requirements.yml -p roles/
ansible-galaxy role list
```

`balance.yml`:

```yaml
---
- name: Configure PHP application servers
  hosts: webservers
  become: true
  roles:
    - phphello

- name: Configure load balancers
  hosts: balancers
  become: true
  roles:
    - balancer
```

Run and validate the application and balancer endpoints using the URL and expected output specified in the task.

**Pattern tested:** role requirements, archive URLs, role naming, role paths and multi-play playbooks.

## Q8. Create and rekey an Ansible Vault

**Question**

Create `vault.yml` with two variables, `dev_pass` and `mgr_pass`. Encrypt it using a password stored in `password.txt`. Then perform a second task to rekey an existing vault using the supplied old and new passwords.

**Solution**

Create a password file (use the exact password supplied by the task):

```bash
printf '%s\n' 'ChangeThisToTheProvidedPassword' > password.txt
chmod 600 password.txt
```

Create the vault:

```bash
ansible-vault create vault.yml --vault-password-file=password.txt
```

Vault content:

```yaml
---
dev_pass: "development-password-from-task"
mgr_pass: "manager-password-from-task"
```

Inspect it:

```bash
ansible-vault view vault.yml --vault-password-file=password.txt
```

Rekey an existing vault interactively:

```bash
ansible-vault rekey secret.yml
```

Enter the current password, then the new password twice. Alternatively, use the password-file options if the task requires non-interactive execution.

Verify the vault remains encrypted:

```bash
head -n 1 secret.yml
ansible-vault view secret.yml --vault-password-file=new-password.txt
```

**Pattern tested:** vault create, view, password files, encrypt/decrypt workflow and rekey.

## Q9. Create users from a supplied YAML list using Vault variables

**Question**

Download a supplied `user_list.yml`. Create developer users on `dev` and `test` with the password variable `dev_pass` and supplementary group `devops`. Create manager users on `prod` with `mgr_pass` and supplementary group `opsmgr`. Use SHA-512 password hashing and the vault password file.

**Solution**

Example `user_list.yml` structure (use the actual supplied file in the task):

```yaml
---
users:
  - name: adam
    job: developer
    uid: 3000
  - name: gabriel
    job: manager
    uid: 3001
  - name: lucifer
    job: developer
    uid: 3002
```

`create_user.yml`:

```yaml
---
- name: Create developer accounts
  hosts: dev,test
  become: true
  vars_files:
    - user_list.yml
    - vault.yml
  tasks:
    - name: Ensure developer group exists
      ansible.builtin.group:
        name: devops
        state: present

    - name: Create developer users
      ansible.builtin.user:
        name: "{{ item.name }}"
        uid: "{{ item.uid }}"
        groups: devops
        append: true
        password: "{{ dev_pass | password_hash('sha512') }}"
        state: present
      loop: "{{ users }}"
      when: item.job == "developer"

- name: Create manager accounts
  hosts: prod
  become: true
  vars_files:
    - user_list.yml
    - vault.yml
  tasks:
    - name: Ensure manager group exists
      ansible.builtin.group:
        name: opsmgr
        state: present

    - name: Create manager users
      ansible.builtin.user:
        name: "{{ item.name }}"
        uid: "{{ item.uid }}"
        groups: opsmgr
        append: true
        password: "{{ mgr_pass | password_hash('sha512') }}"
        state: present
      loop: "{{ users }}"
      when: item.job == "manager"
```

Run:

```bash
ansible-playbook create_user.yml --vault-password-file=password.txt
ansible dev,test,prod -b -m command -a 'getent passwd adam'
```

**Important:** the supplied user-list variable name and fields must be used exactly. If the task uses a different top-level key, update the loop accordingly.

## Q10. Generate a hosts file using Jinja2 and hostvars

**Question**

Complete `hosts.j2` so that it generates one line for every inventory host, containing its IP address, FQDN and hostname. Use the template to create `/etc/myhosts` on the `dev` group.

**Solution**

`hosts.j2`:

```jinja2
127.0.0.1 localhost localhost.localdomain localhost4 localhost4.localdomain4
::1 localhost localhost.localdomain localhost6 localhost6.localdomain6
{% for host in groups['all'] %}
{{ hostvars[host]['ansible_facts']['default_ipv4']['address'] }} {{ hostvars[host]['ansible_facts']['fqdn'] }} {{ hostvars[host]['ansible_facts']['hostname'] }}
{% endfor %}
```

`gen_hosts.yml`:

```yaml
---
- name: Generate managed-host entries
  hosts: dev
  become: true
  gather_facts: true
  tasks:
    - name: Create hosts file from template
      ansible.builtin.template:
        src: /home/student/ansible/hosts.j2
        dest: /etc/myhosts
        owner: root
        group: root
        mode: "0644"
```

Run and verify:

```bash
ansible-playbook gen_hosts.yml
ansible dev -b -m command -a 'cat /etc/myhosts'
```

**Pattern tested:** `groups`, `hostvars`, gathered facts, Jinja2 loops and template deployment.

## Q11. Generate a hardware report and handle missing devices

**Question**

Create `/root/hwreport.txt` on all managed hosts. Include hostname, total memory, BIOS version and the sizes of `vda` and `vdb`. If a device is absent, its value must be `NONE`. Each line must contain one key-value pair.

**Solution**

`hwreport.j2`:

```jinja2
HOSTNAME={{ ansible_facts.hostname }}
MEMORY_MB={{ ansible_facts.memtotal_mb }}
BIOS_VERSION={{ ansible_facts.bios_version }}
VDA_SIZE={{ ansible_facts.devices.vda.size | default('NONE') }}
VDB_SIZE={{ ansible_facts.devices.vdb.size | default('NONE') }}
```

`hwreport.yml`:

```yaml
---
- name: Generate hardware report
  hosts: all
  become: true
  gather_facts: true
  tasks:
    - name: Deploy hardware report
      ansible.builtin.template:
        src: /home/student/ansible/hwreport.j2
        dest: /root/hwreport.txt
        owner: root
        group: root
        mode: "0644"
```

Run and verify:

```bash
ansible-playbook hwreport.yml
ansible all -b -m command -a 'cat /root/hwreport.txt'
```

**Pattern tested:** hardware facts, nested dictionaries, Jinja2 default filter and file generation.

## Q12. Change `/etc/issue` according to inventory group

**Question**

Run a playbook on all hosts and replace `/etc/issue` with:
- `Development` on `dev`
- `Test` on `test` (or `balancers` if that is what the task specifies)
- `Production` on `prod`

**Solution**

```yaml
---
- name: Set group-specific issue banner
  hosts: all
  become: true
  tasks:
    - name: Set development banner
      ansible.builtin.copy:
        content: "Development\n"
        dest: /etc/issue
      when: "'dev' in group_names"

    - name: Set test banner
      ansible.builtin.copy:
        content: "Test\n"
        dest: /etc/issue
      when: "'test' in group_names"

    - name: Set production banner
      ansible.builtin.copy:
        content: "Production\n"
        dest: /etc/issue
      when: "'prod' in group_names"
```

Run and verify:

```bash
ansible-playbook issue.yml
ansible all -b -m command -a 'cat /etc/issue'
```

**Note:** if the question specifies `balancers` instead of `test`, change the matching condition accordingly.

## Q13. Create a cron job on all managed nodes

**Question**

Create a cron job for the specified user that runs every two minutes and executes:

```bash
logger "EX294 exam in progress"
```

**Solution**

If the account already exists:

```yaml
---
- name: Configure recurring log message
  hosts: all
  become: true
  tasks:
    - name: Configure cron job
      ansible.builtin.cron:
        name: "EX294 practice logger"
        user: student
        minute: "*/2"
        job: 'logger "EX294 exam in progress"'
        state: present
```

If the task also asks you to create the account, add a `user` task before the cron task.

Run and verify:

```bash
ansible-playbook cron.yml
ansible all -b -m command -a 'crontab -l -u student'
```

## Q14. Create a logical volume with fallback size

**Question**

Create logical volume `data` in volume group `research` with the requested primary size (the sample papers use values such as 1200 MiB or 1500 MiB). If that size cannot be created, display the requested message and create a smaller fallback LV (for example 800 MiB). If the VG is absent, display the specified missing-VG message. Format the LV as ext4 and do not mount it.

**Solution**

The following is a robust pattern. Adjust the primary size, fallback size and exact messages to match the task.

```yaml
---
- name: Create logical volume with fallback
  hosts: all
  become: true
  tasks:
    - name: Gather LVM facts
      ansible.builtin.setup:
        filter: ansible_lvm

    - name: Report missing volume group
      ansible.builtin.debug:
        msg: "volume group does not exist"
      when: ansible_lvm.vgs.research is not defined

    - name: Create requested logical volume
      block:
        - name: Create primary-size LV
          community.general.lvol:
            vg: research
            lv: data
            size: 1500m
            state: present
          when: ansible_lvm.vgs.research is defined

      rescue:
        - name: Report insufficient capacity
          ansible.builtin.debug:
            msg: "could not create logical volume of that size"

        - name: Create fallback-size LV
          community.general.lvol:
            vg: research
            lv: data
            size: 800m
            state: present
          when: ansible_lvm.vgs.research is defined

    - name: Refresh LVM facts
      ansible.builtin.setup:
        filter: ansible_lvm

    - name: Format the logical volume
      community.general.filesystem:
        fstype: ext4
        dev: /dev/research/data
      when:
        - ansible_lvm.vgs.research is defined
        - ansible_lvm.lvs.data is defined
```

Run:

```bash
ansible-playbook lvm.yml
ansible all -b -m command -a 'lvs'
ansible all -b -m command -a 'blkid /dev/research/data'
```

**Important:** `rescue` runs only when a task in the block fails. A `when` condition that skips LV creation does not trigger rescue. The missing-VG condition must be handled separately. Confirm that the `community.general` collection is installed and available in the execution environment.

## Q15. Create a partition, format it and mount it conditionally

**Question**

Create partition 1 on `/dev/vdb` with the requested size (the sample uses 1200 MiB, with an 800 MiB fallback). If the disk is missing, display the specified message. Format the partition as ext4 and permanently mount it at `/srv` on `prod` hosts only.

**Solution**

Adjust sizes and messages to the exact task:

```yaml
---
- name: Create partition and mount on production
  hosts: all
  become: true
  tasks:
    - name: Gather disk facts
      ansible.builtin.setup:
        filter: ansible_devices

    - name: Report missing disk
      ansible.builtin.debug:
        msg: "this disk does not exist"
      when: ansible_devices.vdb is not defined

    - name: Create requested partition
      block:
        - name: Create 1200 MiB partition
          community.general.parted:
            device: /dev/vdb
            number: 1
            part_end: 1200MiB
            state: present
          when: ansible_devices.vdb is defined

      rescue:
        - name: Report insufficient space
          ansible.builtin.debug:
            msg: "Could not create partition of that size"

        - name: Create 800 MiB fallback partition
          community.general.parted:
            device: /dev/vdb
            number: 1
            part_end: 800MiB
            state: present
          when: ansible_devices.vdb is defined

    - name: Refresh disk facts
      ansible.builtin.setup:
        filter: ansible_devices

    - name: Create ext4 filesystem
      community.general.filesystem:
        fstype: ext4
        dev: /dev/vdb1
      when: ansible_devices.vdb is defined

    - name: Mount partition persistently on production
      ansible.posix.mount:
        path: /srv
        src: /dev/vdb1
        fstype: ext4
        state: mounted
      when:
        - ansible_devices.vdb is defined
        - "'prod' in group_names"
```

Run and verify:

```bash
ansible-playbook partition.yml
ansible all -b -m command -a 'lsblk -f'
ansible prod -b -m command -a 'findmnt /srv'
```

**Important:** a failed partition task can trigger rescue, but the fallback task can also fail if the disk is too small. Validate the actual available capacity and the partition state before formatting. Ensure the required `community.general` and `ansible.posix` collections are available.

## Q16. Create a web development directory with SGID and symbolic link

**Question**

On the specified development hosts:
- Create `/webdev`.
- Set the requested group ownership (the sample uses `apache` or `webtest`).
- Set permissions `2775` (SGID plus `rwxrwxr-x`).
- Create a symbolic link under `/var/www/html/`.
- Create an index page containing the required text.
- Where required, configure the Apache service, firewall and SELinux context.

**Solution**

```yaml
---
- name: Configure web development content
  hosts: dev
  become: true
  tasks:
    - name: Ensure Apache is installed
      ansible.builtin.dnf:
        name:
          - httpd
          - firewalld
        state: present

    - name: Start and enable Apache and firewall
      ansible.builtin.service:
        name: "{{ item }}"
        state: started
        enabled: true
      loop:
        - firewalld
        - httpd

    - name: Allow HTTP
      ansible.posix.firewalld:
        service: http
        state: enabled
        permanent: true
        immediate: true

    - name: Create webdev directory
      ansible.builtin.file:
        path: /webdev
        state: directory
        owner: apache
        group: apache
        mode: "2775"

    - name: Create symbolic link
      ansible.builtin.file:
        src: /webdev
        dest: /var/www/html/webdev
        state: link

    - name: Create index page
      ansible.builtin.copy:
        content: "Development\n"
        dest: /webdev/index.html
        owner: apache
        group: apache
        mode: "0644"
```

If the task specifies SELinux labels, apply the required persistent file-context rule and restore the context. Do not assume the same SELinux type for every path or policy.

Validate:

```bash
ansible dev -b -m command -a 'ls -ldZ /webdev'
ansible dev -b -m command -a 'ls -l /var/www/html/'
curl http://node1/webdev/
```

## Q17. Configure load balancer and PHP application roles

**Question**

Install the supplied balancer and PHP roles from the provided archives. Apply the PHP role to `webservers` and the balancer role to `balancers`. Validate the URL and expected PHP output given by the task.

**Solution**

Install roles using a `requirements.yml` file as in Q7. Then use a two-play playbook:

```yaml
---
- name: Configure PHP backends
  hosts: webservers
  become: true
  roles:
    - phphello

- name: Configure load balancers
  hosts: balancers
  become: true
  roles:
    - balancer
```

Run and test:

```bash
ansible-playbook balance.yml
curl http://node5/
curl http://node5/hello.php
```

Use the exact role names, URLs, paths and expected page content provided by the question. The supplied roles implement the service-specific configuration; inspect their README/defaults only as permitted by the task and environment.

---

# 5. Common validation commands

| Purpose | Command |
|---|---|
| Check inventory graph | `ansible-inventory --graph` |
| Check connectivity | `ansible all -m ping` |
| Check syntax | `ansible-playbook --syntax-check file.yml` |
| Dry-run where supported | `ansible-playbook --check file.yml` |
| List hosts in a group | `ansible dev --list-hosts` |
| Check installed roles | `ansible-galaxy role list` |
| Check collections | `ansible-galaxy collection list` |
| Run playbook | `ansible-playbook file.yml` |
| Run with Vault password file | `ansible-playbook file.yml --vault-password-file=password.txt` |
| Verify SELinux | `ansible all -b -m command -a getenforce` |
| Verify storage | `ansible all -b -m command -a 'lsblk -f'` |
| Verify services | `ansible webservers -b -m command -a 'systemctl is-active httpd'` |

## 6. Exam execution strategy

1. Read the entire task before writing YAML. Mark the target hosts, exact paths, values, conditions and verification requirements.
2. Establish inventory and `ansible.cfg` first. Validate with `ansible-inventory --graph` and `ansible all -m ping`.
3. Complete straightforward package, repository, cron and file tasks before spending too long on complex storage or role tasks.
4. Use descriptive task names and consistent indentation. Run syntax checks frequently.
5. Gather facts when a task depends on hardware, network or inventory facts.
6. Verify the resulting state on the managed hosts. A successful playbook exit alone does not prove the requested state.
7. Pay attention to reboot persistence, SELinux and firewalld requirements stated in the task.
8. Do not leave a task half-complete because its playbook ran without errors.

## 7. High-value skills to rehearse

- Inventory groups and `:children`
- `ansible.cfg` and privilege escalation
- `dnf`, `yum_repository` and package groups
- `when`, `group_names`, `groups`, `loop` and `vars_files`
- Roles, handlers, templates and Galaxy requirements
- `ansible_facts`, `hostvars` and Jinja2 filters
- Vault create, view, encrypt and rekey
- User/group modules and `password_hash('sha512')`
- `community.general.lvol`, `parted`, `filesystem`
- `ansible.posix.mount` and `ansible.posix.firewalld`
- `block`, `rescue`, `always` and conditional fallback logic
- SELinux and timesync system roles

## 8. Source and version notes

This workbook is grounded in the supplied:
- *RHCE 9 (EX 294) Exam Sample Paper Solution*
- *RHCE-print.pdf*
- *EX294 Clean Study Guide*

The supplied papers contain mixed examples and occasional errors or inconsistent names. In particular, role names, paths, package names, collection FQCNs, host groups and exact output strings must follow the task presented in the candidate's actual lab. This workbook is a study aid, not an official Red Hat exam blueprint or a promise that any particular question will appear.
