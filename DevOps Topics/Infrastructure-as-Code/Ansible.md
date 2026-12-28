# ANSIBLE COMPLETE NOTES
## Beginner to Advanced | Real-Time DevOps Automation

**Author:** DevOpsByRaham  
**Technology:** Ansible, Linux, AWS, Python, YAML, Jenkins, Terraform, Tomcat  
**Level:** Beginner → Intermediate → Advanced

---

## ABOUT THIS HANDBOOK

This handbook covers Ansible from fundamentals to production-style automation.

You will learn how to:
- Configure multiple servers.
- Install and manage packages.
- Automate application deployments.
- Write reusable YAML playbooks.
- Manage users, services and files.
- Provision AWS EC2 instances.
- Create reusable Ansible roles.
- Secure secrets using Ansible Vault.
- Integrate Ansible with Jenkins.
- Deploy applications to multiple environments.

## TABLE OF CONTENTS

1. Ansible Introduction
2. Ansible Architecture
3. Ansible Installation
4. Inventory Configuration
5. SSH Authentication
6. Ad Hoc Commands
7. Ansible Modules
8. Playbooks
9. Facts and Setup Module
10. Error Handling
11. Tags
12. Variables
13. AWS EC2 Provisioning
14. Handlers
15. Conditions
16. Command vs Shell vs Raw
17. Debug Module
18. Jinja2 Templates
19. Lineinfile Module
20. Copy and Fetch Modules
21. Lookups
22. Execution Strategies
23. Async and Polling
24. Ansible Roles
25. Ansible Galaxy
26. Ansible Vault
27. LAMP Stack Automation
28. Web and Application Server Deployment
29. Jenkins Integration
30. End-to-End CI/CD Project
31. Production Best Practices
32. Troubleshooting
33. Interview Questions
34. Quick Revision

---

# MODULE 1: ANSIBLE INTRODUCTION

## 1. What is Ansible?

Ansible is an open-source configuration management and automation tool.

It helps us automate repetitive tasks across multiple servers.

### Why do we use Ansible?

Imagine you have 100 Linux servers.

You need to:
- Install Git.
- Install Java.
- Configure Apache.
- Create users.
- Deploy applications.
- Restart services.

Doing everything manually takes time.

Ansible automates these activities from a central machine.

### Real-world example

**Without Ansible:**

Connect to Server 1 → Install Git.

Connect to Server 2 → Install Git.

Connect to Server 3 → Install Git.

Repeat for 100 servers.

**With Ansible:**

Execute one command and manage all 100 servers.

### Important characteristics

| Property | Description |
|---|---|
| Type | Configuration Management |
| License | Open Source |
| Language | Python |
| Configuration | YAML |
| Connection | SSH for Linux |
| Architecture | Agentless |
| Automation | Playbooks |
| Reusability | Roles |
| Cloud integration | AWS, Azure, GCP |

### Ansible alternatives

1. Chef
2. Puppet
3. Salt

### History

- Ansible was created by Michael DeHaan.
- It was first released in 2012.
- Red Hat acquired AnsibleWorks in 2015.
- Ansible is now part of the Red Hat automation ecosystem.

### Important interview point

Ansible is agentless because managed Linux servers generally do not require a permanently installed Ansible agent.

However, SSH access and Python on managed nodes are normally required for most modules.

**Interview takeaway:** Ansible = Automate configuration and deployment across multiple servers.

---

# MODULE 2: ANSIBLE ARCHITECTURE

## 2. How Does Ansible Work?

Ansible uses a control node to communicate with managed nodes.

### Important components

| Component | Purpose |
|---|---|
| Control Node | Machine where Ansible runs |
| Managed Node | Server controlled by Ansible |
| Inventory | List of managed servers |
| Playbook | Automation instructions |
| Module | Performs a particular task |
| Task | One automation operation |
| SSH | Secure communication |
| Facts | Information collected from servers |
| Roles | Reusable automation structure |

### Architecture Diagram

```text
              ANSIBLE CONTROL NODE
                       |
                 INVENTORY FILE
                       |
                  PLAYBOOK
                       |
                    SSH
                       |
          -------------------------
          |           |           |
          v           v           v
       DEV-1        DEV-2        TEST-1
          |           |           |
          v           v           v
       INSTALL      CONFIGURE    DEPLOY
       PACKAGES     SERVICES     APP
```

### Important points

1. Ansible is installed on the control node.
2. Inventory contains managed server details.
3. Playbooks define the required automation.
4. SSH connects to Linux managed nodes.
5. Modules perform operations.
6. Results are returned to the control node.

### Does Ansible require Python?

- Control node: Python is required for Ansible.
- Managed Linux nodes: Python is normally required for most modules.
- `raw` can be used to perform initial operations before Python is available.

**Interview takeaway:** Control Node = Manager; Managed Node = Worker.

---

# MODULE 3: ANSIBLE INSTALLATION

## 3. Lab Environment Setup

Create five EC2 instances.

| Server | Purpose |
|---|---|
| Ansible | Control Node |
| Dev-1 | Development |
| Dev-2 | Development |
| Test-1 | Testing |
| Test-2 | Testing |

### Recommended prerequisites

- Ubuntu or Amazon Linux.
- SSH connectivity.
- Python on the control node.
- Python on managed nodes for most modules.
- Appropriate SSH permissions.
- Network access between servers.

### Step 1: Configure Hostnames

Run on the respective servers:

```bash
sudo hostnamectl set-hostname ansible
```

On other machines, use their respective names:

```bash
sudo hostnamectl set-hostname dev-1
```

```bash
sudo hostnamectl set-hostname dev-2
```

```bash
sudo hostnamectl set-hostname test-1
```

```bash
sudo hostnamectl set-hostname test-2
```

Verify:

```bash
hostname
hostname -I
```

### Step 2: Install Ansible on Control Node

For Ubuntu:

```bash
sudo apt update

sudo apt install -y ansible
```

For Amazon Linux or other distributions, follow the installation instructions appropriate to that OS and Ansible release.

Verify:

```bash
ansible --version
```

### Step 3: Verify Python

```bash
python3 --version
```

### Step 4: Verify SSH

```bash
ssh ubuntu@MANAGED_NODE_PRIVATE_IP
```

**Production note:** Use a dedicated automation user with restricted sudo permissions instead of enabling root SSH login or password authentication across all servers.

---

# MODULE 4: INVENTORY CONFIGURATION

## 4. What is Inventory?

Inventory is a file that contains the managed servers and their groups.

### Why do we use it?

- Manage multiple servers.
- Group servers by environment.
- Execute commands on specific groups.
- Organize infrastructure.

### Default inventory path

```text
/etc/ansible/hosts
```

### Create custom inventory

Create:

```bash
vim hosts.ini
```

Add:

```ini
[dev]
172.31.20.40
172.31.21.25

[test]
172.31.31.77
172.31.22.114

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/ansible-key.pem
```

Replace the IPs and SSH key path with your own environment values.

### Verify inventory

```bash
ansible-inventory -i hosts.ini --list
```

List hosts:

```bash
ansible all -i hosts.ini --list-hosts
```

Execute on development:

```bash
ansible dev -i hosts.ini -m ping
```

Execute on testing:

```bash
ansible test -i hosts.ini -m ping
```

### Inventory groups

| Group | Purpose |
|---|---|
| dev | Development servers |
| test | Testing servers |
| prod | Production servers |
| web | Web servers |
| app | Application servers |
| db | Database servers |

