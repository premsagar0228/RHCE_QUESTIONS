# EX294 / RHCE — Question Sets Extracted from the Supplied Materials

**Purpose:** question-only revision pack. Solutions have been intentionally omitted so the tasks can be attempted independently.

## Source and fidelity notes

1. **RHCE 9 (EX 294) Exam Sample Paper Solution (14-page PDF):** the numbered task statements below are transcribed from the supplied PDF. Obvious line-wrap artifacts have been joined, but the task wording, values, paths, host groups and requirements are retained. Source typos and inconsistencies are not silently corrected.
2. **RHCE 9 / EX294 Geuni practice exam (supplied interactive HTML / clean guide):** the 17 tasks are reproduced from the task statements in the supplied interactive source. The original contains typos and, in at least one case, a mismatch between the task prose and sample solution; this document preserves the task prose.
3. **EX294 Clean Study Guide (Pass4Success-based DOCX):** the supplied file explicitly says it is a study-oriented summary, not a verbatim copy of the underlying third-party question page. Its 20 question summaries are therefore listed separately as **source-summary wording**, not represented as exact original questions.

These are practice materials, not official Red Hat exam questions or a guarantee of what will appear on a live exam.

---

# Set A — RHCE 9 (EX 294) Exam Sample Paper Solution PDF

## Exam conditions and instructions from the paper

- Max. Marks: 300; Passing Score: 70% = 210/300; Time: 4 Hours (240 Minutes).
- Ensure that all tasks are implemented with firewalld and SELinux enabled.
- Your server should be able to survive the reboot.
- There will be one controller machine (ansible server) and 5 managed nodes.
- You will be provided with the root login and root password, and you have to create playbooks via `vikasnehra` user.
- Login on the controller node with root user account then switch to `vikasnehra` user account.
- Create all playbooks in `/home/vikasnehra/ansible` if the playbook path is not well-defined in the question.
- Create config and inventory file in `/home/vikasnehra/ansible`.
- Create a roles directory in `/home/vikasnehra/ansible`.

## Question 1 — Install and configure Ansible

Install and configure Ansible on the control node (`ansible-server`):

 a) Install the required packages.

 b) Create a static inventory file called `/home/vikasnehra/ansible/inventory` so that:
   - node1 is a member of the dev host group.
   - node2 is a member of the test host group.
   - node3 and node4 are the members of the prod host group.
   - node5 is a member of the balancers host group.

 c) The prod group is a member of the webservers host group.

 d) Create a configuration file called `/home/vikasnehra/ansible/ansible.cfg` so that:
   - The host inventory file is `/home/vikasnehra/ansible/inventory`.
   - The default content collections directory is `/home/vikasnehra/ansible/mycollection`.
   - The default roles directory is `/home/vikasnehra/ansible/roles`.

## Question 2 — Create and run an Ansible ad-hoc command

Create and run an Ansible ad-hoc command. As a system administrator, you will need to install software on the managed nodes:

 a) Create a shell script called `yum-repo.sh` that runs Ansible ad-hoc commands to create the yum repositories on each of the managed nodes as per the following details.

 b) NOTE: you need to create 2 repos (BaseOS & AppStream) in the managed nodes.

**BaseOS:**
- name: BaseOS
- baseurl: `file:///mnt/BaseOS/`
- description: Base OS Repo
- gpgcheck: yes
- enabled: yes
- key: `file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release`

**AppStream:**
- name: AppStream
- baseurl: `file:///mnt/AppStream/`
- description: AppStream Repo
- gpgcheck: yes
- enabled: yes
- key: `file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release`

## Question 3 — Package management

Create a playbook called `/home/vikasnehra/ansible/packages.yml` that:

 a) Installs the php and mariadb packages on hosts in the dev, test, and prod host groups only.

 b) Installs the RPM Development Tools package group on hosts in the dev host group only.

 c) Updates all packages to the latest version on hosts in the dev host group only.

## Question 4 — Timesync system role

