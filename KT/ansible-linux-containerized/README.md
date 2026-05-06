# Linux Containerized Deployment (3 Go) - Remote SSH Deployment

## Go 1: Prepare Linux Host

Prerequisites on Linux target machine (192.168.27.202):
- Docker Engine installed and running
- OpenSSH Server installed and enabled (port 22 open)
- User credentials with Docker permissions (or root access)

Test SSH access from controller:
```bash
ssh user@192.168.27.202
```

## Go 2: Wire Deployment Playbooks

Entry point:
- `playbooks/main.yml`

Inventory file:
- `inventory/inventory.ini` (targets 192.168.27.202 over SSH)

## Go 3: Execute Deployment via Ansible in Docker

Run from PowerShell:
```powershell
docker run --rm -it `
  -v "D:\Document\KT\KT_Chirag\Ansible\arc\Deployment\Ansible\KT\ansible-linux-containerized:/ansible" `
  willhallonline/ansible:latest-ubuntu `
  ansible-playbook -i /ansible/inventory/inventory.ini /ansible/playbooks/main.yml --check
```

Test connectivity first:
```powershell
docker run --rm -it `
  -v "D:\Document\KT\KT_Chirag\Ansible\arc\Deployment\Ansible\KT\ansible-linux-containerized:/ansible" `
  willhallonline/ansible:latest-ubuntu `
  ansible linux -i /ansible/inventory/inventory.ini -m ping
```

Without --check to actually deploy:
```powershell
docker run --rm -it `
  -v "D:\Document\KT\KT_Chirag\Ansible\arc\Deployment\Ansible\KT\ansible-linux-containerized:/ansible" `
  willhallonline/ansible:latest-ubuntu `
  ansible-playbook -i /ansible/inventory/inventory.ini /ansible/playbooks/main.yml
```