**Interview takeaway:** Inventory = Address book of managed servers.

---

# MODULE 5: SSH AUTHENTICATION

## 5. How Does Ansible Connect to Managed Nodes?

Ansible generally uses SSH for Linux server communication.

### Step 1: Generate SSH Key

On control node:

```bash
ssh-keygen -t ed25519
```

Follow the prompts.

### Step 2: Copy Public Key

```bash
ssh-copy-id ubuntu@DEV_PRIVATE_IP
```

Repeat for the other managed nodes.

### Step 3: Test SSH

```bash
ssh ubuntu@DEV_PRIVATE_IP
```

### Step 4: Test Ansible Connectivity

```bash
ansible all -i hosts.ini -m ansible.builtin.ping
```

Expected result:

```text
dev-1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

### Important interview points

- SSH provides secure communication.
- Private keys must be protected.
- Public keys are added to managed nodes.
- SSH host keys should be verified.
- Use `become` for privileged operations.

**Important:** The Ansible ping module is not an ICMP ping. It checks whether Ansible can communicate and execute its module on the target.

---

# MODULE 6: AD HOC COMMANDS

## 6. What are Ad Hoc Commands?

Ad hoc commands are one-time commands used to perform quick operations without creating a playbook.

### Why do we use them?

- Check connectivity.
- Install packages.
- Create files.
- Start services.
- Gather information.

### Syntax

```bash
ansible <host-pattern> -m <module> -a "<arguments>"
```

### Examples

Check connectivity:

```bash
ansible all -i hosts.ini -m ping
```

Create a file:

```bash
ansible all -i hosts.ini -m command -a "touch /tmp/file1"
```

Check directory:

```bash
ansible all -i hosts.ini -m command -a "ls -l /tmp"
```

Install Git:

```bash
ansible all -i hosts.ini -b -m package -a "name=git state=present"
```

Install Maven:

```bash
ansible all -i hosts.ini -b -m package -a "name=maven state=present"
```

Check Maven:

```bash
ansible all -i hosts.ini -m command -a "mvn --version"
```

Install Apache:

```bash
ansible all -i hosts.ini -b -m package -a "name=httpd state=present"
```

Start Apache:

```bash
ansible all -i hosts.ini -b -m service -a "name=httpd state=started"
```

Create user:

```bash
ansible all -i hosts.ini -b -m user -a "name=raham state=present"
```

Remove Git:

```bash
ansible all -i hosts.ini -b -m package -a "name=git state=absent"
```

### Important flags

| Flag | Purpose |
|---|---|
| `-m` | Specify module |
| `-a` | Specify module arguments |
| `-i` | Specify inventory |
| `-b` | Become / privilege escalation |
| `-u` | Remote username |
| `-k` | Ask for SSH password |
| `-K` | Ask for become password |
| `-v` | Verbose output |

**Interview takeaway:** Ad Hoc = Execute a quick task without writing a playbook.

---

# MODULE 7: ANSIBLE MODULES

## 7. What is a Module?

A module is a reusable unit that performs a specific automation operation.

### Why do we use modules?

Instead of writing shell commands for everything, Ansible provides dedicated modules.

### Important modules

| Module | Purpose |
|---|---|
| package | Manage packages |
| apt | Manage Debian packages |
| dnf | Manage DNF packages |
| yum | Manage YUM packages |
| service | Manage services |
| user | Manage users |
| group | Manage groups |
| copy | Copy files |
| file | Manage files and directories |
| setup | Gather facts |
| debug | Print information |
| command | Execute commands |
| shell | Execute shell commands |
| raw | Execute commands without Python module execution |
| template | Deploy Jinja2 templates |
| lineinfile | Manage lines in files |
| fetch | Download files from managed nodes |

### Important package states

| State | Meaning |
|---|---|
| present | Ensure installed |
| absent | Ensure removed |
| latest | Ensure latest available version |

### Examples

Install Git:

```bash
ansible all -i hosts.ini -b -m package \
-a "name=git state=present"
```

Install Maven:

```bash
ansible all -i hosts.ini -b -m package \
-a "name=maven state=present"
```

Start Apache:

```bash
ansible all -i hosts.ini -b -m service \
-a "name=httpd state=started"
```

Stop Apache:

```bash
ansible all -i hosts.ini -b -m service \
-a "name=httpd state=stopped"
```

Restart Apache:

```bash
ansible all -i hosts.ini -b -m service \
-a "name=httpd state=restarted"
```

Create user:

```bash
ansible all -i hosts.ini -b -m user \
-a "name=raham state=present"
```

Delete user:

```bash
ansible all -i hosts.ini -b -m user \
-a "name=raham state=absent"
```

Create group:

```bash
ansible all -i hosts.ini -b -m group \
-a "name=devops state=present"
```

Copy file:

```bash
ansible all -i hosts.ini -m copy \
-a "src=raham.txt dest=/tmp/raham.txt"
```

### Important concept: Idempotency

Idempotency means running the same automation repeatedly should maintain the desired state without making unnecessary changes.

Example:

If Git is already installed, running the following command again should not reinstall it unnecessarily.

```bash
ansible all -b -m package \
-a "name=git state=present"
```

**Interview takeaway:** Module = Reusable automation function.

---

# MODULE 8: PLAYBOOKS

## 8. What is an Ansible Playbook?

A playbook is a YAML file containing instructions to automate multiple tasks.

### Why do we use playbooks?

- Automate multiple tasks.
- Reuse automation.
- Maintain consistent configurations.
- Deploy applications.
- Configure infrastructure.

### Important characteristics

- Written in YAML.
- File extension `.yml` or `.yaml`.
- Contains one or more plays.
- Each play contains tasks, variables and other configuration.
- Tasks normally execute in the order defined.

### YAML meaning

YAML = YAML Ain't Markup Language.

### Example: First Playbook

Create:

```bash
vim playbook.yml
```

Add:

```yaml
---
- name: Configure all servers
  hosts: all
  become: true

  tasks:

    - name: Install Git
      ansible.builtin.package:
        name: git
        state: present

    - name: Install Apache
      ansible.builtin.package:
        name: httpd
        state: present

    - name: Start Apache
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true

    - name: Create user
      ansible.builtin.user:
        name: raham
        state: present

    - name: Copy HTML file
      ansible.builtin.copy:
        src: index.html
        dest: /var/www/html/index.html
        mode: '0644'