Install the RHEL system roles package and create a playbook called `/home/vikasnehra/ansible/timesync.yml` that:

 a) Runs on all the managed hosts.

 b) Uses the timesync role.

 c) Configures the role to use the time server `172.25.254.250`.

 d) Configures the role to set the iburst parameter as enabled.

## Question 5 — Create an Apache role

Create a role called `apache` in `/home/vikasnehra/ansible/roles` with the following requirements:

 a) The httpd package should be installed, httpd service should be enabled on boot, and started.

 b) The firewall is enabled and running with a rule to allow access to the web server.

 c) A template file `index.html.j2` exists (you have to create this file) and is used to create the file `/var/www/html/index.html` with the following output: `Welcome to HOSTNAME on IPADDRESS`, where HOSTNAME is the fully qualified domain name of the managed node and IPADDRESS is the IP address of the managed node.

 d) Create a playbook called `/home/vikasnehra/ansible/apache-role.yml` that uses this role as follows: The playbook runs on hosts in the webservers host group.

## Question 6 — Install roles using Ansible Galaxy requirements

Use Ansible Galaxy with the requirements file called `/home/vikasnehra/ansible/roles/requirements.yml` to download and install roles to `/home/admin/ansible/roles` from the following URLs:

 a) `https://galaxy.ansible.com/download/zabbix-zabbix-1.0.6.tar.gz` — The name of this role should be `zabbix`.

 b) `https://galaxy.ansible.com/download/openafs_contrib-openafs-1.9.0.tar.gz` — The name of this role should be `security`.

 c) `https://galaxy.ansible.com/download/mafalb-squid-0.2.0.tar.gz` — The name of this role should be `squid`.

## Question 7 — Use the squid role

Create a playbook called `squid.yml` as per the following details:

 a) The playbook contains a play that runs on hosts in the balancers host group and uses the squid role present in your machine.

## Question 8 — Webtest directory and symbolic link

Create a playbook called `test.yml` as per the following details:

 a) The playbook runs on managed nodes in the test host group.

 b) Create the directory `/webtest` with the group ownership `webtest` group and having the regular permissions rwx for the owner and group and rx for the others.

 c) Apply the special permissions: set group ID.

 d) Symbolically link `/var/www/html/webtest` to `/webtest` directory.

 e) Create the file `/webtest/index.html` with a single line of text that reads: `Testing`.

## Question 9 — Create an Ansible Vault

Create an Ansible vault to store user passwords with the following conditions:

 a) The name of the vault is `vault.yml`.

 b) The vault contains two variables, `dev_pass` with value as `redhat` and `mgr_pass` with value as `linux` respectively.

 c) The password to encrypt and decrypt the vault is `nehraclasses`.

 d) The password is stored in the file `/home/vikasnehra/ansible/password.txt` file.

## Question 10 — Generate hosts files

 a) Download an initial template file called `hosts.j2` from the URL `http://classroom.example.com/content/hosts.j2` to `/home/vikasnehra/ansible/` directory. Complete the template so that it can be used to generate a file with a line for each inventory host in the same format as `/etc/hosts`.

 b) Create a playbook called `gen_hosts.yml` that uses this template to generate the file `/etc/myhosts` on hosts in the dev host group.

 c) When completed, the file `/etc/myhosts` on hosts in the dev host group should have a line for each managed host:

```text
127.0.0.1 localhost localhost.localdomain localhost4 localhost4.localdomain4
::1      localhost localhost.localdomain localhost6 localhost6.localdomain6
192.168.10.x node1.example.com node1
192.168.10.y node2.example.com node2
192.168.10.z node3.example.com node3
192.168.10.a node4.example.com node4
192.168.10.b node5.example.com node5
```

## Question 11 — Hardware report

Create a playbook called `hwreport.yml` that produces an output file called `/root/hwreport.txt` on all of the managed nodes with the following information:

 a) Inventory hostname.

 b) Total memory in MB.

 c) BIOS version.

