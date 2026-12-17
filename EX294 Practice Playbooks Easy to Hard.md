# EX294 Practice Playbooks: Easy to Hard

For a three-node lab (control, node1, node2) · December 2026

## How to use this

Write each playbook yourself from the task first, then compare. Run every one twice: the second run should show `changed=0` (the LVM `rescue` path in 13 is the thing to watch). Reboot the nodes and verify again. These playbooks have not been run in your lab, so adjust URLs, disks and versions to match it.

## Lab setup

`inventory/hosts` keeps each node in only one environment group, so `group_vars` don’t collide:

```ini
[dev]
node1

[test]
node2

[webservers]
node1
node2
```

`ansible.cfg`:

```ini
[defaults]
inventory = ./inventory/hosts
remote_user = student
roles_path = ./roles:/usr/share/ansible/roles
collections_path = ./collections:/usr/share/ansible/collections

[privilege_escalation]
become = true
```

`ansible-navigator.yml` (no execution environment, for the lab; in the exam use the image you are given):

```yaml
---
ansible-navigator:
  mode: stdout
  playbook-artifact:
    enable: false
  execution-environment:
    enabled: false
```

Collections and system roles:

```bash
ansible-galaxy collection install ansible.posix community.general -p collections
sudo dnf install -y rhel-system-roles
```

## Level 1: Easy

### 1. Repositories

**Task:** configure BaseOS and AppStream on all nodes with GPG checking. Change the URL to your repository.

```yaml
---
- name: Configure repositories
  hosts: all
  tasks:
    - name: Add repositories
      ansible.builtin.yum_repository:
        name: "{{ item }}-internal"
        description: "{{ item }} internal"
        baseurl: "http://control/repo/{{ item }}"
        gpgcheck: true
        gpgkey: file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
        enabled: true
      loop:
        - BaseOS
        - AppStream
```

Verify: `ansible all -m command -a "dnf repolist"`

### 2. Packages

**Task:** install `vsftpd` and `mariadb-server` on dev and test, and a package group on dev.

```yaml
---
- name: Install packages
  hosts: dev:test
  tasks:
    - name: Install services
      ansible.builtin.dnf:
        name:
          - vsftpd
          - mariadb-server
        state: present

    - name: Install development tools on dev
      ansible.builtin.dnf:
        name: "@RPM Development Tools"
        state: present
      when: inventory_hostname in groups['dev']
```

### 3. Web server, service and firewall

**Task:** install Apache, start it at boot and allow HTTP.

```yaml
---
- name: Basic web server
  hosts: webservers
  tasks:
    - name: Install packages
      ansible.builtin.dnf:
        name: [httpd, firewalld]
        state: present

    - name: Start services
      ansible.builtin.service:
        name: "{{ item }}"
        state: started
        enabled: true
      loop: [firewalld, httpd]

    - name: Allow HTTP
      ansible.posix.firewalld:
        service: http
        permanent: true
        immediate: true
        state: enabled
```

Verify: `ansible webservers -m command -a "firewall-cmd --list-services"`

### 4. Users and groups

**Task:** create group `devops` and two users who belong to it.

```yaml
---
- name: Manage users
  hosts: all
  tasks:
    - name: Create group
      ansible.builtin.group:
        name: devops

    - name: Create users
      ansible.builtin.user:
        name: "{{ item }}"
        groups: devops
        append: true
      loop: [asha, ravi]
```

### 5. File content by group

**Task:** set `/etc/issue` to Development on dev and Test on test.

```yaml
---
- name: Set issue banner
  hosts: dev:test
  tasks:
    - name: Write banner
      ansible.builtin.copy:
        content: "{{ 'Development' if inventory_hostname in groups['dev'] else 'Test' }}\n"
        dest: /etc/issue
        mode: "0644"
```

Also practise this with `group_vars/dev.yml` and `group_vars/test.yml`.

### 6. Scheduled task

**Task:** as `student`, log a message every two minutes.

```yaml
---
- name: Cron job
  hosts: all
  tasks:
    - name: Schedule logger
      ansible.builtin.cron:
        name: ex294 progress
        user: student
        minute: "*/2"
        job: logger "EX294 in progress"
```

## Level 2: Medium

### 7. Jinja2 hosts file

**Task:** on dev, build `/etc/myhosts` listing every managed node.

`templates/hosts.j2`:

```jinja
127.0.0.1 localhost
{% for host in groups['all'] %}
{{ hostvars[host].ansible_facts['default_ipv4']['address'] }} {{ hostvars[host].ansible_facts['fqdn'] }} {{ hostvars[host].ansible_facts['hostname'] }}
{% endfor %}
```

```yaml
---
- name: Generate hosts file
  hosts: all
  tasks:
    - name: Deploy on dev only
      ansible.builtin.template:
        src: templates/hosts.j2
        dest: /etc/myhosts
        mode: "0644"
      when: inventory_hostname in groups['dev']
```

The play targets `all` so that facts exist for every host. On VirtualBox, the default IPv4 address may be the NAT one (10.0.2.15); if so, use the host-only interface’s fact.

### 8. Handlers and validation

**Task:** add an SSH banner, validate the config and restart `sshd` only on change.

```yaml
---
- name: SSH banner
  hosts: all
  tasks:
    - name: Banner text
      ansible.builtin.copy:
        content: "Authorised users only\n"
        dest: /etc/ssh/banner
        mode: "0644"

    - name: SSH drop-in
      ansible.builtin.copy:
        content: "Banner /etc/ssh/banner\n"
        dest: /etc/ssh/sshd_config.d/10-banner.conf
        mode: "0600"
        validate: /usr/sbin/sshd -t -f %s
      notify: Restart sshd

  handlers:
    - name: Restart sshd
      ansible.builtin.service:
        name: sshd
        state: restarted
```

### 9. Vault and loops

**Task:** create users from a list, with passwords held in Vault.

```bash
ansible-vault create vault.yml    # contents: pw_developer: lamdev
echo 'P@ssw0rd' > secret.txt && chmod 600 secret.txt   # same password as the vault
```

`user_list.yml`:

```yaml
---
users:
  - name: meera
    job: developer
  - name: john
    job: manager
```

```yaml
---
- name: Developer accounts
  hosts: dev:test
  vars_files:
    - user_list.yml
    - vault.yml
  tasks:
    - name: Create group
      ansible.builtin.group:
        name: opsdev

    - name: Create developers
      ansible.builtin.user:
        name: "{{ item.name }}"
        groups: opsdev
        append: true
        password: "{{ pw_developer | password_hash('sha512') }}"
        update_password: on_create
      loop: "{{ users }}"
      when: item.job == 'developer'
```

Run: `ansible-playbook users.yml --vault-password-file secret.txt`. Then practise `ansible-vault rekey vault.yml`.

### 10. Hardware report

**Task:** write `/root/hwreport.txt`, using `NONE` for anything missing.

```yaml
---
- name: Hardware report
  hosts: all
  tasks:
    - name: Write report
      ansible.builtin.copy:
        dest: /root/hwreport.txt
        mode: "0600"
        content: |
          HOST={{ inventory_hostname }}
          MEMORY_MB={{ ansible_facts['memtotal_mb'] | default('NONE') }}
          BIOS={{ ansible_facts['bios_version'] | default('NONE') }}
          SDA={{ ansible_facts['devices']['sda']['size'] | default('NONE') }}
          SDB={{ ansible_facts['devices']['sdb']['size'] | default('NONE') }}
```

### 11. Archive and command results

**Task:** back up `/etc` and print the archive size.

```yaml
---
- name: Back up etc
  hosts: all
  tasks:
    - name: Create archive
      community.general.archive:
        path: /etc
        dest: /root/etc-backup.tar.gz
        format: gz

    - name: Read size
      ansible.builtin.stat:
        path: /root/etc-backup.tar.gz
      register: backup

    - name: Show size
      ansible.builtin.debug:
        msg: "{{ backup.stat.size }} bytes"
```

This one may report a change on a second run if files in `/etc` have changed.

## Level 3: Hard

### 12. SELinux, custom port and directory

**Task:** serve `/deweb` as `/deweb` on port 82, with group `devops`, setgid and the correct SELinux types. Run playbooks 3 and 4 first.