```

### Execute playbook

```bash
ansible-playbook -i hosts.ini playbook.yml
```

### Important YAML rules

1. Use spaces instead of tabs.
2. Maintain proper indentation.
3. Use key-value pairs.
4. Use lists with `-`.
5. Quote strings when necessary.
6. Use consistent indentation.

`---` marks the beginning of a YAML document. The closing `...` is optional.

### Understand playbook output

| Output | Meaning |
|---|---|
| ok | Task completed without changes |
| changed | Task modified the target |
| failed | Task failed |
| skipped | Task was skipped |
| unreachable | Host could not be reached |

**Interview takeaway:** Playbook = Automation instructions written in YAML.

---

# MODULE 9: FACTS AND SETUP MODULE

## 9. What are Ansible Facts?

Facts are system information collected from managed nodes.

### Why do we use facts?

- Identify OS.
- Identify hostname.
- Check CPU.
- Check memory.
- Perform conditional operations.

Fact gathering is enabled by default in normal plays unless disabled.

### Example

```bash
ansible all -i hosts.ini -m setup
```

Get OS family:

```bash
ansible all -i hosts.ini -m setup \
-a "filter=ansible_os_family"
```

Get CPU:

```bash
ansible all -i hosts.ini -m setup \
-a "filter=ansible_processor_vcpus"
```

Get memory:

```bash
ansible all -i hosts.ini -m setup \
-a "filter=ansible_memtotal_mb"
```

Get hostname:

```bash
ansible all -i hosts.ini -m setup \
-a "filter=ansible_nodename"
```

### Important facts

| Fact | Meaning |
|---|---|
| `ansible_nodename` | Hostname |
| `ansible_os_family` | OS family |
| `ansible_pkg_mgr` | Package manager |
| `ansible_processor_vcpus` | CPU count |
| `ansible_memtotal_mb` | Total memory |
| `ansible_memfree_mb` | Free memory |

### Playbook example

```yaml
---
- name: Display server information
  hosts: all

  tasks:
    - name: Print server information
      ansible.builtin.debug:
        msg: >
          Host: {{ ansible_nodename }},
          OS: {{ ansible_os_family }},
          Package Manager: {{ ansible_pkg_mgr }},
          CPU: {{ ansible_processor_vcpus }},
          RAM: {{ ansible_memtotal_mb }} MB
```

**Interview takeaway:** Facts = Automatically collected server information.

---

# MODULE 10: ERROR HANDLING

## 10. How Does Ansible Handle Failures?

By default, if a task fails on a host, Ansible stops executing subsequent tasks on that host for that play.

Other hosts can continue executing according to the selected strategy.

### What is ignore_errors?

It allows Ansible to continue after a task failure.

Example:

```yaml
---
- name: Error handling
  hosts: all

  tasks:
    - name: Install Git
      ansible.builtin.package:
        name: git
        state: present
      become: true

    - name: Execute a command
      ansible.builtin.command: /bin/false
      register: result
      ignore_errors: true

    - name: Continue execution
      ansible.builtin.debug:
        msg: "Playbook continued"
```

### Important interview points

- `ignore_errors` handles task failures but not every kind of execution problem.
- Avoid using it globally.
- Use `failed_when` for custom failure conditions.
- Use `changed_when` to control change reporting.
- Use `block`, `rescue` and `always` for structured error handling.

### Example: Block and Rescue

```yaml
---
- name: Error recovery
  hosts: all

  tasks:
    - name: Handle application installation
      block:

        - name: Install Apache
          ansible.builtin.package:
            name: httpd
            state: present
          become: true

      rescue:

        - name: Print error
          ansible.builtin.debug:
            msg: "Installation failed"

      always:

        - name: Print completion
          ansible.builtin.debug:
            msg: "Execution finished"
```

**Interview takeaway:** Error handling = Control what happens when automation fails.

---

# MODULE 11: TAGS

## 11. What are Ansible Tags?

Tags allow us to execute selected tasks instead of running the entire playbook.

### Why do we use tags?

Suppose your playbook contains 20 tasks.

You only want to install Git.

Instead of executing all 20 tasks, execute only the Git task.

### Example

```yaml
---
- name: Tag demonstration
  hosts: all
  become: true

  tasks:

    - name: Install Git
      ansible.builtin.package:
        name: git
        state: present
      tags:
        - git

    - name: Install Apache
      ansible.builtin.package:
        name: httpd
        state: present
      tags:
        - apache

    - name: Create user
      ansible.builtin.user:
        name: raham
        state: present
      tags:
        - users
```

### Execute single tag

```bash
ansible-playbook -i hosts.ini playbook.yml --tags git
```

### Execute multiple tags

```bash
ansible-playbook -i hosts.ini playbook.yml --tags "git,apache"
```

### Skip single tag

```bash
ansible-playbook -i hosts.ini playbook.yml --skip-tags apache
```

### Skip multiple tags

```bash
ansible-playbook -i hosts.ini playbook.yml --skip-tags "git,users"
```

### List tags

```bash
ansible-playbook -i hosts.ini playbook.yml --list-tags
```

**Interview takeaway:** Tags = Execute selected tasks.

---

# MODULE 12: VARIABLES

## 12. What are Ansible Variables?

Variables store values that can be reused throughout playbooks.

### Why do we use variables?

- Avoid hardcoding.
- Reuse values.
- Make playbooks flexible.
- Support multiple environments.

## 12.1 Static Variables

Variables defined inside the playbook.

```yaml
---
- name: Static variable example
  hosts: all
  become: true

  vars:
    package1: git
    package2: maven

  tasks:

    - name: Install Git
      ansible.builtin.package:
        name: "{{ package1 }}"
        state: present

    - name: Install Maven
      ansible.builtin.package:
        name: "{{ package2 }}"
        state: present
```

Execute:

```bash
ansible-playbook -i hosts.ini playbook.yml
```

## 12.2 Dynamic Variables / Extra Variables

Variables passed at runtime.

```yaml
---
- name: Dynamic variable example
  hosts: all
  become: true

  tasks:

    - name: Install selected package
      ansible.builtin.package:
        name: "{{ package_name }}"
        state: present
```

Execute:

```bash
ansible-playbook -i hosts.ini playbook.yml \
-e "package_name=git"
```

Change value:

```bash
ansible-playbook -i hosts.ini playbook.yml \
-e "package_name=maven"
```

### Important variable locations

| Location | Purpose |
|---|---|
| Playbook vars | Play-level variables |
| `group_vars` | Group-specific variables |
| `host_vars` | Host-specific variables |
| `vars_files` | External variable files |
| `-e` | Runtime extra variables |
| Role defaults | Default role values |

### Interview point

Ansible has a defined variable precedence order. Extra variables supplied using `-e` generally have very high precedence.

**Interview takeaway:** Variables = Reusable values that make automation flexible.

---

# MODULE 13: AWS EC2 PROVISIONING

## 13. Create EC2 Instances Using Ansible

Ansible can provision AWS infrastructure using the `amazon.aws` collection.

### Architecture

```text
ANSIBLE CONTROL NODE
         |
         v
   AWS IDENTITY
         |
         v
     BOTO3 SDK
         |
         v
     AWS APIs
         |
         v
      EC2
```

### Important components

- AWS account.
- IAM role or secure credentials.
- AWS region.
- Ansible.
- Python.
- Boto3.
- `amazon.aws` collection.

### Step 1: Configure IAM Permissions

Use an IAM role attached to the Ansible EC2 instance wherever possible.

Grant only the permissions required for EC2 provisioning, tagging, describing resources and managing the required network resources.

Avoid attaching unrestricted EC2 Full Access in production.

### Step 2: Install AWS Dependencies

On the machine executing the AWS module:

```bash
python3 -m pip install boto3 botocore
```

### Step 3: Install AWS Collection

```bash
ansible-galaxy collection install amazon.aws
```

Verify:

```bash
ansible-galaxy collection list
```

### Step 4: Verify AWS Identity

```bash
aws sts get-caller-identity
```

### Step 5: Create EC2 Playbook

Create:

```bash
vim ec2.yml
```

Add:

```yaml
---
- name: Provision EC2 instance
  hosts: localhost
  connection: local
  gather_facts: false

  tasks:

    - name: Create EC2 instance
      amazon.aws.ec2_instance:
        name: ansible-created-instance
        region: ap-south-1
        image_id: "{{ ami_id }}"
        instance_type: t3.micro
        state: present
        wait: true

      register: ec2_result

    - name: Display EC2 information
      ansible.builtin.debug:
        var: ec2_result.instances