Each line of the output file contains a single key-value pair.

## Question 12 — Group-specific `/etc/issue`

Create a playbook called `/home/vikasnehra/ansible/issue.yml` as per the following requirements:

 a) The playbook runs on all inventory hosts.

 b) The playbook replaces the contents of `/etc/issue` with a single line of text as:
   - On hosts in the dev host group, the line reads: Development.
   - On hosts in the test host group, the line reads: Test.
   - On hosts in the prod host group, the line reads: Production.

## Question 13 — Rekey an existing Ansible Vault

Rekey an existing Ansible vault as per the following conditions:

 a) Use the `vault.yml` file which have you created earlier.

 b) Set the new vault password as `ansible`.

 c) The vault remains in an encrypted state with the new password.

## Question 14 — Create user accounts

Create user accounts. A list of users to be created can be found in the file called `user_list.yml` which you should download from `http://classroom.example.com/content/user_list.yml` and save to `/home/vikasnehra/ansible/` directory. Using the password vault created elsewhere in this exam, create a playbook called `create_user.yml` that creates user accounts as follows:

 a) Users with a job description of developer should be created on managed nodes in the dev and test host groups assigned the password from the `dev_pass` variable and is a member of supplementary group `devops`.

 b) Users with a job description of manager should be created on managed nodes in the prod host group assigned the password from the `mgr_pass` variable and is a member of supplementary group `opsmgr`.

 c) Passwords should use the SHA512 hash format. Your playbook should work using the vault password file created elsewhere in this exam.

## Question 15 — Configure cron jobs

Create `/home/vikasnehra/ansible/cron.yml` playbook as per the following requirements:

 a) This playbook runs on all managed nodes in the hostgroup.

 b) Configure cronjob, which runs every 2 minutes and executes the following commands: `logger "EX294 exam in progress"` and run as user `natasha`.

## Question 16 — Create and use a logical volume

Create a playbook called `/home/vikasnehra/ansible/lvm.yml` that runs on all the managed nodes and does the following:

 a) Creates a logical volume with the following requirements:
   - The logical volume is created in the research volume group.
   - The logical volume name is `data`.
   - The logical volume size is 1200 MiB.
   - Format the logical volume with the ext4 file-system.
   - If the requested logical volume size cannot be created, the error message `could not create logical volume of that size` should be displayed and size 800 MiB should be used instead.
   - If the volume research does not exist, the error message `volume group does not exist` should be displayed.
   - Don’t mount the logical volume in any way.

## Question 17 — Create and use partitions

Create `/home/vikasnehra/ansible/partition.yml`, which will create partitions on all the managed nodes:

 a) After vdb creating a 1200M primary partition, partition number 1, and format it into ext4 filesystem.

 b) On the prod group to permanently mount the partition to `/srv` directory.

 c) If there is not enough disk space, give prompt information `Could not create partition of that size` and create a 800M partition.

 d) If vdb does not exist, a prompt message will be given `this disk does not exist.`

## Question 18 — SELinux system role

Using a selinux role create a `selinux.yml` playbook with the following conditions:

 a) Configure on all managed hosts to set the default selinux mode as permissive.

 b) Verify the selinux mode on all the nodes using ansible ad-hoc command.

 c) Create another copy of the `selinux.yml` playbook with the name as `selinux2.yml` and make changes there in it to configure the selinux default mode as enforcing for all the managed nodes.

 d) Execute the `selinux2.yml` playbook using ansible navigator.

 e) Verify the selinux mode on all the node machines.

---

# Set B — Geuni RHCE 9 / EX294 Practice Exam (17 tasks)

**Note:** The task statements below are taken from the supplied interactive practice exam. Source spellings such as “gorup”, “gorup”, “contests” and the source's inconsistent cron target are retained where practical; formatting has been normalized for readability.

## Lab environment and inventory