```yaml
---
- name: Web content on port 82
  hosts: dev
  tasks:
    - name: SELinux tools
      ansible.builtin.dnf:
        name: python3-policycoreutils

    - name: Directory with setgid
      ansible.builtin.file:
        path: /deweb
        state: directory
        group: devops
        mode: "2775"

    - name: Persistent file context
      community.general.sefcontext:
        target: "/deweb(/.*)?"
        setype: httpd_sys_content_t

    - name: Page
      ansible.builtin.copy:
        content: "Development\n"
        dest: /deweb/index.html
        mode: "0644"

    - name: Apply context
      ansible.builtin.command: restorecon -Rv /deweb
      register: relabel
      changed_when: relabel.stdout | length > 0

    - name: Link into document root
      ansible.builtin.file:
        src: /deweb
        dest: /var/www/html/deweb
        state: link

    - name: Allow port in SELinux
      community.general.seport:
        ports: 82
        proto: tcp
        setype: http_port_t
        state: present

    - name: Listen on 82
      ansible.builtin.copy:
        content: "Listen 82\n"
        dest: /etc/httpd/conf.d/port82.conf
        mode: "0644"
      notify: Restart httpd

    - name: Open firewall
      ansible.posix.firewalld:
        port: 82/tcp
        permanent: true
        immediate: true
        state: enabled

  handlers:
    - name: Restart httpd
      ansible.builtin.service:
        name: httpd
        state: restarted
```

Verify: `curl http://node1:82/deweb/`

### 13. LVM with error handling

**Task:** create LV `data` in VG `research` at 1500 MiB, or 800 MiB if that fails. Format as ext4 and don’t mount. If the VG is missing, print `volume group does not exist`.

Prepare node1 only, on a spare disk (check with `lsblk`; this uses the disk): `sudo dnf install -y lvm2 && sudo vgcreate research /dev/sdb`. node2 then tests the missing-VG path.

```yaml
---
- name: Logical volume
  hosts: all
  tasks:
    - name: Report missing VG
      ansible.builtin.debug:
        msg: volume group does not exist
      when: "'research' not in ansible_facts['lvm']['vgs']"

    - name: Create volume
      when: "'research' in ansible_facts['lvm']['vgs']"
      block:
        - name: Try 1500 MiB
          community.general.lvol:
            vg: research
            lv: data
            size: 1500m
      rescue:
        - name: Report fallback
          ansible.builtin.debug:
            msg: could not create 1500 MiB, using 800 MiB

        - name: Use 800 MiB
          community.general.lvol:
            vg: research
            lv: data
            size: 800m

    - name: Create filesystem
      community.general.filesystem:
        fstype: ext4
        dev: /dev/research/data
      when: "'research' in ansible_facts['lvm']['vgs']"
```

### 14. Build your own role

**Task:** create role `apache` that installs Apache and deploys a templated page.

```bash
ansible-galaxy role init roles/apache
```

`roles/apache/tasks/main.yml`:

```yaml
---
- name: Install packages
  ansible.builtin.dnf:
    name: [httpd, firewalld]

- name: Start services
  ansible.builtin.service:
    name: "{{ item }}"
    state: started
    enabled: true
  loop: [firewalld, httpd]

- name: Allow HTTP
  ansible.posix.firewalld:
    service: http
    permanent: true
    immediate: true
    state: enabled

- name: Deploy page
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
    mode: "0644"
```

`roles/apache/templates/index.html.j2`:

```jinja
Welcome to {{ ansible_facts['fqdn'] }} on {{ ansible_facts['default_ipv4']['address'] }}
```

`apache_role.yml`:

```yaml
---
- name: Apply apache role
  hosts: webservers
  roles:
    - apache
```

### 15. RHEL system roles

**Task:** configure NTP and SELinux using system roles.

```yaml
---
- name: System roles
  hosts: all
  vars:
    timesync_ntp_servers:
      - hostname: classroom.lab.example.com
        iburst: true
    selinux_state: enforcing
    selinux_booleans:
      - name: httpd_can_network_connect
        state: "on"
        persistent: "yes"
  roles:
    - redhat.rhel_system_roles.timesync
    - redhat.rhel_system_roles.selinux
```

Use an NTP server your lab can reach. Read each role’s README under `/usr/share/ansible/roles/` for its variables.

## Mock exam (90 minutes)

Start from fresh snapshots. Use no notes, only `ansible-doc` or `ansible-navigator doc`.

1. Create `ansible.cfg`, the inventory and `ansible-navigator.yml`.
2. Configure both repositories.
3. Write an `apache` role and apply it to `webservers`.
4. Create users from a list with Vault passwords.
5. Generate `/etc/myhosts` on dev from a template.
6. Create the LV with fallback and missing-VG message.
7. Configure time synchronisation with a system role.
8. Commit everything to Git, reboot the nodes and verify.