```

### Step 6: Execute

```bash
ansible-playbook ec2.yml \
-e "ami_id=YOUR_REGION_VALID_AMI_ID"
```

### Important validation

Before executing, verify:
- AMI exists in the selected region.
- Instance type is available.
- IAM permissions are correct.
- Subnet and security group requirements are satisfied.
- EC2 quotas are available.
- Key pair requirements are met.

**Important:** This example uses the default VPC/network selection behavior. For production, explicitly configure subnet, security groups, key pair, instance profile and other required network settings.

**Interview takeaway:** Ansible + AWS Collection = Automate AWS infrastructure using playbooks.

---

# MODULE 14: HANDLERS

## 14. What are Handlers?

Handlers are special tasks that execute when another task notifies them.

### Why do we use handlers?

Suppose you modify the Apache configuration.

You need to restart Apache only when the configuration actually changes.

Handlers solve this problem.

### Example

```yaml
---
- name: Handler demonstration
  hosts: all
  become: true

  tasks:

    - name: Install Apache
      ansible.builtin.package:
        name: httpd
        state: present
      notify: Restart Apache

  handlers:

    - name: Restart Apache
      ansible.builtin.service:
        name: httpd
        state: restarted
```

### How does it work?

1. Task executes.
2. If task reports changed, handler is notified.
3. Handler runs later, normally at the end of the play.
4. If task does not change anything, handler does not run.

### Important points

- Notification and handler names must match.
- Multiple notifications to the same handler are normally consolidated.
- Handlers run only when notified.
- `meta: flush_handlers` can execute notified handlers earlier.
- `force_handlers` can be used when handlers should run even after certain task failures.

**Interview takeaway:** Handler = Execute an action only when a task changes something.

---

# MODULE 15: CONDITIONS

## 15. What are Conditions?

Conditions allow Ansible to execute tasks based on specific requirements.

### Why do we use them?

Imagine managing:
- Ubuntu servers.
- Amazon Linux servers.
- Red Hat servers.

Different operating systems may require different packages and services.

### Example: OS-based installation

```yaml
---
- name: OS-based package installation
  hosts: all
  become: true

  tasks:

    - name: Install Apache on RedHat
      ansible.builtin.dnf:
        name: httpd
        state: present
      when: ansible_os_family == "RedHat"

    - name: Install Apache on Debian
      ansible.builtin.apt:
        name: apache2
        state: present
        update_cache: true
      when: ansible_os_family == "Debian"
```

### Example: Hostname-based condition

```yaml
---
- name: Host-based installation
  hosts: all
  become: true

  tasks:

    - name: Install Git on dev-1
      ansible.builtin.package:
        name: git
        state: present
      when: ansible_nodename == "dev-1"

    - name: Install Maven on dev-2
      ansible.builtin.package:
        name: maven
        state: present
      when: ansible_nodename == "dev-2"
```

### Important concepts

| Concept | Meaning |
|---|---|
| Homogeneous | Similar server environments |
| Heterogeneous | Different server environments |
| `when` | Conditional execution |
| `ansible_os_family` | Operating system family |
| `ansible_distribution` | Distribution name |

**Interview takeaway:** Conditions = Execute tasks only when requirements match.

---

# MODULE 16: COMMAND VS SHELL VS RAW

## 16. Difference Between Command, Shell and Raw

All three can execute commands, but they behave differently.

| Module | Description |
|---|---|
| command | Executes commands without a shell |
| shell | Executes commands through a shell |
| raw | Executes remote commands without requiring Python module execution |

### 1. Command

Use for simple commands.

```yaml
- name: Check hostname
  ansible.builtin.command: hostname
```

### 2. Shell

Use when shell features are needed.

```yaml
- name: Find Java process
  ansible.builtin.shell: "ps aux | grep java"
```

### 3. Raw

Useful when Python is not yet installed on a managed node.

```yaml
- name: Check Python
  ansible.builtin.raw: "python3 --version"
```

### Important differences

| Feature | Command | Shell | Raw |
|---|---|---|---|
| Requires shell interpretation | No | Yes | Remote command environment |
| Pipes | No | Yes | Depends on remote shell |
| Variable expansion | No shell expansion | Yes | Depends on shell |
| Python module execution | Yes | Yes | No |
| Common use | Simple commands | Shell operations | Bootstrap |

### Important interview point

Do not use a fixed ranking such as `raw > command > shell`.

Choose the module based on the operation required.

Prefer dedicated Ansible modules whenever possible because they are generally more predictable and idempotent.

**Interview takeaway:** Command = Simple; Shell = Shell features; Raw = Bootstrap without Python.

---

# MODULE 17: DEBUG MODULE

## 17. What is Debug?

The debug module displays messages and variable values during playbook execution.

### Why do we use it?

- Troubleshooting.
- Print variable values.
- Validate facts.
- Understand playbook execution.

### Example

```yaml
---
- name: Debug example
  hosts: all

  tasks:

    - name: Print welcome message
      ansible.builtin.debug:
        msg: "Welcome to DevOpsByRaham"
```

### Print facts

```yaml
- name: Print hostname
  ansible.builtin.debug:
    msg: "My hostname is {{ ansible_nodename }}"
```

### Print complete variable

```yaml
- name: Display all facts
  ansible.builtin.debug:
    var: ansible_facts
```

**Interview takeaway:** Debug = Print information during playbook execution.

---

# MODULE 18: JINJA2 TEMPLATES

## 18. What is Jinja2?

Jinja2 is a templating engine used by Ansible to generate dynamic configuration files.

### Why do we use it?

Imagine you have 50 web servers.

Each server requires a different hostname and IP address inside its configuration file.

Instead of creating 50 files, use one template.

### Example

Create:

```bash
vim index.html.j2
```

Add:

```html
<html>
<body>
    <h1>Welcome to {{ ansible_nodename }}</h1>
    <p>Operating System: {{ ansible_os_family }}</p>
</body>
</html>
```

### Playbook

```yaml
---
- name: Deploy dynamic HTML
  hosts: all
  become: true

  tasks:

    - name: Deploy HTML template
      ansible.builtin.template:
        src: index.html.j2
        dest: /var/www/html/index.html
        mode: '0644'
```

### Important concepts

| Syntax | Purpose |
|---|---|
| `{{ variable }}` | Print variable |
| `{% if %}` | Conditional logic |
| `{% for %}` | Loop |
| `| default()` | Default filter |
| `| upper` | Convert to uppercase |

**Interview takeaway:** Jinja2 = Generate dynamic configuration files.

---

# MODULE 19: LINEINFILE MODULE

## 19. What is Lineinfile?

The lineinfile module manages a particular line in an existing file.

### Why do we use it?

- Add configuration lines.
- Modify configuration.
- Remove unwanted lines.
- Maintain consistent configuration.

### Example

Add a line:

```yaml
---
- name: Update configuration
  hosts: all
  become: true

  tasks:

    - name: Add welcome message
      ansible.builtin.lineinfile:
        path: /tmp/file1
        line: "Welcome to DevOpsByRaham"
        create: true
```

### Replace an existing line

```yaml
- name: Replace port configuration
  ansible.builtin.lineinfile:
    path: /etc/example.conf
    regexp: '^port='
    line: 'port=8080'
    backup: true