| FQDN | Role | IP | Purpose |
|---|---|---|---|
| control.lab.example.com | control | 172.25.250.254 | Ansible control node |
| classroom.lab.example.com | classroom | 172.25.250.254 | Materials |
| content.lab.example.com | content | 172.25.250.254 | YUM repository |
| node1.lab.example.com | node1 | 172.25.250.9 | Managed node |
| node2.lab.example.com | node2 | 172.25.250.10 | Managed node |
| node3.lab.example.com | node3 | 172.25.250.11 | Managed node |
| node4.lab.example.com | node4 | 172.25.250.12 | Managed node |
| node5.lab.example.com | node5 | 172.25.250.13 | Managed node / balancer |
| utility.lab.example.com | utility | 172.25.250.220 | Utility |

## Question 1 — Install and configure Ansible

Install and configure Ansible on the control node `control.lab.example.com` as follows:

- Install the required packages.
- Create a static inventory file called `/home/greg/ansible/inventory` so that: node1 is a member of the dev host group; node2 is a member of the test host group; node3 and node4 are members of the prod host group; node5 is a member of the balancers host group; the prod group is a member of the webservers host group.
- Create a configuration file called `/home/greg/ansible/ansible.cfg` so that the host inventory file is `/home/greg/ansible/inventory`, the default roles directory is `/home/greg/ansible/roles`, and the default content collections directory is `/home/greg/ansible/mycollection`.
- During the exam, ansible-navigator is available for use. When using ansible-navigator, make sure to log in to Podman beforehand.

## Question 2 — Create yum repositories

As a system administrator, you will need to install software on the managed nodes.

Create the playbook `/home/greg/ansible/yum_repo.yml` which creates the following yum repositories on each of the managed nodes:

**Repository1:**
- The name of repository is `EX294_BASE`.
- The description is `EX294 base software`.
- The base URL is `http://content/rhel9.0/x86_64/dvd/BaseOS`.
- GPG signature checking is enabled.
- The GPG key URL is `http://content/rhel9.0/x86_64/dvd/RPM-GPG-KEY-redhat-release`.
- The repository is enabled.

**Repository2:**
- The name of repository is `EX294_STREAM`.
- The description is `EX294 stream software`.
- The base URL is `http://content/rhel9.0/x86_64/dvd/AppStream`.
- GPG signature checking is enabled.
- The GPG key URL is `http://content/rhel9.0/x86_64/dvd/RPM-GPG-KEY-redhat-release`.
- The repository is enabled.

## Question 3 — Install packages

Create a playbook called `/home/greg/ansible/packages.yml` that:

- Installs the php and mariadb packages on hosts in the dev, test and prod host groups.
- Installs the RPM development Tools packages group on hosts in the dev host group.
- Updates all packages to the latest version on hosts in the dev host group.

## Question 4 — Use a role (SELinux)

Create a playbook called `/home/greg/ansible/selinux.yml` that:

- Runs on all managed nodes.
- Uses a selinux role.
- Configures SELinux policy as targeted.
- Sets SELinux state as enforcing.

## Question 5 — Install a collection

Install the following collection artifacts available from `http://classroom/materials/` to control:

- `redhat-insights-1.0.7.tar.gz`
- `community-general-5.5.0.tar.gz`
- `redhat-rhel_system_roles-1.19.3.tar.gz`

The collections should be installed into the default collections directory `/home/greg/ansible/mycollection`.

## Question 6 — Install roles using Ansible Galaxy

Use Ansible Galaxy with a requirements file called `/home/greg/ansible/roles/requirements.yml` to download and install roles to the default `/home/greg/ansible/roles` from the following URLs:

- `http://classroom/materials/haproxy.tar` — The name of this role should be `balancer`.
- `http://classroom/materials/phpinfo.tar` — The name of this role should be `phpinfo`.

## Question 7 — Create and use a role

Create a role called `apache` in `/home/greg/ansible/roles` with the following requirements:

- The httpd package is installed, enabled on boot, and started.
- The firewall is enabled and running with a rule to allow access to the web server.
- A template file `index.html.j2` exists and is used to create `/var/www/html/index.html` with the following output: `Welcome to HOSTNAME on IPADDRESS`, where HOSTNAME is the fully qualified domain name of the managed node and IPADDRESS is the IP address of the managed node.

Create a playbook called `/home/greg/ansible/apache.yml` that uses this role. The playbook runs on hosts in the webservers host group.

## Question 8 — Use roles from Ansible Galaxy

Create a playbook called `/home/greg/ansible/roles.yml` with the following requirements:

- The playbook contains a play that runs on hosts in the balancers host group and uses the `balancer` role.
- This role configures a service to load balance web server requests between hosts in the webservers host group.
- Browsing to hosts in the balancers host group (for example `http://172.25.250.13`) produces the following output: `Welcome to node3.lab.example.com on 172.25.250.11`.
- Reloading the browser produces output from the alternate web server: `Welcome to node4.lab.example.com on 172.25.250.12`.
- The playbook contains a play that runs on hosts in the webservers host group and uses the `phpinfo` role.
- Browsing to hosts in the webservers host group with the URL `/hello.php` produces `Hello PHP World from FQDN`, where FQDN is the fully qualified domain name of the host, along with PHP configuration details including the installed PHP version.
- For example, `http://172.25.250.11/hello.php` produces `Hello PHP World from node3.lab.example.com`; `http://172.25.250.12/hello.php` produces `Hello PHP World from node4.lab.example.com`.

## Question 9 — Create and use a logical volume

Create a playbook called `/home/greg/ansible/lv.yml` that runs on all managed nodes and does the following:

Create a logical volume with these requirements:

- The logical volume is created in the research volume gorup.
- The logical volume name is `data`.
- The logical volume size is 1500 MiB.
- Formats the logical volume with the ext4 filesystem.
- If the requested logical volume size cannot be created the error message `Cloud not create logical volume of that size` should be displayed and the size 800 MiB should be used instead.
- If the volume group research does not exist, the error message `Volume group does not exist` should be displayed.
- Does NOT mount the logical volume in any way.

## Question 10 — Generate a hosts file

- Download an initial template file from `http://classroom/materials/hosts.j2` to `/home/greg/ansible`.
- Complete the template so that it can be used to generate a file with a line for each inventory host in the same format as `/etc/hosts`.
- Download the file from `http://classroom/materials/hosts.yml` to `/home/greg/ansible`.
- This playbook will use the template to generate the file `/etc/myhosts` on hosts in the dev host group.
- Do not make any changes to the play book.
- When the playbook is run, the file `/etc/myhosts` on hosts in the dev host group should have a line for each managed host.
- NOTE: The order in which the inventory host names appear is not important.

## Question 11 — Modify file content

Create a playbook called `/home/greg/ansible/issue.yml` as follows:

- The playbook runs on all inventory hosts.
- The playbook replaces the contents of `/etc/issue` with a single line of text as follows:
  - On hosts in the dev host group, the line reads: `Development`.
  - On hosts in the test host group, the line reads: `Test`.
  - On hosts in the prod host group, the line reads: `Production`.

## Question 12 — Create a web content directory

Create a playbook called `/home/greg/ansible/webcontent.yml` as follows:

- The playbook runs on managed nodes in the dev host group.
- Create the directory `/webdev` with the following requirements:
  - It is owned by the webdev group.
  - It has regular permissions: owner=read+write+execute, group=read+write+execute, other=read+execute.
  - It has special permissions: set group ID.
- Symbolically link `/var/www/html/webdev` to `/webdev`.
- Create the file `/webdev/index.html` with a single line of text that reads: `Development`.
- Browsing this directory on hosts in the dev host group (for example `http://172.25.250.9/webdev/`) produces the output `Development`.

## Question 13 — Generate a hardware report

Create a playbook called `/home/greg/ansible/hwreport.yml` that produces an output file called `/root/hwreport.txt` on all managed nodes with the following information:

- Inventory host name.
- Total memory in MB.
- BIOS version.
- Size of disk device vda.
- Size of disk device vdb.
- Each line of the output file contains a single key=value pair.

Your playbook should:

- Download the file from `http://classroom/materials/hwreport.empty` and save it as `/root/hwreport.txt`.
- Modify `/root/hwreport.txt` with the correct values.
- If a hardware item does not exist, the associated value should be set to `NONE`.

## Question 14 — Create a password vault

Create an Ansible vault to store user passwords as follows:

- The name of the vault is `/home/greg/ansible/locker.yml`.
- The vault contains two variables with names: `pw_developer` with value `Imadev`; `pw_manager` with value `Imamgr`.
- The password to encrypt and decrypt the vault is `whenyouwlshuponastar`.
- The password is stored in the file `/home/greg/ansible/secret.txt`.

## Question 15 — Create user accounts

- Download a list of users to be created from `http://classroom/materials/user_list.yml` and save it to `/home/greg/ansible`.
- Using the password vault `/home/greg/ansible/locker.yml` created elsewhere in this exam, create a playbook called `/home/greg/ansible/users.yml` that creates user accounts as follows:
  - Users with a job description of developer should be created on managed nodes in the dev and test host groups, assigned the password from the `pw_developer` variable, have password that expire after 30 days, and be a member of supplementary group `devops`.
  - Users with a job description of manager should be created on managed nodes in the prod host group, assigned the password from the `pw_manager` variable, have password that expire after 30 days, and be a member of supplementary group `opsmgr`.
  - Password should use the SHA512 hash format.
- Your playbook should work using the vault password file `/home/greg/ansible/secret.txt` created elsewhere in this exam.

## Question 16 — Rekey an Ansible vault

Rekey an existing Ansible vault as follows:

- Download the Ansible vault from `http://classroom/materials/salaries.yml` to `/home/greg/ansible`.
- The current vault password is `insecure4sure`.
- The new vault password is `bbe2de98389b`.
- The vault remains in an encrypted state with the new password.

## Question 17 — Configure a cron job

Create a playbook called `/home/greg/ansible/cron.yml` that runs on hosts in the dev host group and creates a cron job for user natasha as follows:

- The user natasha must configure a cron job that runs every 2 minutes and executes `logger "EX294 in progress"`.

**Source note:** the supplied sample solution shown in the interactive source targets `test` and uses a different logger string; this question section preserves the task prose (`dev` and `EX294 in progress`).

---

# Set C — EX294 Clean Study Guide (Pass4Success-based DOCX): 20 question summaries

**Important:** the supplied DOCX explicitly states it is a study-oriented summary and not a verbatim copy of the underlying third-party source. The entries below are the question summaries as they appear in that supplied guide, not exact original question wording.