Before each run:

```bash
ansible-navigator run site.yml --syntax-check
ansible-navigator run site.yml
```

## Concept-wise drills

One concept per playbook. Each ends with a variation to write on your own, and points to related playbooks above.

### A. Variables and precedence

```yaml
---
- name: Variables
  hosts: all
  vars:
    app_name: portal
    app_port: 8080
  tasks:
    - name: Show values
      ansible.builtin.debug:
        msg: "{{ app_name }} on {{ app_port }} for {{ inventory_hostname }}"
```

**Try:** override `app_port` with `group_vars`, then `host_vars`, then `-e app_port=9000`, and predict each result first. Play `vars` beat both inventory files, so remove that line to test them. Related: 5.

### B. Facts and custom facts

```yaml
---
- name: Custom facts
  hosts: all
  tasks:
    - name: Facts directory
      ansible.builtin.file:
        path: /etc/ansible/facts.d
        state: directory
        mode: "0755"

    - name: Install fact file
      ansible.builtin.copy:
        content: |
          [general]
          env=practice
        dest: /etc/ansible/facts.d/app.fact
        mode: "0644"

    - name: Reload facts
      ansible.builtin.setup:

    - name: Show custom fact
      ansible.builtin.debug:
        var: ansible_facts['ansible_local']['app']['general']['env']
```

**Try:** add an `owner` key and use it in `/etc/motd`. Related: 10.

### C. Loops

```yaml
---
- name: Loop over dictionaries
  hosts: all
  vars:
    accounts:
      - { name: anu, uid: 2001 }
      - { name: vik, uid: 2002 }
  tasks:
    - name: Create users
      ansible.builtin.user:
        name: "{{ item.name }}"
        uid: "{{ item.uid }}"
      loop: "{{ accounts }}"
```

**Try:** make `accounts` a dictionary and loop with `dict2items`. Related: 4, 9.

### D. Conditionals

```yaml
---
- name: Conditions
  hosts: all
  tasks:
    - name: Run only on large enough RHEL hosts
      ansible.builtin.debug:
        msg: host qualifies
      when:
        - ansible_facts['distribution'] == 'RedHat'
        - ansible_facts['distribution_major_version'] is version('9', '>=')
        - ansible_facts['memtotal_mb'] > 1024
```

**Try:** run a task only if the host is in `webservers` or has a second disk. Related: 13.

### E. Registered results

```yaml
---
- name: Register
  hosts: all
  tasks:
    - name: Check httpd package
      ansible.builtin.command: rpm -q httpd
      register: httpd_check
      changed_when: false
      failed_when: httpd_check.rc not in [0, 1]

    - name: Report
      ansible.builtin.debug:
        msg: "httpd installed: {{ httpd_check.rc == 0 }}"
```

**Try:** register a loop of commands and print each entry in `results`. Related: 11.

### F. Error handling

```yaml
---
- name: Block, rescue, always
  hosts: all
  tasks:
    - name: Install with recovery
      block:
        - name: Install a package that does not exist
          ansible.builtin.dnf:
            name: no-such-package
      rescue:
        - name: Explain
          ansible.builtin.debug:
            msg: "Failed: {{ ansible_failed_task.name }}"
      always:
        - name: Record the run
          ansible.builtin.command: logger "block finished"
          changed_when: false
```

**Try:** use `ansible.builtin.assert` to fail early when memory is under 2 GB. Related: 13.

### G. Handlers

```yaml
---
- name: Flush handlers
  hosts: webservers
  tasks:
    - name: Install Apache
      ansible.builtin.dnf:
        name: httpd

    - name: Set server name
      ansible.builtin.copy:
        content: "ServerName {{ inventory_hostname }}\n"
        dest: /etc/httpd/conf.d/name.conf
        mode: "0644"
      notify: Restart web

    - name: Run pending handlers now
      ansible.builtin.meta: flush_handlers

    - name: Ensure enabled
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true

  handlers:
    - name: Restart web
      ansible.builtin.service:
        name: httpd
        state: restarted
```

**Try:** have two tasks notify one handler and confirm it runs once. Related: 8.

### H. Editing files