```

### Important parameters

| Parameter | Purpose |
|---|---|
| path | File path |
| line | Desired line |
| regexp | Pattern to find |
| state | present or absent |
| backup | Create backup |
| create | Create file if missing |
| insertafter | Insert after pattern |
| insertbefore | Insert before pattern |

**Interview takeaway:** Lineinfile = Manage specific lines inside files.

---

# MODULE 20: COPY AND FETCH MODULES

## 20.1 Copy Module

Copy transfers files from the control node to managed nodes.

### Example

```yaml
- name: Copy file
  ansible.builtin.copy:
    src: raham.txt
    dest: /tmp/raham.txt
    mode: '0644'
```

## 20.2 Fetch Module

Fetch transfers files from managed nodes to the control node.

### Example

```yaml
- name: Fetch log file
  ansible.builtin.fetch:
    src: /var/log/application.log
    dest: /tmp/ansible-backups/
    flat: false
```

By default, Ansible organizes fetched files by hostname and remote path under the destination directory.

### Comparison

| Copy | Fetch |
|---|---|
| Control → Managed | Managed → Control |
| Upload file | Download file |
| `src` is local | `src` is remote |
| `dest` is remote | `dest` is local |

**Interview takeaway:** Copy = Upload; Fetch = Download.

---

# MODULE 21: LOOKUPS

## 21. What are Lookups?

Lookups are plugins used to retrieve information from external sources, files and other data providers.

### Why do we use them?

- Read local files.
- Retrieve external information.
- Load secrets.
- Integrate with external systems.

### Example: File Lookup

Create:

```bash
vim creds.txt
```

Example contents:

```text
username=raham
```

Read the file from the control node:

```yaml
---
- name: Lookup example
  hosts: dev

  vars:
    user_info: "{{ lookup('ansible.builtin.file', 'creds.txt') }}"

  tasks:

    - name: Display information
      ansible.builtin.debug:
        msg: "{{ user_info }}"
```

**Important:** File lookup reads a file on the control node, not the managed node.

Do not store real passwords in plain-text files or print secrets through debug.

Use Ansible Vault or a secrets manager.

**Interview takeaway:** Lookup = Retrieve data from an external source.

---

# MODULE 22: EXECUTION STRATEGIES

## 22. What are Ansible Strategies?

Strategies control how tasks execute across multiple managed hosts.

### 1. Linear Strategy

This is the default strategy.

All eligible hosts complete the current task before moving to the next task, subject to forks and other execution controls.

```yaml
- hosts: all
  strategy: linear
  tasks:
    - name: First task
      ansible.builtin.debug:
        msg: "Task one"

    - name: Second task
      ansible.builtin.debug:
        msg: "Task two"
```

### 2. Free Strategy

Each host proceeds through tasks as quickly as it can without waiting for other hosts to finish the same task.

```yaml
- hosts: all
  strategy: free
  tasks:
    - name: Install Git
      ansible.builtin.package:
        name: git
        state: present
      become: true
```

### 3. Rolling Deployment Using Serial

Serial is a batching mechanism, not a separate strategy plugin.

Example:

```yaml
---
- name: Rolling deployment
  hosts: web
  become: true
  serial: 2

  tasks:

    - name: Deploy application
      ansible.builtin.debug:
        msg: "Deploying to {{ inventory_hostname }}"
```

This processes two hosts per batch.

### 4. Throttle

Limits the number of hosts executing a particular task concurrently.

```yaml
- name: Run limited task
  ansible.builtin.command: /bin/true
  throttle: 1
```

### Comparison

| Feature | Purpose |
|---|---|
| Linear | Synchronize task progression |
| Free | Let hosts progress independently |
| Serial | Process hosts in batches |
| Throttle | Limit task concurrency |
| Forks | Control parallel host execution capacity |

**Interview takeaway:** Linear = Synchronized; Free = Independent; Serial = Batch deployment.

---

# MODULE 23: ASYNC AND POLLING

## 23. What is Asynchronous Execution?

Async allows long-running tasks to execute with a configurable maximum runtime.

### Why do we use it?

- Long-running installations.
- Large deployments.
- Software upgrades.
- Avoid SSH timeout issues.
- Run operations in the background.

### Important parameters

| Parameter | Purpose |
|---|---|
| async | Maximum allowed runtime in seconds |
| poll | How frequently to check task status |

### Example: Wait for completion

```yaml
---
- name: Async example
  hosts: all

  tasks:

    - name: Run long command
      ansible.builtin.command: /bin/sleep 30
      async: 60
      poll: 10
```

Meaning:
- Maximum runtime: 60 seconds.
- Poll status every 10 seconds.
- Wait for completion before moving on.

### Example: Fire and forget

```yaml
- name: Start background operation
  ansible.builtin.command: /bin/sleep 60
  async: 120
  poll: 0
```

Here, Ansible starts the operation and continues without waiting for completion.

You should use `async_status` if you need to check the result later.

**Interview takeaway:** Async = Run long tasks; Poll = Check their status.

---

# MODULE 24: ROLES

## 24. What are Ansible Roles?

Roles are a structured way of organizing reusable automation.

### Why do we use roles?

Imagine one playbook contains:
- Package installation.
- User creation.
- Web server installation.
- Configuration.
- Deployment.

The playbook becomes difficult to maintain.

Roles divide the automation into reusable components.

### Benefits

- Reusability.
- Maintainability.
- Better organization.
- Reduced duplication.
- Easier collaboration.

### Role directory structure

```text
ansible-project/
│
├── inventory.ini
├── site.yml
│
└── roles/
    │
    ├── packages/
    │   └── tasks/
    │       └── main.yml
    │
    ├── users/
    │   └── tasks/
    │       └── main.yml
    │
    └── webserver/
        ├── tasks/
        │   └── main.yml
        ├── handlers/
        │   └── main.yml
        ├── templates/
        ├── files/
        ├── vars/
        ├── defaults/
        └── meta/
```

### Step 1: Create Roles

```bash
mkdir -p ansible-project/roles/packages/tasks

mkdir -p ansible-project/roles/users/tasks

mkdir -p ansible-project/roles/webserver/tasks
```

### Step 2: Packages Role

Create:

`roles/packages/tasks/main.yml`

```yaml
---
- name: Install Git
  ansible.builtin.package:
    name: git
    state: present
  become: true

- name: Install Maven
  ansible.builtin.package:
    name: maven
    state: present
  become: true
```

### Step 3: Users Role

Create:

`roles/users/tasks/main.yml`

```yaml
---
- name: Create users
  ansible.builtin.user:
    name: "{{ item }}"
    state: present
  become: true

  loop:
    - uday
    - naveen
    - rohit
    - lokesh
```

### Step 4: Webserver Role

Create:

`roles/webserver/tasks/main.yml`

```yaml
---
- name: Install Apache
  ansible.builtin.package:
    name: httpd
    state: present
  become: true

- name: Start Apache
  ansible.builtin.service:
    name: httpd
    state: started
    enabled: true
  become: true
```

### Step 5: Master Playbook

Create:

`site.yml`

```yaml
---
- name: Configure infrastructure
  hosts: all

  roles:
    - packages
    - users
    - webserver
