# ANSIBLE Interview Questions & Answers - Junior DevOps Engineer
## (Configuration Management, Playbooks, Roles, Inventory)

---

## SECTION 1: ANSIBLE FUNDAMENTALS

### Q1: What is Ansible and why do we use it?
**Answer:**
Ansible is an open-source **configuration management and automation** tool by Red Hat. It automates software provisioning, configuration, and deployment.

**Key Features:**
- **Agentless** — No software needed on target machines (uses SSH)
- **Simple** — Uses YAML (human-readable)
- **Idempotent** — Running same playbook multiple times produces same result
- **Push-based** — Control node pushes configuration to targets
- **Large Module Library** — 3000+ built-in modules

**Use Cases:**
- Install and configure software on servers
- Manage users, files, services
- Deploy applications
- Orchestrate multi-tier deployments
- Patch and update systems

---

### Q2: Explain Ansible Architecture.
**Answer:**
```
┌─────────────────────────┐
│    Control Node          │
│  (your laptop/server)    │
│                          │
│  ┌──────────────────┐   │
│  │ Ansible Engine    │   │
│  │ ┌──────────────┐ │   │
│  │ │ Playbooks    │ │   │
│  │ │ (.yml files) │ │   │
│  │ ├──────────────┤ │   │
│  │ │ Inventory    │ │   │
│  │ │ (hosts)      │ │   │
│  │ ├──────────────┤ │   │
│  │ │ Modules      │ │   │
│  │ └──────────────┘ │   │
│  └────────┬─────────┘   │
│           │ SSH          │
└───────────┤──────────────┘
            │
    ┌───────┼───────┐
    ▼       ▼       ▼
┌──────┐ ┌──────┐ ┌──────┐
│Web 1 │ │Web 2 │ │DB 1  │  ← Managed Nodes
│      │ │      │ │      │    (No agent needed!)
└──────┘ └──────┘ └──────┘
```

**Components:**
| Component | Description |
|-----------|-------------|
| **Control Node** | Machine where Ansible is installed |
| **Managed Nodes** | Target servers (no agent required) |
| **Inventory** | List of managed hosts |
| **Playbook** | YAML file with automation tasks |
| **Module** | Unit of work (e.g., apt, copy, service) |
| **Role** | Reusable, organized playbook structure |
| **Facts** | System information gathered from hosts |
| **Handler** | Task triggered by notifications |

---

### Q3: What is an Ansible Inventory?
**Answer:**
An inventory defines the **hosts and groups** that Ansible manages.

**INI Format:**
```ini
# inventory/hosts.ini

[webservers]
web1.example.com
web2.example.com
192.168.1.10

[dbservers]
db1.example.com ansible_port=5432
db2.example.com

[production:children]
webservers
dbservers

[webservers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/web_key.pem

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

**YAML Format:**
```yaml
# inventory/hosts.yml
all:
  children:
    webservers:
      hosts:
        web1.example.com:
        web2.example.com:
      vars:
        ansible_user: ubuntu
    dbservers:
      hosts:
        db1.example.com:
          ansible_port: 5432
        db2.example.com:
    production:
      children:
        webservers:
        dbservers:
```

**Dynamic Inventory (AWS):**
```bash
# Use AWS EC2 plugin to auto-discover instances
# ansible.cfg → enable aws_ec2 plugin
# Creates groups based on tags, regions, etc.
```

---

## SECTION 2: PLAYBOOKS

### Q4: What is an Ansible Playbook? Write an example.
**Answer:**
A Playbook is a YAML file containing a set of tasks to be executed on hosts.

```yaml
# playbook.yml — Install and configure Nginx
---
- name: Setup Web Servers
  hosts: webservers
  become: yes                 # Run as root (sudo)
  vars:
    app_port: 80
    app_user: www-data

  tasks:
    - name: Update package cache
      apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Install Nginx
      apt:
        name: nginx
        state: present
      notify: Restart Nginx      # Trigger handler if changed

    - name: Install required packages
      apt:
        name:
          - curl
          - vim
          - htop
        state: present

    - name: Copy Nginx configuration
      template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/sites-available/default
        owner: root
        group: root
        mode: '0644'
      notify: Restart Nginx

    - name: Create application directory
      file:
        path: /var/www/html
        state: directory
        owner: "{{ app_user }}"
        group: "{{ app_user }}"
        mode: '0755'

    - name: Deploy index.html
      copy:
        src: files/index.html
        dest: /var/www/html/index.html
        owner: "{{ app_user }}"
        mode: '0644'

    - name: Ensure Nginx is running and enabled
      service:
        name: nginx
        state: started
        enabled: yes

    - name: Open firewall port
      ufw:
        rule: allow
        port: "{{ app_port }}"
        proto: tcp

  handlers:
    - name: Restart Nginx
      service:
        name: nginx
        state: restarted
```

---

### Q5: What are the most common Ansible modules?
**Answer:**

| Module | Purpose | Example |
|--------|---------|---------|
| `apt` / `yum` | Package management | Install/remove packages |
| `copy` | Copy files to remote | Copy config files |
| `template` | Copy Jinja2 templates | Dynamic config files |
| `file` | Manage files/directories | Create dirs, set permissions |
| `service` / `systemd` | Manage services | Start/stop/enable |
| `user` | Manage users | Create users, set passwords |
| `command` / `shell` | Run commands | Execute arbitrary commands |
| `git` | Git operations | Clone repositories |
| `docker_container` | Manage Docker containers | Run/stop containers |
| `lineinfile` | Edit lines in files | Modify config entries |
| `cron` | Manage cron jobs | Schedule tasks |
| `debug` | Print messages | Debugging output |
| `uri` | HTTP requests | API calls, health checks |
| `wait_for` | Wait for condition | Port/file availability |

```yaml
# Examples of common modules
- name: Install package (Ubuntu)
  apt:
    name: nginx
    state: present    # present, absent, latest

- name: Install package (RHEL/CentOS)
  yum:
    name: httpd
    state: present

- name: Copy file
  copy:
    src: files/app.conf
    dest: /etc/app/app.conf
    owner: root
    mode: '0644'

- name: Create user
  user:
    name: deploy
    shell: /bin/bash
    groups: sudo,docker
    append: yes

- name: Run shell command
  shell: |
    cd /opt/app && ./deploy.sh
  register: deploy_output

- name: Print output
  debug:
    var: deploy_output.stdout

- name: Wait for port
  wait_for:
    port: 8080
    delay: 5
    timeout: 60
```

---

### Q6: What are Handlers in Ansible?
**Answer:**
Handlers are tasks that **only run when notified** by other tasks. They run **once at the end** of the play, even if notified multiple times.

```yaml
tasks:
  - name: Update Nginx config
    template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    notify: Restart Nginx        # Notifies handler

  - name: Update SSL certificate
    copy:
      src: ssl/cert.pem
      dest: /etc/nginx/ssl/cert.pem
    notify: Restart Nginx        # Same handler — still runs only ONCE

handlers:
  - name: Restart Nginx          # Runs only if notified
    service:
      name: nginx
      state: restarted
```

**Key Points:**
- Handlers only run if the task that notifies them **makes a change**
- Handlers run at the **end of the play** (not immediately)
- Even if notified multiple times, handler runs **only once**
- Use for service restarts after config changes

---

### Q7: What are Ansible Roles?
**Answer:**
Roles are a structured way to organize playbooks into **reusable components**.

```
roles/
└── nginx/
    ├── tasks/
    │   └── main.yml        # Main tasks
    ├── handlers/
    │   └── main.yml        # Handlers
    ├── templates/
    │   └── nginx.conf.j2   # Jinja2 templates
    ├── files/
    │   └── index.html      # Static files
    ├── vars/
    │   └── main.yml        # Role variables
    ├── defaults/
    │   └── main.yml        # Default variables (overridable)
    ├── meta/
    │   └── main.yml        # Dependencies, metadata
    └── README.md