```yaml
---
- name: Edit files
  hosts: all
  tasks:
    - name: One line
      ansible.builtin.lineinfile:
        path: /etc/ssh/sshd_config.d/20-practice.conf
        regexp: '^MaxAuthTries'
        line: MaxAuthTries 4
        create: true
        mode: "0600"

    - name: A managed block
      ansible.builtin.blockinfile:
        path: /etc/motd
        block: |
          Managed by Ansible
          Host: {{ inventory_hostname }}
```

**Try:** restart `sshd` with a handler when the first task changes. Related: 7, 8.

### I. SSH keys and sudo

```yaml
---
- name: Prepare an automation user
  hosts: all
  tasks:
    - name: User
      ansible.builtin.user:
        name: devops

    - name: Public key
      ansible.posix.authorized_key:
        user: devops
        key: "{{ lookup('ansible.builtin.file', '~/.ssh/id_ed25519.pub') }}"

    - name: Sudo rule
      ansible.builtin.copy:
        content: "devops ALL=(ALL) NOPASSWD: ALL\n"
        dest: /etc/sudoers.d/devops
        mode: "0440"
        validate: /usr/sbin/visudo -cf %s
```

**Try:** connect with `ansible all -u devops -b -m ping`.

### J. Partitions and mounts

Use a spare, empty disk. This example expects `/dev/sdc`; check with `lsblk` first.

```yaml
---
- name: Partition and mount
  hosts: node2
  tasks:
    - name: Create partition
      community.general.parted:
        device: /dev/sdc
        number: 1
        part_end: 1GiB
        label: gpt
        state: present

    - name: Create filesystem
      community.general.filesystem:
        fstype: xfs
        dev: /dev/sdc1

    - name: Mount persistently
      ansible.posix.mount:
        path: /data
        src: /dev/sdc1
        fstype: xfs
        state: mounted
```

**Try:** skip cleanly with a message when the disk is absent. Related: 13.

### K. Roles and collections from requirements

`collections/requirements.yml`:

```yaml
---
collections:
  - name: ansible.posix
  - name: community.general
```

```bash
ansible-galaxy collection install -r collections/requirements.yml -p collections
ansible-navigator collections
ansible-navigator doc ansible.posix.firewalld
```

**Try:** package your `apache` role as a `.tar.gz` and install it through `roles/requirements.yml`. Related: 14, 15.

### L. Git

```bash
git clone <repository-url> practice
cd practice
git add site.yml
git commit -m "Add site playbook"
git push
```

**Try:** do the same from the VS Code Source Control view.

## Detailed worked examples

Run these from your project directory. Each combines several concepts, as exam tasks often do.

### W1. Virtual host driven by variables

**Scenario:** each web node serves its own page, with a site name set by group and a message set by host. Run playbook 3 first so the firewall allows HTTP.

```text
group_vars/webservers.yml
host_vars/node1.yml
host_vars/node2.yml
templates/vhost.conf.j2
vhost.yml
```

`group_vars/webservers.yml`:

```yaml
---
site_name: portal
site_admin: admin@example.com
```

`host_vars/node1.yml` (use different text for node2):

```yaml
---
site_message: Primary server
```

`templates/vhost.conf.j2`:

```jinja
# {{ ansible_managed }}
<VirtualHost *:80>
    ServerName {{ ansible_facts['fqdn'] }}
    ServerAdmin {{ site_admin }}
    DocumentRoot /var/www/{{ site_name }}
</VirtualHost>
```

`vhost.yml`:

```yaml
---
- name: Deploy virtual host
  hosts: webservers
  tasks:
    - name: Install Apache
      ansible.builtin.dnf:
        name: httpd

    - name: Document root
      ansible.builtin.file:
        path: "/var/www/{{ site_name }}"
        state: directory
        mode: "0755"

    - name: Page
      ansible.builtin.copy:
        content: "{{ site_message | default('No message set') }}\n"
        dest: "/var/www/{{ site_name }}/index.html"
        mode: "0644"

    - name: Virtual host file
      ansible.builtin.template:
        src: templates/vhost.conf.j2
        dest: "/etc/httpd/conf.d/{{ site_name }}.conf"
        mode: "0644"
      notify: Restart httpd

    - name: Start Apache
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true

  handlers:
    - name: Restart httpd
      ansible.builtin.service:
        name: httpd
        state: restarted
```