```

### Step 6: Execute

```bash
ansible-playbook -i inventory.ini site.yml
```

### Important role directories

| Directory | Purpose |
|---|---|
| tasks | Main automation |
| handlers | Event-based tasks |
| vars | Role variables |
| defaults | Default variables |
| templates | Jinja2 templates |
| files | Static files |
| meta | Role metadata |

**Interview takeaway:** Role = Reusable and organized automation component.

---

# MODULE 25: ANSIBLE GALAXY

## 25. What is Ansible Galaxy?

Ansible Galaxy is a platform and CLI ecosystem for discovering, sharing and managing reusable Ansible content.

### Why do we use it?

- Reuse existing roles.
- Share automation.
- Install community content.
- Manage collections.
- Create reusable roles.

### Important commands

Search roles:

```bash
ansible-galaxy role search nginx
```

Install a role:

```bash
ansible-galaxy role install geerlingguy.nginx
```

Create a role:

```bash
ansible-galaxy role init webserver
```

Install collection:

```bash
ansible-galaxy collection install amazon.aws
```

List collections:

```bash
ansible-galaxy collection list
```

### Role vs Collection

| Role | Collection |
|---|---|
| Reusable automation structure | Distribution of Ansible content |
| Contains tasks, handlers and templates | Can contain roles, modules, plugins and other content |
| Used to organize automation | Used to package and distribute automation |

**Interview takeaway:** Galaxy = Discover, create and reuse Ansible content.

---

# MODULE 26: ANSIBLE VAULT

## 26. What is Ansible Vault?

Ansible Vault encrypts sensitive information such as passwords, keys and secret variables.

### Why do we use it?

- Protect credentials.
- Encrypt sensitive YAML files.
- Secure variables.
- Safely manage secrets in repositories.

### Important commands

Create vault:

```bash
ansible-vault create secrets.yml
```

Edit vault:

```bash
ansible-vault edit secrets.yml
```

Encrypt existing file:

```bash
ansible-vault encrypt secrets.yml
```

Decrypt file:

```bash
ansible-vault decrypt secrets.yml
```

View encrypted content:

```bash
ansible-vault view secrets.yml
```

Change vault password:

```bash
ansible-vault rekey secrets.yml
```

### Example encrypted variables

Inside the vault file:

```yaml
db_username: admin
db_password: CHANGE_ME
```

Execute playbook:

```bash
ansible-playbook site.yml --ask-vault-pass
```

Use a password file:

```bash
ansible-playbook site.yml --vault-password-file ~/.vault-pass
```

### Important production practices

- Never commit vault passwords to Git.
- Restrict vault password file permissions.
- Use a secrets manager where appropriate.
- Separate secrets by environment.
- Avoid printing decrypted secrets.

**Interview takeaway:** Ansible Vault = Encrypt sensitive Ansible data.

---

# MODULE 27: LAMP STACK AUTOMATION

## 27. What is LAMP?

LAMP is a common web application stack.

| Letter | Technology |
|---|---|
| L | Linux |
| A | Apache |
| M | MySQL |
| P | PHP |

**Correction:** Python is not the P in the traditional LAMP acronym.

### Install Apache, MySQL and PHP

The following example assumes a compatible Red Hat-based environment with the required package repositories.

```yaml
---
- name: Install LAMP components
  hosts: all
  become: true

  tasks:

    - name: Install Apache
      ansible.builtin.package:
        name: httpd
        state: present

    - name: Install MySQL server
      ansible.builtin.package:
        name: mariadb-server
        state: present

    - name: Install PHP
      ansible.builtin.package:
        name: php
        state: present

    - name: Start Apache
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true

    - name: Start MariaDB
      ansible.builtin.service:
        name: mariadb
        state: started
        enabled: true
```

Package names and service names vary by distribution.

### Validate

```bash
httpd -v

php --version

mysql --version
```

**Interview takeaway:** LAMP = Linux + Apache + MySQL + PHP.

---

# MODULE 28: WEB SERVER AND APPLICATION SERVER

## 28. Difference Between Web Server and Application Server

### Web Server

A web server handles HTTP requests and can serve static content.

Example: Apache HTTP Server.

### Application Server

An application server executes application logic.

Example: Apache Tomcat for Java web applications.

### Architecture

```text
             USER
               |
               v
         LOAD BALANCER
               |
               v
          WEB SERVER
           HTTPD :80
               |
               v
       APPLICATION SERVER
          TOMCAT :8080
               |
               v
           DATABASE
```

### Important differences

| Web Server | Application Server |
|---|---|
| Serves static content | Runs application logic |
| Handles HTTP requests | Executes application components |
| Apache HTTP Server | Apache Tomcat |
| Common port 80/443 | Common port 8080 |

### Important directories

Apache:

```text
/var/www/html
```

Tomcat:

```text
$CATALINA_HOME/webapps
```

### Interview takeaway

Web Server = Serves content.

Application Server = Runs application logic.

---

# MODULE 29: APPLICATION DEPLOYMENT USING ANSIBLE

## 29. Deploy a Web Application

Your original notes use a Git clone operation to deploy a Netflix-clone frontend.

For production, prefer Git credentials or deploy keys rather than embedding personal access tokens inside repository URLs.

### Playbook example

```yaml
---
- name: Deploy web application
  hosts: web
  become: true

  tasks:

    - name: Install Apache
      ansible.builtin.package:
        name: httpd
        state: present

    - name: Start Apache
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true

    - name: Install Git
      ansible.builtin.package:
        name: git
        state: present

    - name: Checkout application
      ansible.builtin.git:
        repo: https://github.com/OWNER/REPOSITORY.git
        dest: /var/www/html
        version: main
```

### Validate application

```bash
systemctl status httpd
```

```bash
curl -I http://localhost
```

Open the application through the server's approved network endpoint.

**Important:** For private repositories, configure secure Git authentication. For production, deploy a tested release or immutable artifact rather than blindly pulling the latest branch.

---

# MODULE 30: JENKINS AND ANSIBLE INTEGRATION

## 30. Why Integrate Jenkins with Ansible?

Jenkins automates CI/CD pipelines.

Ansible automates server configuration and deployment.

Together, they can automate the complete application delivery process.

### Architecture

```text
          DEVELOPER
              |
              v
            GITHUB
              |
              v
           JENKINS
              |
       -----------------
       |       |       |
       v       v       v
     BUILD   TEST   ARTIFACT
                      |
                      v
                     S3
                      |
                      v
                   ANSIBLE
                      |
              -------------
              |           |
              v           v
           DEV SERVERS  TEST SERVERS
              |
              v
            TOMCAT
              |
              v
          APPLICATION
```

### Step 1: Install Jenkins

Install Jenkins using the official repository and the Java version supported by the selected Jenkins release.

### Step 2: Install Required Plugins

Common integrations:

- Pipeline.
- Pipeline Stage View.
- Ansible plugin (optional).
- AWS integration or AWS CLI.
- Deploy to Container (if using its deployment mechanism).

Install only the plugins you actually need.

### Step 3: Configure Maven

Manage Jenkins → Tools → Maven.

Name:

```text
maven
```

Save.

### Step 4: Configure Ansible

If using the Jenkins Ansible plugin:

Manage Jenkins → Tools → Ansible.

Name:

```text
ansible
```

Executable path:

```text
/usr/bin
```

The path must match the actual Ansible installation on the Jenkins agent executing the pipeline.

### Step 5: Configure Credentials

Configure:
- Git credentials if needed.
- SSH credentials.
- AWS identity.
- Vault password if required.

### Step 6: Configure Inventory

Use a project inventory or a controlled inventory path.

Example:

```ini
[dev]
10.0.1.10

[test]
10.0.2.10