1. **Web development directory and Apache content:** Build a playbook for the dev hosts that creates `/webdev` with the required ownership, permissions and setgid behavior, links it into the Apache document tree, and serves an index page containing the required development text. The source solution also addresses SELinux labeling, firewall access and httpd service management.
2. **Ansible Vault password file and variables:** Create an Ansible Vault containing development and manager password variables and use a separate password file for automation.
3. **Galaxy roles and role-based deployment:** Create a roles requirements file and a playbook that installs/uses HAProxy-style and PHP roles on the requested host groups. Validate the proxy behavior with curl.
4. **Vault rekey:** Download an existing encrypted vault, use the supplied current password and replace it with a new password while keeping the vault encrypted.
5. **User creation from a supplied YAML list:** Download a user list, use Vault variables for passwords, create developer users on dev/test and manager users on prod, assign supplementary groups, and use SHA-512 password hashing.
6. **Ansible control-node configuration:** Configure ansible.cfg, inventory and roles_path for a sandy-based control node. Define dev, test, proxy and prod groups and make prod a child of webservers. Configure remote-user and privilege escalation settings.
7. **Ansible configuration for another control user:** Prepare a bob-based control-node setup with an inventory, roles path, remote user and a concurrency/forks requirement. Organize the five nodes into the requested host groups.
8. **Hardware report:** Create `/root/hwreport.txt` on managed nodes using Ansible facts for hostname, memory, BIOS and disk sizes. Missing hardware values must be represented as NONE.
9. **Web development directory — alternate occurrence:** Repeat the Apache/webdev scenario: directory permissions and group ownership, symbolic link, index content, SELinux handling, firewall and service configuration.
10. **Load balancer and PHP roles:** Create a playbook using a balancer role for the balancer hosts and a PHP role for webservers. Validate that requests alternate between webservers and that the PHP endpoint displays each host's FQDN.
11. **Ad-hoc yum repository configuration:** Create an executable shell script that invokes Ansible's yum_repository module to configure two repositories, including descriptions, BaseOS/AppStream URLs, GPG checking, GPG keys and enabled state.
12. **Dynamic MOTD by inventory group:** Create a playbook that replaces `/etc/motd` and displays a group-specific welcome message incorporating each managed host's FQDN.
13. **Conditional logical-volume creation:** Create an LV with the requested size when sufficient space exists; otherwise report the shortage and create the smaller requested LV. If the volume group is absent, report that condition. Format resulting LVs with XFS and do not mount them.
14. **Hardware specs template/file:** Start from a `specs.empty` file containing placeholders for host, memory, BIOS and disk sizes. Copy it to managed nodes and replace the placeholders using Ansible facts.
15. **Jinja2 hosts template:** Create a Jinja2 template representing the inventory hosts and deploy it to the requested development node. Node ordering is not important.
16. **Ansible configuration — repeated scenario:** Configure sandy's Ansible environment, including roles path, inventory path, simultaneous-host capacity, remote user, inventory groups and the webservers child group.
17. **Conditional LV creation — repeated scenario:** Repeat the logical-volume task involving a 1500 MiB target, an 800 MiB fallback, a missing-volume-group message, XFS formatting and no mounting.
18. **Scheduled date job:** Create a playbook that configures a recurring system job named `datejob` to append the date to `/root/datefile` at noon each day.
19. **Group-based `/etc/issue`:** Create a playbook that writes different login-banner text to `/etc/issue` depending on whether a host belongs to dev, test or prod.
20. **Create and rekey an encrypted Vault:** Create an empty encrypted Vault with an initial password and then rekey it to the requested replacement password. The source marks option B as the answer.

---

## Quick index by task pattern

- Control node, inventory and `ansible.cfg`: Set A Q1; Set B Q1; Set C Q6–Q7 and Q16.
- Repositories and packages: Set A Q2–Q3; Set B Q2–Q3; Set C Q11.
- System roles / SELinux / timesync: Set A Q4 and Q18; Set B Q4.
- Apache / web content / firewalld: Set A Q5 and Q8; Set B Q7 and Q12; Set C Q1 and Q9.
- Galaxy roles and collections: Set A Q6–Q7; Set B Q5–Q8; Set C Q3 and Q10.
- Vault and users: Set A Q9, Q13–Q14; Set B Q14–Q16; Set C Q2, Q4–Q5, Q20.
- Jinja2 and facts: Set A Q10–Q11; Set B Q10 and Q13; Set C Q8 and Q14–Q15.
- Cron / scheduling: Set A Q15; Set B Q17; Set C Q18.
- LVM / partitioning: Set A Q16–Q17; Set B Q9; Set C Q13 and Q17.

## Important version and accuracy reminder

The materials are not one unified exam blueprint. They use different usernames (`vikasnehra`, `greg`, `sandy`, `bob`), different repository locations, role names, collection versions, filesystem types, host-group assignments and sometimes conflicting task/solution text. Keep each set separate when practising. Follow the exact task statement and environment presented in your own lab or exam; do not combine values across sets.