**Run and check:**

```bash
ansible-playbook vhost.yml
curl http://node1/    # expect: Primary server
```

**Common mistakes:** quoting is required when a value starts with `{{`. An older vhost on port 80 that sorts earlier in `conf.d` can answer instead of yours.

### W2. Inventory report with a template

**Scenario:** write one report listing every host, its groups, memory and disks.

`templates/report.j2`:

```jinja
REPORT FOR {{ groups['all'] | length }} HOSTS
{% for host in groups['all'] | sort %}
{% set facts = hostvars[host]['ansible_facts'] %}
{{ host }}
  groups: {{ hostvars[host]['group_names'] | join(', ') }}
  memory: {{ facts['memtotal_mb'] }} MB
  disks: {{ facts['devices'].keys() | select('match', '^(sd|vd|nvme)') | sort | join(', ') }}
{% if facts['memtotal_mb'] < 2048 %}
  note: low memory
{% endif %}
{% endfor %}
```

```yaml
---
- name: Build report
  hosts: all
  tasks:
    - name: Write report on dev
      ansible.builtin.template:
        src: templates/report.j2
        dest: /root/report.txt
        mode: "0600"
      when: "'dev' in group_names"
```

**Check:** `ansible dev -b -m command -a "cat /root/report.txt"`

**Common mistake:** `--limit node1` leaves node2 without facts, so the template fails.

### W3. Packages chosen by group

```yaml
---
- name: Group driven packages
  hosts: all
  vars:
    packages_by_group:
      dev: [git, gcc]
      test: [tmux]
      webservers: [httpd, mod_ssl]
  tasks:
    - name: Install matching sets
      ansible.builtin.dnf:
        name: "{{ item.value }}"
        state: present
      loop: "{{ packages_by_group | dict2items }}"
      loop_control:
        label: "{{ item.key }}"
      when: item.key in group_names
```

**Expected:** node1 handles `dev` and `webservers` and skips `test`. node2 handles `test` and `webservers` and skips `dev`.

**Common mistake:** writing `{{ }}` inside `when`; it is already an expression.

### W4. Deploy an archive with recovery

**Scenario:** download and unpack site content, report a failure clearly, and always log the attempt.

Prepare the artifact on control (Apache must be serving there):

```bash
mkdir -p /tmp/site && echo "Release 1" > /tmp/site/release.html
sudo mkdir -p /var/www/html/files
sudo tar -czf /var/www/html/files/site.tar.gz -C /tmp/site release.html
sudo restorecon -Rv /var/www/html/files
```

```yaml
---
- name: Deploy release
  hosts: webservers
  vars:
    release_url: http://control/files/site.tar.gz
  tasks:
    - name: Deploy with recovery
      block:
        - name: Download
          ansible.builtin.get_url:
            url: "{{ release_url }}"
            dest: /tmp/site.tar.gz
            mode: "0644"

        - name: Unpack
          ansible.builtin.unarchive:
            src: /tmp/site.tar.gz
            dest: /var/www/html
            remote_src: true
      rescue:
        - name: Show the reason
          ansible.builtin.debug:
            msg: "{{ ansible_failed_task.name }} failed: {{ ansible_failed_result.msg }}"
      always:
        - name: Log the attempt
          ansible.builtin.command: logger "release deployment attempted"
          changed_when: false
```

**Test the failure path:** `ansible-playbook release.yml -e release_url=http://control/files/missing.tar.gz`. The recap should show `rescued=1`.

### W5. A single encrypted value

**Scenario:** keep one secret encrypted inside an otherwise readable variables file. Reuse `secret.txt` from playbook 9.

```bash
mkdir -p vars
echo "---" > vars/app.yml
echo "db_user: appuser" >> vars/app.yml
ansible-vault encrypt_string --vault-password-file secret.txt 'Practice123' --name db_password >> vars/app.yml
```

```yaml
---
- name: Write application config
  hosts: dev
  vars_files:
    - vars/app.yml
  tasks:
    - name: Config file
      ansible.builtin.copy:
        content: |
          user={{ db_user }}
          password={{ db_password }}
        dest: /etc/app.conf
        mode: "0600"
      no_log: true
```

**Run:** `ansible-playbook app.yml --vault-password-file secret.txt`

**Common mistakes:** leaving out `no_log`, or giving the config file a world-readable mode.