[web:children]
dev
test
```

Use actual private addresses from your environment.

### Step 7: Execute Ansible from Jenkins

With the Ansible plugin, use the `ansiblePlaybook` pipeline step.

Example:

```groovy
stage('Deploy') {
    steps {
        ansiblePlaybook(
            installation: 'ansible',
            inventory: 'inventory.ini',
            playbook: 'deploy.yml',
            credentialsId: 'ansible-ssh-key'
        )
    }
}
```

The SSH credential must be configured in Jenkins.

**Production security:** Do not disable SSH host-key checking. Configure known hosts and use trusted host keys.

---

# MODULE 31: COMPLETE JENKINS + ANSIBLE PIPELINE

## 31. End-to-End CI/CD Pipeline

### Project Objective

Build a Java application, test it, create a WAR artifact, upload it to S3 and deploy it to Tomcat servers using Ansible.

### Pipeline Stages

```text
CODE
  |
  v
CHECKOUT
  |
  v
BUILD
  |
  v
TEST
  |
  v
SONARQUBE
  |
  v
ARTIFACT
  |
  v
S3 UPLOAD
  |
  v
ANSIBLE DEPLOYMENT
  |
  v
TOMCAT
  |
  v
SLACK NOTIFICATION
```

### Jenkinsfile

This example assumes:
- Maven is configured.
- AWS authentication is available to the build agent.
- The Ansible plugin is installed.
- SSH credentials are configured.
- The deployment playbook is stored in the repository.
- The S3 bucket already exists.

```groovy
pipeline {
    agent any

    tools {
        maven 'maven'
    }

    parameters {
        choice(
            name: 'SERVER',
            choices: ['dev', 'test'],
            description: 'Select deployment environment'
        )
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/OWNER/REPOSITORY.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }

        stage('Upload to S3') {
            steps {
                sh '''
                    aws s3 cp target/NETFLIX-1.2.2.war \
                    s3://YOUR-BUCKET/artifacts/NETFLIX-1.2.2.war
                '''
            }
        }

        stage('Deploy') {
            steps {
                ansiblePlaybook(
                    installation: 'ansible',
                    inventory: 'inventory.ini',
                    playbook: 'deploy.yml',
                    credentialsId: 'ansible-ssh-key',
                    limit: params.SERVER
                )
            }
        }
    }

    post {
        success {
            echo 'Deployment successful'
        }

        failure {
            echo 'Pipeline failed'
        }

        always {
            echo 'Pipeline execution completed'
        }
    }
}
```

### Important SonarQube correction

A stage containing only:

```groovy
echo "Sonar quality gate passed"
```

does not actually scan code.

For a real implementation, configure SonarQube Scanner, execute the scan and enforce the Quality Gate result before artifact promotion.

### Deployment Playbook

Create:

`deploy.yml`

```yaml
---
- name: Deploy Java application
  hosts: all
  become: true

  tasks:

    - name: Ensure Tomcat is installed
      ansible.builtin.package:
        name: tomcat
        state: present

    - name: Ensure Tomcat is running
      ansible.builtin.service:
        name: tomcat
        state: started
        enabled: true

    - name: Download WAR from S3
      amazon.aws.s3_object:
        bucket: YOUR-BUCKET
        object: artifacts/NETFLIX-1.2.2.war
        dest: /tmp/NETFLIX-1.2.2.war
        mode: get

    - name: Deploy WAR
      ansible.builtin.copy:
        src: /tmp/NETFLIX-1.2.2.war
        dest: /var/lib/tomcat/webapps/NETFLIX.war
        remote_src: true
        mode: '0644'
      notify: Restart Tomcat

  handlers:

    - name: Restart Tomcat
      ansible.builtin.service:
        name: tomcat
        state: restarted
```

### Important requirements

- Install the `amazon.aws` collection.
- Install required AWS SDK dependencies where the module executes.
- Give managed nodes the appropriate AWS identity if they download from S3.
- Verify the Tomcat package and service names for your OS.
- Verify the WAR destination directory.
- Configure deployment health checks.
- Add rollback support.

This example assumes the managed Tomcat nodes can access the S3 object using their own AWS identity.

**Alternative:** Jenkins can download the artifact and Ansible can copy it from the Jenkins agent workspace. In that case, ensure the file is accessible from the machine running Ansible and use the correct source path.

---

# MODULE 32: REAL-WORLD PROJECT EXPLANATION

## 32. Three-Tier Application Deployment

### Project Architecture

```text
                  USERS
                    |
                    v
                AWS ALB
                    |
                    v
               WEB TIER
              APACHE HTTPD
                    |
                    v
                APP TIER
                 TOMCAT
                    |
                    v
                 DB TIER
               DATABASE