```

**Using Roles:**
```yaml
# playbook.yml
---
- name: Configure Web Servers
  hosts: webservers
  become: yes
  roles:
    - common           # Basic setup
    - nginx            # Web server
    - certbot          # SSL certificates
    - monitoring       # Prometheus exporters
```

**Create Role:**
```bash
ansible-galaxy init nginx    # Scaffold role directory structure
```

**Install Community Roles:**
```bash
ansible-galaxy install geerlingguy.docker
ansible-galaxy install -r requirements.yml
```

---

### Q8: What is the difference between `vars` and `defaults` in roles?
**Answer:**
| Feature | `defaults/main.yml` | `vars/main.yml` |
|---------|---------------------|-----------------|
| Priority | **Lowest** | Higher |
| Purpose | Default values (user should override) | Internal role variables |
| Override | Easily overridden by playbook vars | Hard to override |

```yaml
# defaults/main.yml (low priority — user configures these)
nginx_port: 80
nginx_worker_processes: auto

# vars/main.yml (high priority — role internals)
nginx_conf_path: /etc/nginx/nginx.conf
nginx_service_name: nginx
```

---

## SECTION 3: ANSIBLE FEATURES

### Q9: What are Ansible Facts?
**Answer:**
Facts are **system information** automatically gathered from managed hosts.

```yaml
- name: Display facts
  hosts: all
  tasks:
    - name: Show OS family
      debug:
        msg: "OS: {{ ansible_os_family }}, Dist: {{ ansible_distribution }}"
    
    - name: Show IP address
      debug:
        msg: "IP: {{ ansible_default_ipv4.address }}"
    
    - name: Install based on OS
      apt:
        name: nginx
      when: ansible_os_family == "Debian"
    
    - yum:
        name: nginx
      when: ansible_os_family == "RedHat"
```

```bash
# View all facts for a host
ansible hostname -m setup
ansible hostname -m setup -a "filter=ansible_distribution*"
```

**Common Facts:**
| Fact | Example Value |
|------|--------------|
| `ansible_hostname` | web-server-1 |
| `ansible_os_family` | Debian, RedHat |
| `ansible_distribution` | Ubuntu, CentOS |
| `ansible_distribution_version` | 22.04 |
| `ansible_default_ipv4.address` | 10.0.1.50 |
| `ansible_memtotal_mb` | 4096 |
| `ansible_processor_vcpus` | 2 |

---

### Q10: What are Conditionals and Loops in Ansible?
**Answer:**

**Conditionals (when):**
```yaml
- name: Install on Ubuntu only
  apt:
    name: nginx
  when: ansible_distribution == "Ubuntu"

- name: Install if variable is defined
  apt:
    name: "{{ package_name }}"
  when: package_name is defined

- name: Multiple conditions
  service:
    name: nginx
    state: started
  when:
    - ansible_os_family == "Debian"
    - nginx_enabled | bool
```

**Loops:**
```yaml
# Loop over list
- name: Install multiple packages
  apt:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - curl
    - vim
    - htop

# Loop over dict
- name: Create users
  user:
    name: "{{ item.name }}"
    shell: "{{ item.shell }}"
    groups: "{{ item.groups }}"
  loop:
    - { name: 'alice', shell: '/bin/bash', groups: 'sudo' }
    - { name: 'bob', shell: '/bin/bash', groups: 'docker' }
```

---

### Q11: What is Ansible Vault?
**Answer:**
Ansible Vault encrypts sensitive data (passwords, keys, tokens).

```bash
# Create encrypted file
ansible-vault create secrets.yml

# Encrypt existing file
ansible-vault encrypt secrets.yml

# Decrypt
ansible-vault decrypt secrets.yml

# Edit encrypted file
ansible-vault edit secrets.yml

# View encrypted file
ansible-vault view secrets.yml

# Run playbook with vault
ansible-playbook playbook.yml --ask-vault-pass
ansible-playbook playbook.yml --vault-password-file ~/.vault_pass
```

```yaml
# secrets.yml (encrypted)
db_password: "super_secret_123"
api_key: "sk-abc123def456"

