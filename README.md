# Ansible Server Configuration

Ansible playbooks for automated server configuration, application deployment, and infrastructure management.

## 🎯 Features

- **Server Provisioning**: Automated server setup and configuration
- **Application Deployment**: Deploy applications to multiple servers
- **Security Hardening**: Automated security configurations
- **Monitoring Setup**: Install and configure monitoring tools
- **Backup Automation**: Automated backup scripts
- **Multi-Environment**: Support for dev, staging, production

## 📋 Prerequisites

- Ansible >= 2.9
- Python 3.6+
- SSH access to target servers
- sudo privileges on target servers

## 🚀 Quick Start

```bash
# Install Ansible
pip install ansible

# Test connection to servers
ansible all -i inventory/hosts -m ping

# Run playbook
ansible-playbook -i inventory/hosts playbooks/site.yml
```

## 📁 Project Structure

```
.
├── inventory/
│   ├── hosts              # Server inventory
│   └── group_vars/       # Group variables
├── playbooks/
│   ├── site.yml          # Main playbook
│   ├── webserver.yml     # Web server setup
│   ├── database.yml      # Database setup
│   └── monitoring.yml    # Monitoring setup
├── roles/
│   ├── common/           # Common configurations
│   ├── nginx/            # Nginx role
│   ├── docker/           # Docker role
│   └── monitoring/       # Monitoring role
├── templates/            # Configuration templates
└── README.md
```

## 🔧 Inventory

Edit `inventory/hosts`:

```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[database]
db1 ansible_host=192.168.1.20

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

## 📝 Playbooks

### Common Setup
```bash
ansible-playbook -i inventory/hosts playbooks/common.yml
```

### Web Server Setup
```bash
ansible-playbook -i inventory/hosts playbooks/webserver.yml
```

### Database Setup
```bash
ansible-playbook -i inventory/hosts playbooks/database.yml
```

### Full Deployment
```bash
ansible-playbook -i inventory/hosts playbooks/site.yml
```

## 🔒 Security

- SSH key-based authentication
- Firewall configuration (UFW)
- Fail2ban installation
- Automatic security updates
- User management

## 📊 Monitoring

- Prometheus installation
- Node Exporter setup
- Grafana configuration
- Alert rules

## 🛠️ Customization

### Variables

Edit `inventory/group_vars/all.yml`:

```yaml
app_name: myapp
app_version: 1.0.0
domain: example.com
ssl_email: admin@example.com
```

### Roles

Customize roles in `roles/` directory for specific requirements.

## 🔍 Testing

```bash
# Syntax check
ansible-playbook --syntax-check playbooks/site.yml

# Dry run
ansible-playbook --check playbooks/site.yml

# Verbose output
ansible-playbook -v playbooks/site.yml
```

## 📄 License

MIT License