```

### Tools Used

| Category | Technology |
|---|---|
| Cloud | AWS |
| Infrastructure | Terraform |
| Version Control | Git and GitHub |
| CI/CD | Jenkins |
| Configuration Management | Ansible |
| Build | Maven |
| Code Quality | SonarQube |
| Artifact Storage | Amazon S3 |
| Application Server | Tomcat |
| Web Server | Apache |
| Monitoring | Prometheus and Grafana |
| Notifications | Slack |

### Project Workflow

1. Create infrastructure using Terraform.
2. Configure servers using Ansible.
3. Create reusable roles for package installation and server configuration.
4. Developers push code to GitHub.
5. Jenkins checks out the code.
6. Jenkins builds the Java application.
7. Jenkins executes unit tests.
8. SonarQube scans the code and evaluates the Quality Gate.
9. Jenkins packages the WAR artifact.
10. Store the artifact in S3 with versioning.
11. Deploy to development servers using Ansible.
12. Validate the application.
13. Promote the same artifact to testing and UAT.
14. Obtain production approval.
15. Deploy to production.
16. Verify application health through the load balancer.
17. Monitor infrastructure using Prometheus and Grafana.
18. Send pipeline notifications through Slack.

### Sample Interview Answer

**Question: Explain your current DevOps project.**

My project follows a three-tier architecture hosted on AWS.

We use Terraform to provision the infrastructure and Ansible to configure our web, application and database servers.

For configuration management, we maintain reusable Ansible roles for package installation, user management, service configuration and application deployment.

Developers push their code to GitHub. Jenkins automatically checks out the code, builds it using Maven, executes tests and performs code-quality analysis using SonarQube.

After successful validation, Jenkins generates a WAR artifact and stores it in Amazon S3.

We use Ansible to deploy the artifact to Tomcat servers across development, testing, UAT and production environments.

We use Slack for notifications and Prometheus with Grafana for monitoring.

We also maintain deployment validation and rollback procedures to improve application availability.

---

# MODULE 33: PRODUCTION TROUBLESHOOTING

## 33. Common Ansible Issues

| Issue | Possible Reason | Solution |
|---|---|---|
| UNREACHABLE | SSH issue | Verify connectivity |
| Permission denied | Incorrect SSH credentials | Verify user and key |
| Python missing | Managed node lacks Python | Bootstrap Python using raw |
| YAML parsing error | Incorrect indentation | Validate YAML |
| Module not found | Missing collection | Install collection |
| Package installation failure | Incorrect package name | Verify OS and package |
| Service failure | Incorrect service name | Check systemd service |
| Copy failure | Incorrect source path | Verify file location |
| Handler not running | Task did not change | Check task result and notify |
| Playbook skipped | Condition did not match | Verify `when` |
| AWS AccessDenied | Missing IAM permissions | Review IAM policies |
| EC2 creation failure | Invalid AMI or configuration | Validate region and parameters |
| Vault failure | Incorrect password | Verify vault credentials |
| Git checkout failure | Authentication issue | Check Git credentials |

### Useful troubleshooting commands

Ansible version:

```bash
ansible --version
```

Check inventory:

```bash
ansible-inventory -i hosts.ini --list
```

Test connectivity:

```bash
ansible all -i hosts.ini -m ping
```

Validate syntax:

```bash
ansible-playbook -i hosts.ini playbook.yml --syntax-check
```

Dry run:

```bash
ansible-playbook -i hosts.ini playbook.yml --check
```

Show differences:

```bash
ansible-playbook -i hosts.ini playbook.yml --check --diff
```

Verbose execution:

```bash
ansible-playbook -i hosts.ini playbook.yml -vvv
```

List tasks:

```bash
ansible-playbook -i hosts.ini playbook.yml --list-tasks
```

List tags:

```bash
ansible-playbook -i hosts.ini playbook.yml --list-tags
```

Inspect module documentation:

```bash
ansible-doc ansible.builtin.package
```

**Interview takeaway:** Troubleshooting starts with connectivity, inventory, permissions, syntax, module requirements and execution logs.

---

# MODULE 34: PRODUCTION BEST PRACTICES

1. Use a dedicated Ansible control node.
2. Use SSH key authentication.
3. Avoid root SSH login.
4. Use least-privilege sudo permissions.
5. Maintain separate inventories for dev, test and production.
6. Use group variables and host variables.
7. Use roles for reusable automation.
8. Prefer modules over shell commands.
9. Maintain idempotent playbooks.
10. Use Ansible Vault for sensitive values.
11. Never hardcode AWS access keys.
12. Prefer IAM roles and temporary credentials.
13. Verify SSH host keys.
14. Use tags for selective execution.
15. Use handlers for configuration-driven restarts.
16. Validate playbooks before execution.
17. Use check mode where supported.
18. Use serial deployments for controlled rollouts.
19. Add health checks after deployment.
20. Maintain application rollback procedures.
21. Store playbooks in Git.
22. Use Ansible collections with pinned versions.
23. Keep dependencies documented.
24. Avoid unrestricted `ignore_errors`.
25. Maintain logs and execution history.

---

# MODULE 35: IMPORTANT INTERVIEW QUESTIONS

## Beginner Level

1. What is Ansible?
2. Why do we use Ansible?
3. What is configuration management?
4. What is agentless architecture?
5. What is an inventory?
6. What is a playbook?
7. What is YAML?
8. What are Ansible modules?
9. What are ad hoc commands?
10. What is idempotency?

## Intermediate Level

11. Difference between ad hoc commands and playbooks?
12. Difference between static and dynamic inventory?
13. What are Ansible facts?
14. What is the setup module?
15. What are Ansible handlers?
16. What are tags?
17. What are variables?
18. What is the difference between `copy` and `fetch`?
19. Difference between `command`, `shell` and `raw`?
20. What are Jinja2 templates?
21. What is the purpose of `lineinfile`?
22. What is Ansible Galaxy?
23. What is Ansible Vault?
24. What is a role?
25. What is the difference between `started` and `restarted`?

## Advanced Level

26. How do you manage 1,000 servers using Ansible?
27. How do you implement rolling deployments?
28. Difference between linear and free strategies?
29. What is serial execution?
30. What is throttling?
31. How do you manage secrets securely?
32. How do you provision AWS EC2 using Ansible?
33. How do you integrate Jenkins with Ansible?
34. How do you implement application rollback?
35. How do you troubleshoot unreachable hosts?
36. How do you handle failed tasks?
37. What is the difference between `ignore_errors` and `failed_when`?
38. Explain Ansible variable precedence.
39. How do you create reusable roles?
40. How do you manage multiple environments using Ansible?

---

# MODULE 36: QUICK ONE-LINE REVISION

| Topic | One-line Explanation |
|---|---|
| Ansible | Configuration management and automation tool |
| Control Node | Machine running Ansible |
| Managed Node | Server managed by Ansible |
| Inventory | List of servers |
| Playbook | Automation instructions |
| YAML | Human-readable data serialization language |
| Module | Performs an automation operation |
| Ad Hoc | One-time command |
| Task | One automation operation |
| Facts | System information |
| Setup | Module that gathers facts |
| Tags | Select specific tasks |
| Variables | Reusable values |
| Handler | Runs when notified by a changed task |
| Condition | Controls task execution |
| Jinja2 | Dynamic template engine |
| Lineinfile | Manages lines in a file |
| Copy | Transfers files to managed nodes |
| Fetch | Retrieves files from managed nodes |
| Lookup | Retrieves external data |
| Role | Reusable automation structure |
| Galaxy | Ansible content-sharing ecosystem |
| Vault | Encrypts sensitive data |
| Async | Supports long-running tasks |
| Poll | Checks task completion |
| Linear | Synchronized task execution |
| Free | Independent host progression |
| Serial | Executes hosts in batches |
| Throttle | Limits task concurrency |
| Boto3 | AWS SDK for Python |
| Collection | Package of Ansible content |
| Idempotency | Repeated execution maintains desired state |

---

# MODULE 37: HANDS-ON PRACTICE ROADMAP

## Beginner Labs

- [ ] Install Ansible.
- [ ] Configure SSH.
- [ ] Create inventory.
- [ ] Test connectivity.
- [ ] Execute ad hoc commands.
- [ ] Install packages.
- [ ] Create users.
- [ ] Manage services.

## Intermediate Labs

- [ ] Write YAML playbooks.
- [ ] Gather facts.
- [ ] Implement error handling.
- [ ] Implement tags.
- [ ] Create variables.
- [ ] Use conditions.
- [ ] Configure handlers.
- [ ] Use Jinja2 templates.
- [ ] Use copy and fetch.
- [ ] Implement async and polling.

## Advanced Labs

- [ ] Create reusable roles.
- [ ] Install Galaxy roles.
- [ ] Encrypt credentials using Vault.
- [ ] Provision EC2 instances.
- [ ] Implement rolling deployments.
- [ ] Configure multiple environments.
- [ ] Integrate Ansible with Jenkins.
- [ ] Deploy WAR files to Tomcat.
- [ ] Implement application rollback.
- [ ] Build an end-to-end CI/CD project.

---

# OFFICIAL DOCUMENTATION

Use these references when validating commands and learning advanced features.

- Ansible Documentation: https://docs.ansible.com/
- Ansible Playbooks: https://docs.ansible.com/projects/ansible/latest/playbook_guide/
- Ansible Modules: https://docs.ansible.com/projects/ansible/latest/collections/
- Ansible Galaxy: https://galaxy.ansible.com/
- Ansible Vault: https://docs.ansible.com/projects/ansible/latest/vault_guide/
- AWS Ansible Collection: https://docs.ansible.com/projects/ansible/latest/collections/amazon/aws/
- AWS Boto3: https://boto3.amazonaws.com/v1/documentation/api/latest/index.html

## PRACTICAL SOURCE CODE

Ansible scripts and playbooks:

https://github.com/RAHAMSHAIK007/all-setups.git

Java application project:

https://github.com/devopsbyraham/jenkins-java-project.git

---

# FINAL MESSAGE

**Ansible is not about executing Linux commands on multiple servers. It is about defining the desired state of infrastructure and automating it consistently.**

Learn the modules, understand YAML, build reusable roles and practice real-world deployments.

Your goal is to become capable of managing hundreds of servers through clean, secure and reusable automation.

---

**DEVOPSBYRAHAM**

*LEARN IT. AUTOMATE IT. MASTER IT.*