# Reference in playbook
- name: Configure app
  template:
    src: config.j2
    dest: /etc/app/config.yml
  vars_files:
    - secrets.yml
```

---

## SECTION 4: ANSIBLE COMMANDS

### Q12: Essential Ansible commands.
**Answer:**
```bash
# Ad-hoc Commands (one-time tasks)
ansible all -m ping                              # Test connectivity
ansible webservers -m shell -a "uptime"          # Run command
ansible all -m apt -a "name=nginx state=present" -b   # Install package
ansible all -m copy -a "src=file.txt dest=/tmp/"      # Copy file
ansible all -m service -a "name=nginx state=restarted" -b

# Playbook Commands
ansible-playbook playbook.yml                    # Run playbook
ansible-playbook playbook.yml -i inventory.ini   # Custom inventory
ansible-playbook playbook.yml --check            # Dry run (no changes)
ansible-playbook playbook.yml --diff             # Show file changes
ansible-playbook playbook.yml --tags "install"   # Run tagged tasks only
ansible-playbook playbook.yml --limit webservers # Limit to group
ansible-playbook playbook.yml -v                 # Verbose (-vvv for more)

# Inventory
ansible-inventory --list -y                      # Show inventory
ansible all --list-hosts                         # List all hosts

# Galaxy (community roles)
ansible-galaxy init myrole                       # Create role scaffold
ansible-galaxy install geerlingguy.docker        # Install role
ansible-galaxy collection install community.general  # Install collection
```

---

## SECTION 5: SCENARIO-BASED QUESTIONS

### Q13: How would you use Ansible to configure 50 servers?
**Answer:**
```yaml
# 1. Define inventory with groups
# inventory/production.yml
all:
  children:
    webservers:
      hosts:
        web[01:20].example.com:    # web01 through web20
    appservers:
      hosts:
        app[01:20].example.com:
    dbservers:
      hosts:
        db[01:10].example.com:

# 2. Create roles for each server type
# roles/common/     - Base config (users, packages, SSH)
# roles/webserver/  - Nginx, SSL
# roles/appserver/  - App runtime, dependencies
# roles/dbserver/   - Database config

# 3. Write master playbook
---
- name: Common setup for all servers
  hosts: all
  become: yes
  roles:
    - common

- name: Configure web servers
  hosts: webservers
  become: yes
  roles:
    - webserver

- name: Configure app servers
  hosts: appservers
  become: yes
  roles:
    - appserver

- name: Configure database servers
  hosts: dbservers
  become: yes
  roles:
    - dbserver

# 4. Run with parallel execution
ansible-playbook site.yml -f 10    # 10 parallel connections
```

---

### Q14: Ansible vs Terraform — which one to use when?
**Answer:**
```
Terraform: PROVISIONING                Ansible: CONFIGURATION
─────────────────────                  ──────────────────────
Create VPC                             Install packages
Create EC2 instances                   Configure services
Create RDS database                    Deploy application code
Create S3 bucket                       Manage users/permissions
Create Load Balancer                   Set up monitoring agents
Create DNS records                     Configure firewalls
Create Kubernetes cluster              Update system patches

TYPICAL WORKFLOW:
1. Terraform creates EC2 instances
2. Ansible configures those instances
```

---

## QUICK REVISION CHEAT SHEET

| Concept | Key Point |
|---------|-----------|
| Ansible | Agentless, push-based, YAML, SSH |
| Inventory | Hosts and groups |
| Playbook | YAML automation file |
| Module | Unit of work (apt, copy, service) |
| Role | Reusable playbook structure |
| Handler | Runs only when notified, once at end |
| Facts | Auto-gathered system info |
| Vault | Encrypt sensitive data |
| Jinja2 | Template engine ({{ variable }}) |
| Idempotent | Same result on repeated runs |
| `--check` | Dry run mode |
| `become: yes` | Run as root (sudo) |

---
